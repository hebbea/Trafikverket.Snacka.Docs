# ADR-007: Use Bitnami Sealed Secrets for Secret Management

**Status:** Accepterad  
**Datum:** 2025-02-11  
**Beslutsfattare:** Johan Hagman, teamet  
**Teknisk lead:** Johan Hagman (DevOps Lead)

## Kontext och problem

I en GitOps-workflow med ArgoCD behöver vi kunna:
- Lagra secrets i Git (för reproducerbarhet)
- Hålla secrets krypterade (säkerhet)
- Tillåta developers att skapa secrets (self-service)
- Undvika plaintext secrets i Git-historiken
- Integrera med Kubernetes native secrets

Kubernetes Secrets är Base64-encoded, INTE krypterade. Det är osäkert att committa dem i Git.

## Beslut

Vi använder **Bitnami Sealed Secrets** för secrets management.

### Hur det fungerar

```
Developer → Creates Secret → Seals with kubeseal CLI
                                    ↓
                          Commits SealedSecret to Git
                                    ↓
                          ArgoCD syncs to Kubernetes
                                    ↓
                          Sealed Secrets Controller decrypts
                                    ↓
                          Creates native Kubernetes Secret
                                    ↓
                          Pods consume secret
```

### Teknisk stack

**Tool:** Bitnami Sealed Secrets  
**Controller:** Running in Kubernetes (redan uppsatt)  
**CLI:** kubeseal (lokalt hos developers)  
**Storage:** Krypterade SealedSecret-objekt i Git  
**Runtime:** Standard Kubernetes Secrets i kluster

## Alternativ som övervägdes

### 1. Plain Kubernetes Secrets
**Fördelar:**
- Native, ingen extra tooling
- Enkelt att använda

**Nackdelar:**
- Bara Base64, inte krypterade
- Måste hållas utanför Git
- Manuell hantering
- Ingen reproducerbarhet

**Varför inte vald:** Osäkert, inte GitOps-kompatibelt

---

### 2. HashiCorp Vault
**Fördelar:**
- Enterprise-grade secrets management
- Dynamic secrets
- Audit logging
- Access policies

**Nackdelar:**
- Kräver separat Vault-server
- Mer komplext setup
- Kräver Vault-agent i pods
- Higher operational overhead

**Varför inte vald:** Overkill för MVP, mer komplexitet än vi behöver

---

### 3. Azure Key Vault (med CSI driver)
**Fördelar:**
- Hanterad tjänst
- Bra integration med Azure
- Audit logs

**Nackdelar:**
- Kräver Azure (on-prem setup)
- Vendor lock-in
- Mer komplext
- Kostar pengar

**Varför inte vald:** On-prem-miljö, inte Azure-baserat

---

### 4. SOPS (Secrets OPerationS)
**Fördelar:**
- Enkelt, file-baserat
- Kan använda olika backends
- Bra för GitOps

**Nackdelar:**
- Mindre Kubernetes-native
- Kräver manuell SOPS-decrypt i CI
- Mindre visuellt i ArgoCD

**Varför inte vald:** Sealed Secrets är mer Kubernetes-native

---

### 5. Git-crypt
**Fördelar:**
- Transparent encryption i Git
- Enkelt för developers

**Nackdelar:**
- Alla med repo-access kan dekryptera
- Kräver GPG-nycklar
- Mindre Kubernetes-integration

**Varför inte vald:** Sämre access control än Sealed Secrets

---

## Konsekvenser

### Positiva
- ✅ **GitOps-friendly** - Krypterade secrets kan commitas
- ✅ **Kubernetes-native** - Skapar standard Secrets
- ✅ **Enkel rotation** - Re-seal och commit
- ✅ **Namespace-scoped** - Secrets kan inte läcka mellan namespaces
- ✅ **Audit trail** - Git-historik visar när secrets ändrats
- ✅ **Self-service** - Developers kan seala egna secrets
- ✅ **Redan uppsatt** - Controller finns i kluster

### Negativa
- ⚠️ **Kubeseal CLI krävs** - Extra tool att installera
- ⚠️ **Re-encryption vid rotate** - Måste seala om alla secrets
- ⚠️ **Key management** - Controller's private key måste skyddas
- ⚠️ **Ingen dynamic secrets** - Inte lika flexibelt som Vault

### Risker och mitigering
| Risk | Mitigering |
|------|------------|
| Controller går ner | Befintliga secrets fungerar, kan inte skapa nya |
| Private key läcker | Rotate key, re-seal alla secrets |
| Developer kan inte seala | Dokumentation, kubeseal pre-installed |
| Secret i plaintext i commits | Git hooks, code reviews |

---

## Tekniska detaljer

