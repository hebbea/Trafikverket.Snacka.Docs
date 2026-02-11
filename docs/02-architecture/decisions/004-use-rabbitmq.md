# ADR-004: Use RabbitMQ for Message Bus

**Status:** Accepterad  
**Datum:** 2025-02-11  
**Beslutsfattare:** Johan Hagman, Andreas Hebert, teamet  
**Teknisk lead:** Andreas Hebert

## Kontext och problem

Vi behöver en message bus för att:
- Decoupla microservices
- Hantera asynkron kommunikation
- Buffra requests vid hög last
- Garantera message delivery

Krav:
- Stödja pub/sub för events (meeting started, participant joined, etc.)
- Stödja work queues för background processing
- Durability (messages ska inte förloras vid restart)
- Bra .NET-support

## Beslut

Vi väljer **RabbitMQ 3.12** som message bus.

## Alternativ som övervägdes

### 1. Apache Kafka
**Fördelar:**
- Mycket hög throughput
- Event streaming
- Replay capability
- Horisontell skalning

**Nackdelar:**
- Overkill för vår volym (5000 möten/dag)
- Mer komplex att sätta upp
- Kräver Zookeeper
- Högre operational overhead

**Varför inte vald:** För komplex för MVP, vi behöver inte streaming

### 2. Azure Service Bus
**Fördelar:**
- Managed service
- Bra .NET-integration
- Dead letter queues
- Sessions och transactions

**Nackdelar:**
- Kräver Azure (vi kör on-prem)
- Kostnad för hosted service
- Vendor lock-in

**Varför inte vald:** On-prem constraint

### 3. Redis Pub/Sub
**Fördelar:**
- Enkelt
- Vi kör redan Redis för cache
- Låg latency

**Nackdelar:**
- Ingen message persistence
- Ingen delivery guarantee
- Ingen dead letter queue

**Varför inte vald:** Saknar kritiska features (durability)

## Konsekvenser

### Positiva
- ✅ Beprövad och stabil (används av många)
- ✅ Excellent .NET-support (RabbitMQ.Client)
- ✅ Bra performance för vår skala
- ✅ Flexibel routing (exchanges, queues, bindings)
- ✅ Message durability och acknowledgments
- ✅ Dead letter queues för failed messages
- ✅ Management UI för monitoring
- ✅ Lätt att sätta upp i Kubernetes

### Negativa
- ⚠️ Single point of failure (utan clustering)
- ⚠️ Behöver monitoring och alerting
- ⚠️ Disk space kan bli bottleneck vid extremt hög load

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| Message loss vid crash | Durable queues + persistent messages |
| Queue backup vid consumer failure | Dead letter queues + alerts |
| RabbitMQ blir bottleneck | Clustering (kan läggas till senare) |
| Disk fullt | Retention policies + monitoring |

## Tekniska detaljer

### Arkitektur

```
┌─────────────────────────────────────────────────┐
│              RabbitMQ Exchange                  │
│           (topic: snacka.events)                │
└──────────┬──────────────┬──────────────────────┘
           │              │
    ┌──────▼──────┐  ┌───▼──────────┐
    │ Queue:      │  │ Queue:       │
    │ meetings    │  │ notifications│
    └──────┬──────┘  └───┬──────────┘
           │              │
    ┌──────▼──────┐  ┌───▼──────────┐
    │ Meeting     │  │ Notification │
    │ Processor   │  │ Service      │
    └─────────────┘  └──────────────┘
```

### Event patterns

**Publish/Subscribe:**
```csharp
// Publisher (Meeting Service)
channel.ExchangeDeclare("snacka.events", ExchangeType.Topic, durable: true);
var message = new MeetingCreatedEvent { MeetingId = id, ... };
var body = JsonSerializer.SerializeToUtf8Bytes(message);
channel.BasicPublish(
    exchange: "snacka.events",
    routingKey: "meeting.created",
    basicProperties: props,
    body: body
);

// Subscriber (Meeting Processor)
channel.QueueBind("meeting-queue", "snacka.events", "meeting.*");
```