### Installation och setup

**Controller är redan installerad i kluster**, men här är hur det skulle installeras:

```bash
# Helm install (om ej redan gjort)
helm repo add sealed-secrets https://bitnami-labs.github.io/sealed-secrets
helm install sealed-secrets sealed-secrets/sealed-secrets \
  --namespace kube-system
```

**Developer setup:**
```bash
# Install kubeseal CLI (macOS)
brew install kubeseal

# Install kubeseal CLI (Linux)
wget https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.24.0/kubeseal-0.24.0-linux-amd64.tar.gz
tar xfz kubeseal-0.24.0-linux-amd64.tar.gz
sudo install -m 755 kubeseal /usr/local/bin/kubeseal
```

---

### Skapa och seala en secret

**Steg 1: Skapa standard Kubernetes Secret (lokalt, committa EJ)**
```bash
# meeting-service-secrets.yaml (denna fil ska INTE commitas)
kubectl create secret generic meeting-service-secrets \
  --from-literal=postgres-password='SuperSecret123' \
  --from-literal=rabbitmq-password='AnotherSecret456' \
  --dry-run=client -o yaml > meeting-service-secrets.yaml
```

**Steg 2: Seala secreten**
```bash
# Seal secret (produktion)
kubeseal --format yaml \
  --cert https://sealed-secrets.yourdomain.se/v1/cert.pem \
  < meeting-service-secrets.yaml \
  > meeting-service-sealed-secret.yaml

# Resultat: Krypterad SealedSecret som kan commitas
```

**Steg 3: Commit till Git**
```bash
git add meeting-service-sealed-secret.yaml
git commit -m "Add meeting service secrets"
git push
```

**Steg 4: ArgoCD syncar automatiskt**
- ArgoCD ser SealedSecret i Git
- Applicerar den till Kubernetes
- Sealed Secrets Controller dekrypterar
- Native Secret skapas
- Pod kan använda secreten

---

### SealedSecret exempel

**meeting-service-sealed-secret.yaml (committed till Git):**
```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: meeting-service-secrets
  namespace: snacka-prod
spec:
  encryptedData:
    postgres-password: AgBy3i4OJSWK+PiTySYZZA9rO43cGDEq...  # Encrypted!
    rabbitmq-password: AgAbbHJpRQ5gPIa3YQvRm1HZqF2e...       # Encrypted!
  template:
    metadata:
      name: meeting-service-secrets
      namespace: snacka-prod
    type: Opaque
```

**Detta skapar automatiskt en native Secret:**
```yaml
# Kubernetes Secret (skapas av controller, EJ i Git)
apiVersion: v1
kind: Secret
metadata:
  name: meeting-service-secrets
  namespace: snacka-prod
type: Opaque
data:
  postgres-password: U3VwZXJTZWNyZXQxMjM=  # Base64
  rabbitmq-password: QW5vdGhlclNlY3JldDQ1Ng==  # Base64
```

---

### Använda secrets i pods

**Deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: meeting-service
spec:
  template:
    spec:
      containers:
        - name: meeting-service
          image: registry.yourdomain.se/snacka/meeting-service:latest
          env:
            # Från SealedSecret → Secret
            - name: ConnectionStrings__PostgreSQL
              valueFrom:
                secretKeyRef:
                  name: meeting-service-secrets
                  key: postgres-password
            
            - name: RabbitMQ__Password
              valueFrom:
                secretKeyRef:
                  name: meeting-service-secrets
                  key: rabbitmq-password
```

---

### Secret rotation

**När en secret behöver roteras:**

```bash
# 1. Skapa ny secret (lokalt)
kubectl create secret generic meeting-service-secrets \
  --from-literal=postgres-password='NewPassword789' \
  --from-literal=rabbitmq-password='NewRabbitPW!' \
  --dry-run=client -o yaml > meeting-service-secrets.yaml

# 2. Re-seal
kubeseal --format yaml \
  --cert https://sealed-secrets.yourdomain.se/v1/cert.pem \
  < meeting-service-secrets.yaml \
  > meeting-service-sealed-secret.yaml

# 3. Commit och push
git add meeting-service-sealed-secret.yaml
git commit -m "Rotate meeting service secrets"
git push

# 4. ArgoCD syncar → Controller skapar ny Secret
# 5. Pods behöver restartas för att läsa nya secrets
kubectl rollout restart deployment/meeting-service -n snacka-prod
```

---

### Scope och security

**Namespace-scoped encryption:**
```bash
# Sealed secret kan BARA dekrypteras i sitt namespace
kubeseal --format yaml \
  --namespace snacka-prod \  # <-- Locked till namespace
  < secret.yaml > sealed-secret.yaml
```

**Fördelar:**
- Secret kan inte användas i annat namespace
- Även om SealedSecret läcker kan den inte dekrypteras i annat namespace
- Extra säkerhetslager

---

### Backup och disaster recovery

**Controller's private key:**
```bash
# Backup controller key (CRITICAL!)
kubectl get secret -n kube-system \
  -l sealedsecrets.bitnami.com/sealed-secrets-key \
  -o yaml > sealed-secrets-key-backup.yaml

# Lagra SÄKERT (ej Git!)
# - Password manager
# - Hardware security module
# - Encrypted backup storage
```

**Vid disaster recovery:**
```bash
# Restore key
kubectl apply -f sealed-secrets-key-backup.yaml

# Restart controller
kubectl rollout restart deployment/sealed-secrets-controller \
  -n kube-system
```

---

### CI/CD integration

**I CI pipeline (GitHub Actions):**
```yaml
- name: Seal secrets for production
  run: |
    # Create secret
    kubectl create secret generic meeting-service-secrets \
      --from-literal=api-key=${{ secrets.API_KEY }} \
      --dry-run=client -o yaml > secret.yaml
    
    # Seal it
    kubeseal --format yaml \
      --cert https://sealed-secrets.yourdomain.se/v1/cert.pem \
      < secret.yaml > sealed-secret.yaml
    
    # Commit sealed secret
    git add sealed-secret.yaml
    git commit -m "Update secrets"
    git push
```

---

### Debugging

**Kontrollera om secret är dekrypterad:**
```bash
# Se SealedSecret
kubectl get sealedsecret meeting-service-secrets -n snacka-prod -o yaml

# Se om native Secret skapats
kubectl get secret meeting-service-secrets -n snacka-prod

# Dekryptera secret (för debugging)
kubectl get secret meeting-service-secrets -n snacka-prod -o jsonpath='{.data.postgres-password}' | base64 -d
```

**Controller logs:**
```bash
kubectl logs -n kube-system -l app.kubernetes.io/name=sealed-secrets
```

---

### Best practices

**1. Separera secrets per service**
```
meeting-service-secrets
webhook-handler-secrets
presence-service-secrets
```
Inte en stor secret för allt.

**2. Använd descriptive keys**
```yaml
postgres-connection-string  # Bra
db-pass                     # Dåligt
```

**3. Versionera secrets**
```bash
git log meeting-service-sealed-secret.yaml
# Se när secrets ändrades
```

**4. Aldrig commit plaintext secrets**
```bash
# .gitignore
*-secrets.yaml
!*-sealed-secret.yaml
```

**5. Dokumentera vad varje secret innehåller**
```yaml
# meeting-service-sealed-secret.yaml
# Contains:
# - postgres-password: PostgreSQL database password
# - rabbitmq-password: RabbitMQ connection password
# - jwt-signing-key: JWT token signing key
```

---

## Jämförelse med Vault (framtida migration)

**Om vi växer och behöver mer:**

| Feature | Sealed Secrets | Vault |
|---------|----------------|-------|
| Dynamic secrets | ❌ | ✅ |
| Secret rotation | Manual | Automatic |
| Audit logs | Via Git | Built-in |
| Access policies | Namespace | Granular |
| Setup complexity | Low | High |
| Operational overhead | Low | Medium-High |
| Cost | Free | Self-hosted: Free, Enterprise: $$ |

**Migration-path:**
- MVP: Sealed Secrets ✅
- v2: Utvärdera Vault om behov finns
- Migration: Gradvis, service för service

---

## Implementationsplan

### Vecka -2: Setup
- [x] Verifiera Sealed Secrets Controller i kluster ✅
- [ ] Installera kubeseal CLI på alla dev-maskiner
- [ ] Skapa dokumentation för developers
- [ ] Backup controller's private key

### Sprint 1: First secrets
- [ ] Seal PostgreSQL credentials
- [ ] Seal RabbitMQ credentials
- [ ] Seal API keys för externa services
- [ ] Test i dev-miljö

### Sprint 2-6: Rollout
- [ ] Seal alla service secrets
- [ ] Dokumentera rotation-process
- [ ] Implementera automated rotation (om behövs)

### Sprint 7: Production
- [ ] Verify alla secrets i prod
- [ ] Test rotation i prod
- [ ] Runbook för troubleshooting

---

## Länkar

- [Sealed Secrets GitHub](https://github.com/bitnami-labs/sealed-secrets)
- [Sealed Secrets dokumentation](https://sealed-secrets.netlify.app/)
- [GitOps med Sealed Secrets](https://blog.gitguardian.com/sealed-secrets/)

---

*Senast uppdaterad: 2025-02-11*