**Work Queues:**
```csharp
// Producer (API)
channel.QueueDeclare("meeting-processing", durable: true);
var props = channel.CreateBasicProperties();
props.Persistent = true; // Survive restart
channel.BasicPublish("", "meeting-processing", props, body);

// Consumer (Worker)
channel.BasicQos(0, 1, false); // Prefetch 1
channel.BasicConsume("meeting-processing", false, consumer);
// Process message...
channel.BasicAck(deliveryTag, false); // Acknowledge
```

### Message durability

```csharp
// Durable queue
channel.QueueDeclare(
    queue: "meetings",
    durable: true,        // Survive broker restart
    exclusive: false,
    autoDelete: false,
    arguments: null
);

// Persistent messages
var props = channel.CreateBasicProperties();
props.Persistent = true;
props.DeliveryMode = 2; // Persistent
```

### Dead Letter Queue

```csharp
// Main queue with DLQ
var args = new Dictionary<string, object>
{
    { "x-dead-letter-exchange", "snacka.dlx" },
    { "x-dead-letter-routing-key", "dead.meeting" },
    { "x-message-ttl", 86400000 } // 24h TTL
};
channel.QueueDeclare("meetings", true, false, false, args);

// Dead letter queue
channel.QueueDeclare("meetings-dlq", true, false, false);
channel.QueueBind("meetings-dlq", "snacka.dlx", "dead.meeting");
```

## Configuration

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rabbitmq
spec:
  replicas: 1  # Single instance for MVP
  template:
    spec:
      containers:
      - name: rabbitmq
        image: rabbitmq:3.12-management
        ports:
        - containerPort: 5672   # AMQP
        - containerPort: 15672  # Management UI
        env:
        - name: RABBITMQ_DEFAULT_USER
          valueFrom:
            secretKeyRef:
              name: rabbitmq-secret
              key: username
        - name: RABBITMQ_DEFAULT_PASS
          valueFrom:
            secretKeyRef:
              name: rabbitmq-secret
              key: password
        volumeMounts:
        - name: rabbitmq-data
          mountPath: /var/lib/rabbitmq
      volumes:
      - name: rabbitmq-data
        persistentVolumeClaim:
          claimName: rabbitmq-pvc
```

### .NET Client Configuration

```csharp
// Startup.cs
services.AddSingleton<IConnection>(sp =>
{
    var factory = new ConnectionFactory
    {
        HostName = configuration["RabbitMQ:Host"],
        Port = configuration.GetValue<int>("RabbitMQ:Port"),
        UserName = configuration["RabbitMQ:Username"],
        Password = configuration["RabbitMQ:Password"],
        VirtualHost = "/",
        AutomaticRecoveryEnabled = true,
        NetworkRecoveryInterval = TimeSpan.FromSeconds(10),
        RequestedHeartbeat = TimeSpan.FromSeconds(60)
    };
    return factory.CreateConnection();
});

services.AddSingleton<IModel>(sp =>
{
    var connection = sp.GetRequiredService<IConnection>();
    return connection.CreateModel();
});
```

## Monitoring

### Metrics att övervaka
- Queue depth (antal messages i kö)
- Consumer lag (hur långt efter är consumers)
- Message publish rate
- Message consume rate
- Connection count
- Memory usage
- Disk usage

### Alerting
```yaml
# Prometheus alert
- alert: RabbitMQQueueDepthHigh
  expr: rabbitmq_queue_messages{queue="meetings"} > 1000
  for: 5m
  annotations:
    summary: "RabbitMQ queue depth too high"
```

## Performance estimates

**5000 möten/dag:**
- ~3.5 messages/sekund i genomsnitt
- Peak: ~10-15 messages/sekund
- RabbitMQ kan enkelt hantera 10,000+ messages/sekund

**Message size:**
- ~1-5 KB per message (JSON)
- Total throughput: 35-175 KB/s (mycket lågt)

## Scaling strategy

**MVP (single instance):**
- Tillräckligt för 5000 möten/dag
- Persistence till disk

**v2+ (vid behov):**
- RabbitMQ clustering (3 nodes)
- Quorum queues för HA
- Load balancer framför cluster

## Länkar

- [RabbitMQ dokumentation](https://www.rabbitmq.com/documentation.html)
- [RabbitMQ .NET Client](https://www.rabbitmq.com/dotnet-api-guide.html)
- [Best Practices](https://www.cloudamqp.com/blog/part1-rabbitmq-best-practice.html)

---

*Senast uppdaterad: 2025-02-11*
