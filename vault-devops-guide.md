# HashiCorp Vault: The Complete DevOps Guide (Basic to Real-World)

A single reference for learning, practising and running HashiCorp Vault. Every concept comes with its theory, a diagram where useful, and the commands to try it yourself. Work through it in order the first time, then use it as a reference.

> [!WARNING]
> **Lab vs production.** The setup in this guide (HTTP, one unseal key, keys stored in a file) is for learning on a laptop. Section 17 lists what changes in production.

---

## Vault at a glance

```mermaid
mindmap
  root((Vault))
    Unlock
      Seal and unseal
      Shamir key shares
      Auto-unseal with KMS
    Identity
      Auth methods
      Tokens
      Policies
    Secrets
      KV v2 static
      Database dynamic
      Transit encryption
    Safety
      Leases and revocation
      Response wrapping
      Audit devices
```

### Six questions Vault answers

| Question | Vault feature | Section |
|---|---|---|
| Is Vault unlocked and ready? | Seal and unseal | [4](#4-seal-unseal-and-initialization) |
| Who are you? | Auth methods | [6](#6-authentication-methods) |
| What are you allowed to do? | Policies | [7](#7-policies-authorization) |
| Where is the secret, or who creates it? | Secrets engines | [8](#8-secrets-engines) to [11](#11-transit-encryption-as-a-service) |
| How long is this credential valid? | Tokens and leases | [5](#5-tokens), [10](#10-dynamic-secrets-and-leases) |
| Who accessed what, and when? | Audit devices | [13](#13-audit-devices) |

### The whole model in one line

```
login (auth method)  →  token + policies  →  request checked by policy  →  secrets engine  →  audit log
```

### Where to start

| You are a... | Read first | Then |
|---|---|---|
| Beginner | 1, 2, 3, 4, 5 | 9 (KV), 7 (policies), 6.4 (userpass) |
| Developer | 6.6 (AppRole), 9, 14, 15 | 12 (wrapping), 16.1 |
| DevOps or SRE | 2, 4, 13, 16, 17 | 6.7 to 6.9, 10, 18 |
| Security engineer | 3.3, 7, 13, 17 | 10, 11, 16.7 |

### Concepts at a glance

| Concept | One-line meaning | Lifetime |
|---|---|---|
| Unseal key | Piece of the key that unlocks Vault | Until rekeyed |
| Root token | All-powerful admin token | Forever, so revoke it |
| Service token | Normal client credential (`hvs.`) | Minutes to hours |
| Batch token | Lightweight, non-renewable token (`hvb.`) | Minutes |
| AppRole Secret ID | One-time app password | Seconds to minutes |
| Dynamic secret | Credential Vault creates on demand | Lease duration |
| Wrapping token | Single-use envelope for a secret | Seconds to minutes |


---

## Table of Contents

- [Vault at a glance](#vault-at-a-glance)

1. [What is Vault and why it exists](#1-what-is-vault-and-why-it-exists)
2. [Lab setup on Ubuntu 24.04](#2-lab-setup-on-ubuntu-2404)
3. [Architecture](#3-architecture)
4. [Seal, unseal and initialization](#4-seal-unseal-and-initialization)
5. [Tokens](#5-tokens)
6. [Authentication methods](#6-authentication-methods)
7. [Policies (authorization)](#7-policies-authorization)
8. [Secrets engines](#8-secrets-engines)
9. [KV secrets engine and versioning](#9-kv-secrets-engine-and-versioning)
10. [Dynamic secrets and leases](#10-dynamic-secrets-and-leases)
11. [Transit: encryption as a service](#11-transit-encryption-as-a-service)
12. [Response wrapping](#12-response-wrapping)
13. [Audit devices](#13-audit-devices)
14. [The Vault HTTP API](#14-the-vault-http-api)
15. [Vault Agent](#15-vault-agent)
16. [Real-world DevOps patterns](#16-real-world-devops-patterns)
17. [Production checklist](#17-production-checklist)
18. [Troubleshooting](#18-troubleshooting)
19. [Command cheat sheet](#19-command-cheat-sheet)
20. [Learning path and practice labs](#20-learning-path-and-practice-labs)
21. [What this guide skips on purpose](#21-what-this-guide-skips-on-purpose)

---

## 1. What is Vault and why it exists

### The problem: secret sprawl

Without a secrets manager, secrets end up in:

- Git repositories (`.env` files, config files, CI variables)
- Shared chat messages and wikis
- Long-lived database passwords that nobody dares rotate
- Cloud keys with far more permissions than needed

When one of these leaks, you often don't know who accessed it, where it is used, or how to rotate it safely.

### What Vault does

Vault is a central service for storing, generating, and controlling access to secrets.

| Capability | What it means |
|---|---|
| **Secure storage** | Secrets are encrypted before they reach disk |
| **Identity-based access** | Every request is authenticated and checked against a policy |
| **Dynamic secrets** | Vault creates short-lived credentials on demand (DB users, cloud keys) |
| **Leasing and revocation** | Every dynamic secret expires, and can be revoked early |
| **Encryption as a service** | Apps send data to Vault to encrypt, without holding keys |
| **Audit** | Every request and response is logged |

### Core vocabulary

| Term | Meaning |
|---|---|
| **Seal / unseal** | Vault starts locked (sealed). Unsealing lets it decrypt its data |
| **Token** | The credential every request uses. All auth methods end by issuing a token |
| **Auth method** | A way to prove identity (userpass, AppRole, GitHub, Kubernetes...) |
| **Policy** | Rules saying which paths a token may access and how |
| **Secrets engine** | A plugin mounted at a path that stores or generates secrets |
| **Lease** | A time limit attached to a dynamic secret or token |
| **Audit device** | A destination for the log of every request |
| **Storage backend** | Where Vault's encrypted data lives (we use integrated storage, "raft") |

---

## 2. Lab setup on Ubuntu 24.04

### 2.1 Install from the official repository

```bash
sudo apt update && sudo apt install -y gpg wget lsb-release curl jq

wget -O- https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update && sudo apt install -y vault
vault --version
```

### 2.2 Option A: dev mode (quickest, for the first 10 minutes)

Dev mode is in-memory, auto-unsealed, HTTP only, and loses all data on exit. Never use it for anything real.

```bash
vault server -dev
# In a second terminal:
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='<root token printed by the server>'
vault status
```

### 2.3 Option B: persistent server with systemd (recommended for learning)

Write the config file:

```bash
sudo tee /etc/vault.d/vault.hcl > /dev/null <<'EOF'
ui            = true
disable_mlock = true   # required to be set explicitly with raft storage; lab only

storage "raft" {
  path    = "/opt/vault/data"
  node_id = "node1"
}

listener "tcp" {
  address     = "127.0.0.1:8200"
  tls_disable = 1      # lab only. Production must use TLS (section 17)
}

api_addr     = "http://127.0.0.1:8200"
cluster_addr = "http://127.0.0.1:8201"
EOF

sudo mkdir -p /opt/vault/data
sudo chown -R vault:vault /opt/vault/data
```

Start it:

```bash
sudo systemctl enable --now vault
sudo systemctl status vault --no-pager
```

Initialize once. For a lab, 1 share is fine. Section 4 explains shares and thresholds:

```bash
export VAULT_ADDR='http://127.0.0.1:8200'
vault operator init -key-shares=1 -key-threshold=1 | tee ~/vault-keys.txt
chmod 600 ~/vault-keys.txt
```

Unseal and log in:

```bash
vault operator unseal      # paste Unseal Key 1
vault login                # paste Initial Root Token (starts with hvs.)
vault status               # Initialized true, Sealed false
```

Make the address permanent:

```bash
echo "export VAULT_ADDR='http://127.0.0.1:8200'" >> ~/.bashrc
```

> [!CAUTION]
> **Never commit secrets to Git.** If you keep this guide in a repository, add this `.gitignore`:
>
> ```
> vault-keys.txt
> *.token
> .vault-token
> *.snap
> ```

### 2.4 Start over (lab only)

Use this if you lose your keys or want a clean Vault. It destroys all data.

```bash
sudo systemctl stop vault
sudo rm -rf /opt/vault/data/*
sudo systemctl start vault
```

Then run `vault operator init` again.

---

## 3. Architecture

### 3.1 The big picture

```text
CLIENTS                   VAULT SERVER  (3 raft nodes in production)            EXTERNAL SYSTEMS


┌──────────────────┐       ┌────────────────────────────────────────────┐
│ Humans           │──┬───►│ HTTP API :8200  (TLS in production)        │
│ CLI, Web UI, SSO │  │    └────────────────────────────────────────────┘
└──────────────────┘  │                          ▼
                      │    ┌────────────────────────────────────────────┐       ┌──────────────────────┐
┌──────────────────┐  │    │ VAULT CORE                                 │ verify│ Identity providers   │
│ Applications     │──├    │                                            │◄─────►│ OIDC, LDAP, GitHub   │
│ SDK, Vault Agent │  │    │ [1] Auth ─► [2] Token ─► [3] Policy        │       └──────────────────────┘
└──────────────────┘  │    │     who?        ttl,policies  allow/deny   │
                      │    │                                │           │       ┌──────────────────────┐
┌──────────────────┐  │    │                                ▼           │ create│ Target systems       │
│ CI/CD pipelines  │──├    │ [4] Secrets engines                        │──────►│ PostgreSQL, AWS, CAs │
│ GitHub, Jenkins  │  │    │     KV · Database · Transit · AWS · PKI    │       └──────────────────────┘
└──────────────────┘  │    │                                            │
                      │    │ Lease manager : renew, expire, revoke      │ log   ┌──────────────────────┐
┌──────────────────┐  │    │ [5] Audit broker : logs every request      │──────►│ Audit log            │
│ Kubernetes pods  │──┘    │                                            │       │ file, syslog, SIEM   │
│ Injector, VSO    │       └────────────────────────────────────────────┘       └──────────────────────┘
└──────────────────┘                             ▼
                           ┌────────────────────────────────────────────┐
                           │ SECURITY BARRIER   AES-256-GCM             │
                           └────────────────────────────────────────────┘
                                                 ▼                              ┌──────────────────────┐
                           ┌────────────────────────────────────────────┐ unseal│ Cloud KMS            │
                           │ Raft storage   /opt/vault/data             │◄─────►│ auto-unseal          │
                           └────────────────────────────────────────────┘       └──────────────────────┘
                           Sealed on every start. Unseal with Shamir
                           key shares or automatically with a cloud KMS
```

**Flow of one request:** 1 login through an auth method, 2 a token with policies is issued, 3 the policy engine allows or denies, 4 the secrets engine reads or generates the secret, 5 the request and response are logged.

The same system as a Mermaid diagram (GitHub draws this as a graphic):

```mermaid
flowchart TB
    subgraph CL["Clients"]
        H["Humans<br/>CLI, Web UI, SSO"]
        A["Applications<br/>SDK, Vault Agent"]
        P["CI/CD pipelines<br/>GitHub Actions, Jenkins"]
        K["Kubernetes pods<br/>Injector, VSO"]
    end

    LB["Load balancer or DNS<br/>health check: /v1/sys/health"]

    subgraph VC["Vault cluster: 3 raft nodes"]
        API["HTTP API :8200"]
        AUTH["1. Auth methods<br/>who are you?"]
        TOK["2. Token store<br/>token + TTL + policies"]
        POL["3. Policy engine<br/>what may you do?"]
        ENG["4. Secrets engines<br/>KV, Database, Transit, PKI, AWS"]
        LM["Lease manager<br/>renew and revoke"]
        AUD["5. Audit broker<br/>logs every request"]
        BAR["Security barrier<br/>AES-256-GCM"]
        ST[("Raft storage<br/>/opt/vault/data")]
        API --> AUTH --> TOK --> POL --> ENG
        ENG --> LM
        API -.-> AUD
        ENG --> BAR --> ST
    end

    H --> LB
    A --> LB
    P --> LB
    K --> LB
    LB --> API

    IDP["Identity providers<br/>OIDC, LDAP, GitHub, K8s API, AWS IAM"]
    TGT["Target systems<br/>PostgreSQL, AWS, CAs"]
    LOG["Audit log<br/>file, syslog, SIEM"]
    KMS["Cloud KMS<br/>auto-unseal"]

    AUTH <-.-> IDP
    ENG -.-> TGT
    AUD --> LOG
    BAR <-.-> KMS
```

### 3.2 Components and what each one does

| Component | Job | Analogy | Where you configure it |
|---|---|---|---|
| **HTTP API** | The only way in. CLI, UI and SDKs all call it | Reception desk | `listener` in `vault.hcl` |
| **Auth methods** | Check identity and map it to policies | ID check at the door | `vault auth enable ...` |
| **Token store** | Issues and tracks tokens, TTLs, parent/child links | Visitor badge printer | `vault token ...` |
| **Policy engine** | Allows or denies each request by path and capability | Badge reader on each door | `vault policy write ...` |
| **Secrets engines** | Store or generate secrets at mounted paths | The rooms behind the doors | `vault secrets enable ...` |
| **Lease manager** | Tracks expiry of dynamic secrets and tokens, revokes on schedule | Visitor-badge expiry | `vault lease ...` |
| **Audit broker** | Writes a log entry for every request and response | CCTV and visitor log | `vault audit enable ...` |
| **Security barrier** | Encrypts everything before it reaches storage | The safe's steel walls | Automatic |
| **Storage backend** | Holds the encrypted data (integrated raft storage) | The basement archive | `storage` in `vault.hcl` |
| **Seal** | Keeps the root key locked until unsealed | The safe's lock | `seal` in `vault.hcl`, `vault operator unseal` |

### 3.3 The security barrier and the key hierarchy

Vault protects data in layers. Even the files on disk are useless without the unseal keys.

```
                       ┌────────────────────────────────────────────┐
  YOU / KMS hold ────► │  Unseal key shares (Shamir)  or  cloud KMS │
                       └───────────────────┬────────────────────────┘
                                           │ reconstruct / decrypt
                                           ▼
                       ┌────────────────────────────────────────────┐
  in storage,          │  Root key   (never stored in readable form) │
  encrypted            └───────────────────┬────────────────────────┘
                                           │ decrypts
                                           ▼
                       ┌────────────────────────────────────────────┐
  in storage,          │  Encryption key  (rotatable)               │
  encrypted            └───────────────────┬────────────────────────┘
                                           │ encrypts / decrypts
                                           ▼
                       ┌────────────────────────────────────────────┐
  on disk, ciphertext  │  Your data: secrets, policies, tokens,     │
                       │  leases, auth config                       │
                       └────────────────────────────────────────────┘
```

| What an attacker steals | Can they read secrets? |
|---|---|
| The disk or a backup snapshot | **No.** Everything is ciphertext |
| The disk and one unseal key share (threshold 3) | **No.** One share reveals nothing |
| A valid token with the `app-read` policy | Only what that policy allows, until the token expires |
| The root token | **Yes, everything.** This is why you revoke it |
| Memory of a running, unsealed Vault | Possibly. Hence `mlock`, TLS, and host hardening in production |

### 3.4 Vault states

```mermaid
stateDiagram-v2
    [*] --> Uninitialized: first start, empty storage
    Uninitialized --> Sealed: vault operator init
    Sealed --> Sealed: each unseal key adds progress
    Sealed --> Unsealed: threshold of keys reached
    Unsealed --> Sealed: vault operator seal, restart or reboot
    Unsealed --> Unsealed: serving requests
```

`vault status` tells you which state you are in:

| `Initialized` | `Sealed` | Meaning | Next step |
|---|---|---|---|
| false | true | Brand-new Vault | `vault operator init` |
| true | true | Locked | `vault operator unseal` (repeat until threshold) |
| true | false | Working | `vault login` and use it |

### 3.5 Request lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant V as Vault API
    participant T as Token store
    participant P as Policy engine
    participant S as Secrets engine
    participant B as Barrier and storage
    participant L as Audit log

    C->>V: GET /v1/secret/data/myapp/config (X-Vault-Token)
    V->>L: log request
    V->>T: is the token valid and unexpired?
    T-->>V: yes, policies: dev-rw, default
    V->>P: path + capability allowed?
    P-->>V: allow (read on secret/data/myapp/*)
    V->>S: route by prefix secret/ to KV v2
    S->>B: read and decrypt
    B-->>S: plaintext secret
    S-->>V: response
    V->>L: log response (values HMAC-hashed)
    V-->>C: 200 OK + secret
```

**Worked example.** Alice runs `vault kv get secret/myapp/config`:

| Step | What happens | If it fails |
|---|---|---|
| 1 | CLI sends `GET /v1/secret/data/myapp/config` with her token in `X-Vault-Token` | `connection refused`: wrong `VAULT_ADDR` or server down |
| 2 | The audit broker logs the request | If every audit device is down, Vault **refuses the request** |
| 3 | Token store checks the token exists and has not expired | `permission denied` or `missing client token` |
| 4 | Policy engine matches `secret/data/myapp/config` against her policies and finds `read` | `permission denied`: usually the KV v2 `data/` path mistake |
| 5 | Router sends the request to the engine mounted at `secret/` | `no handler for route`: nothing is mounted there |
| 6 | KV engine reads through the barrier and decrypts | `Vault is sealed` (503) |
| 7 | The response is logged, with values hashed, and returned | |

### 3.6 Everything is a path

Vault routes every request by path prefix. This is the single most useful idea for reading policies and API calls.

| Path prefix | What lives there | Example |
|---|---|---|
| `sys/` | Vault's own administration | `sys/policies/acl/app-read`, `sys/mounts`, `sys/health` |
| `auth/` | Auth methods | `auth/approle/login`, `auth/userpass/users/alice` |
| `secret/` | KV engine (name chosen when you mount it) | `secret/data/myapp/config` |
| `database/` | Database engine | `database/creds/readonly` |
| `transit/` | Transit engine | `transit/encrypt/orders` |
| `identity/` | Entities and groups (who is who across auth methods) | `identity/entity/name/alice` |
| `cubbyhole/` | Private scratch space for each token. Used by response wrapping | `cubbyhole/` |

Explore any path:

```bash
vault path-help secret/        # what the engine at this path supports
vault path-help sys/mounts
vault secrets list             # all mounts and their types
vault auth list
```

CLI commands are shortcuts over this path model: `vault read`, `vault write`, `vault list` and `vault delete` work on any path, while `vault kv ...` adds KV conveniences.

### 3.7 Deployment topologies

**A. Dev mode.** One process, in memory, auto-unsealed, no TLS. For the first ten minutes of learning only.

**B. Single node lab (this guide).** Raft storage on local disk, manual unseal, HTTP on localhost.

**C. Production HA cluster.** Three or five nodes, TLS, auto-unseal, snapshots.

```mermaid
flowchart LR
    LB["Load balancer<br/>routes to healthy nodes"]
    subgraph RAFT["Raft cluster: quorum is 2 of 3"]
        N1["Node 1<br/>ACTIVE leader<br/>serves requests"]
        N2["Node 2<br/>STANDBY<br/>forwards to active"]
        N3["Node 3<br/>STANDBY<br/>forwards to active"]
    end
    KMS["Cloud KMS<br/>auto-unseal"]
    SNAP["Snapshots<br/>object storage"]
    LB --> N1
    LB -.-> N2
    LB -.-> N3
    N1 <-->|"replicate :8201"| N2
    N1 <-->|"replicate :8201"| N3
    N2 <-->|"heartbeat"| N3
    KMS -.-> N1
    KMS -.-> N2
    KMS -.-> N3
    N1 -->|"raft snapshot"| SNAP
```

- Only one node is **active** at a time. Standbys forward client requests to it (or redirect clients) and take over if it fails.
- Raft needs a **majority** (quorum) to commit writes:

| Nodes | Failures tolerated | Typical use |
|---|---|---|
| 1 | 0 | Lab |
| 3 | 1 | Standard production |
| 5 | 2 | Higher availability requirements |

- An even node count adds cost without adding fault tolerance. Use 3 or 5.

**D. Kubernetes integration.** Pods authenticate with their service account. A Vault Agent sidecar fetches secrets and renders them as files.

```mermaid
flowchart LR
    subgraph K8S["Kubernetes cluster"]
        POD["App pod<br/>service account: myapp"]
        AG["Vault Agent sidecar"]
        POD --- AG
    end
    VLT["Vault"]
    K8API["Kubernetes API<br/>TokenReview"]
    AG -->|"1. login with service account JWT"| VLT
    VLT -->|"2. verify the JWT"| K8API
    VLT -->|"3. return a Vault token"| AG
    AG -->|"4. read secrets"| VLT
    AG -->|"5. render files into the pod"| POD
```

### 3.8 Ports, files and paths on your Ubuntu lab

| Item | Value | Purpose |
|---|---|---|
| API and UI port | `8200` | Clients and the web UI |
| Cluster port | `8201` | Node-to-node traffic (raft, request forwarding) |
| Binary | `/usr/bin/vault` | The Vault executable |
| Service unit | `/usr/lib/systemd/system/vault.service` | How systemd starts Vault |
| Config | `/etc/vault.d/vault.hcl` | Listener, storage, seal, UI |
| Data | `/opt/vault/data` | Encrypted raft storage |
| Audit log | `/var/log/vault/audit.log` | Created in section 13 |
| Your token | `~/.vault-token` | Saved by `vault login` |
| Your keys (lab only) | `~/vault-keys.txt` | Unseal keys and root token. **Never commit** |
| Address variable | `VAULT_ADDR` | Where the CLI sends requests |
| Token variable | `VAULT_TOKEN` | Overrides the saved token for one command |

---

## 4. Seal, unseal and initialization

### 4.1 Concepts

- **Sealed**: Vault has the encrypted data but cannot decrypt it. It cannot serve any secret.
- **Unsealed**: Vault holds the root key in memory and works normally.
- Vault is **sealed on every start**: reboot, service restart, or an explicit `vault operator seal`.

### 4.2 Initialization

`init` runs once on a brand-new Vault. It generates the root key, splits the unseal key into shares, and prints an initial root token.

```bash
vault operator init -key-shares=5 -key-threshold=3
```

| Flag | Meaning |
|---|---|
| `-key-shares=N` | Create N unseal key pieces (Shamir's Secret Sharing) |
| `-key-threshold=T` | Any T of the N pieces unseal Vault (T cannot exceed N) |

Example with 5 shares and threshold 3: you get Keys 1 to 5. **Any 3 different keys** unseal Vault. No single key reveals anything. Two people can lose their keys and Vault still opens.

Defaults are 5 shares and threshold 3. The lab uses `1` and `1` for simplicity.

### 4.3 Unsealing

Run the command once per key, pasting a **different** key each time:

```bash
vault operator unseal     # key A  -> Unseal Progress 1/3
vault operator unseal     # key B  -> Unseal Progress 2/3
vault operator unseal     # key C  -> Sealed false
```

Order doesn't matter. Repeating the same key doesn't count.

```bash
vault status              # Sealed false means ready
vault operator seal       # lock Vault immediately (emergency or practice)
```

### 4.4 What the init output means

```
Unseal Key 1..N     the shares. Distribute to different trusted people
Initial Root Token  all-powerful admin token. Use once, then revoke
```

Vault does not keep copies. If you lose enough keys, the data is permanently unreadable.

### 4.5 Rekey and rotate

```bash
# Change the shares/threshold. Needs a quorum of current unseal keys
vault operator rekey -init -key-shares=5 -key-threshold=3
vault operator rekey                      # run repeatedly, pasting current unseal keys, until done

# Rotate the data-encryption key (old data stays readable)
vault operator rotate
vault operator key-status
```

Rekey when a key holder leaves the company or a key may have leaked.

### 4.6 Auto-unseal (the production answer)

Manual unsealing doesn't scale: a node restarting at 3 AM needs several humans. **Auto-unseal** lets Vault delegate protection of the root key to a trusted external service (AWS KMS, Azure Key Vault, GCP KMS, or another Vault's Transit engine).

```
 Manual:       Vault restarts → waits for humans with key shares
 Auto-unseal:  Vault restarts → asks KMS to decrypt root key → unsealed in seconds
```

Add a `seal` stanza to the config (AWS example):

```hcl
seal "awskms" {
  region     = "ap-south-1"
  kms_key_id = "alias/vault-unseal"
}
```

The server needs IAM permission to use that key, usually through an EC2 instance role. Two differences from manual unsealing:

- `init` produces **recovery keys** instead of unseal keys: `vault operator init -recovery-shares=5 -recovery-threshold=3`. Recovery keys authorize sensitive operations (such as generating a new root token) but cannot unseal.
- Migrating from manual to auto-unseal: add the `seal` stanza, restart, then `vault operator unseal -migrate`.

> [!TIP]
> **Remember**
> - Unseal keys **open Vault**. Tokens **identify clients**. They are different things.
> - Every restart means sealed. Production solves this with auto-unseal.
> - `init` runs once. Lose enough keys and the data is gone for good.

---

## 5. Tokens

A token is the credential for every Vault request. Whatever auth method you use, the result is a token.

### 5.1 Anatomy of a token

```bash
vault token lookup
```

| Field | Meaning |
|---|---|
| `id` | The token string itself (secret) |
| `accessor` | A harmless handle for the token. Lets you look up or revoke it without knowing the token |
| `policies` | What the token may do |
| `ttl` / `expire_time` | Remaining life |
| `renewable` | Whether the TTL can be extended |
| `orphan` | Whether it has no parent |
| `num_uses` | Remaining uses (0 means unlimited) |

### 5.2 Token types

| Type | Prefix | Characteristics |
|---|---|---|
| **Service** (default) | `hvs.` | Stored on disk, renewable, can have children, full features |
| **Batch** | `hvb.` | Encrypted blob, not stored, cheap and fast, not renewable, no children. For high-volume short work |
| **Recovery** | `hvr.` | Used with auto-unseal for recovery operations |

Older Vault versions used prefixes `s.`, `b.`, `r.`.

```bash
vault token create -type=batch -policy=default -ttl=10m
```

### 5.3 Create tokens

```bash
vault token create -policy=app-read -ttl=15m -display-name=demo
vault token create -policy=app-read -ttl=1h -explicit-max-ttl=4h
vault token create -policy=app-read -use-limit=2          # dies after 2 uses
vault token create -policy=app-read -period=24h           # periodic token
vault token create -policy=app-read -orphan               # no parent
vault token create -policy=app-read -format=json | jq -r .auth.client_token
```

Use a token for one command without switching your shell identity:

```bash
VAULT_TOKEN=<token> vault kv get secret/myapp/config
```

### 5.4 Important token behaviours

**TTL and max TTL.** A token expires at its TTL unless renewed. It can never live past its max TTL no matter how often it is renewed. The root token has no TTL, which is exactly why it is dangerous.

**Parent and child.** A token created by another token is its child. **Revoking a parent revokes all its children.** An *orphan* token has no parent, so it survives the parent's revocation.

**Periodic tokens.** Have no max TTL. Each renewal resets the TTL to the period. Ideal for long-running services that renew regularly, because they live as long as they keep renewing and die soon after they stop.

**Use limits.** `-use-limit=1` gives a token that works once. Useful for handing a one-time credential to a bootstrap script.

**Token roles.** A reusable template that fixes allowed policies, TTL, and orphan status, so people creating tokens can't exceed it:

```bash
vault write auth/token/roles/ci-role \
    allowed_policies="app-read,ci-deploy" \
    orphan=true \
    renewable=true \
    token_period=1h

vault token create -role=ci-role
```

Parent and child tokens, and what revoking a parent does:

```
 root token  hvs.AAA
  ├── token B (child)
  │     └── token D (grandchild)
  ├── token C (child)
  └── token E created with -orphan  (no parent, in its own tree)

 vault token revoke <B>   →  B and D die.  C and E survive.
 vault token revoke <A>   →  A, B, C, D die.  E survives (orphan).
```

### 5.5 Renew, inspect and revoke

```bash
vault token renew                        # renew your own token
vault token renew -increment=2h <token>
vault token lookup <token>
vault token lookup -accessor <accessor>
vault token capabilities <token> secret/data/myapp/config
vault token revoke <token>
vault token revoke -accessor <accessor>  # revoke without knowing the token
vault token revoke -mode=path auth/userpass/   # revoke all tokens from an auth path
```

### 5.6 The root token

The root token has the `root` policy (everything, no expiry). Rules:

1. Use it only for initial setup.
2. Create real admin policies and users.
3. Revoke it: `vault token revoke <root-token>`.
4. If you need one again, generate it with a quorum of unseal keys, which leaves an audit trail:

```bash
vault operator generate-root -init       # prints a nonce and OTP
vault operator generate-root             # paste unseal keys until threshold, then decode with the OTP
```

### 5.6.1 Token workflow in the real world

```
Human logs in (OIDC/userpass)  → token TTL 1 to 8 hours, not renewable beyond max
App logs in (AppRole/K8s/JWT)  → token TTL 15 to 60 minutes, renewed by Vault Agent
CI job logs in                 → token TTL 10 to 15 minutes, use-limited or short-lived
Nobody uses root               → revoked after bootstrap
```

> [!TIP]
> **Remember**
> - Every auth method ends by issuing a token.
> - Short TTLs limit the damage of a leak. Revoking a parent kills its children.
> - Never use the root token for daily work.

---

## 6. Authentication methods

### 6.1 How they work

Every auth method follows the same pattern: **prove identity → Vault maps it to policies → Vault returns a token.**

```mermaid
flowchart LR
    A[Client presents proof<br/>password, role_id+secret_id,<br/>JWT, cloud identity] --> B[Auth method verifies it]
    B --> C[Maps identity to policies]
    C --> D[Vault returns token with TTL]
    D --> E[Client uses token on requests]
```

Manage auth methods:

```bash
vault auth list
vault auth enable <type>                  # mounts at auth/<type>/
vault auth enable -path=corp-ldap ldap    # custom path
vault auth disable <type>                 # removes the method and tokens it issued
vault auth tune -default-lease-ttl=1h userpass/
```

### 6.2 Human vs system authentication

| | Human methods | System methods |
|---|---|---|
| **Examples** | userpass, LDAP, OIDC/SSO, GitHub | AppRole, Kubernetes, AWS, Azure, GCP, JWT |
| **Who** | A person at a keyboard | An app, server, pipeline |
| **Proof** | Password, SSO login, MFA | Role ID + Secret ID, or platform-issued identity |
| **Interactive** | Yes | No, must run unattended |
| **Token life** | Hours | Minutes, renewable |

Rule of thumb: **humans authenticate through your company identity provider, machines authenticate through the platform they run on.** Avoid long-lived static credentials for either.

Prepare two policies first, because auth methods hand them out:

```bash
vault secrets enable -path=secret kv-v2
vault kv put secret/myapp/config username=admin password=pass1

vault policy write app-read - <<'EOF'
path "secret/data/myapp/*"     { capabilities = ["read"] }
path "secret/metadata/myapp/*" { capabilities = ["list", "read"] }
EOF

vault policy write dev-rw - <<'EOF'
path "secret/data/myapp/*"     { capabilities = ["create", "read", "update", "delete", "list"] }
path "secret/metadata/myapp/*" { capabilities = ["list", "read", "delete"] }
EOF
```

### 6.3 Token auth (built in)

Always enabled, cannot be disabled. See [section 5](#5-tokens).

### 6.4 Username and password (userpass)

Simple and good for labs, and for small teams or break-glass accounts. For real teams prefer LDAP or OIDC.

```bash
vault auth enable userpass

vault write auth/userpass/users/alice \
    password='Alice@123' \
    token_policies=dev-rw \
    token_ttl=1h

# Log in. -no-store keeps you as root in your shell
vault login -no-store -method=userpass username=alice
```

To actually become Alice:

```bash
vault login -method=userpass username=alice      # prompts for the password
vault token lookup                               # shows alice's policies
vault policy list                                # permission denied (least privilege)
vault login                                      # paste root token to switch back
```

Manage users:

```bash
vault list auth/userpass/users
vault read auth/userpass/users/alice
vault write auth/userpass/users/alice/password password='NewPass#1'
vault delete auth/userpass/users/alice
```

### 6.5 GitHub

Developers log in with a GitHub personal access token. Vault asks GitHub which organization and teams the user belongs to, and teams map to policies. Vault holds no passwords, and leaving the GitHub org removes access.

```bash
vault auth enable github
vault write auth/github/config organization=my-org
vault write auth/github/map/teams/developers value=dev-rw
vault write auth/github/map/users/octocat value=app-read     # map one user

vault login -method=github token=<github-personal-access-token>
```

Needs a real GitHub organization. In larger companies, OIDC through your SSO provider (Okta, Azure AD, Google) replaces this and adds MFA:

```bash
vault auth enable oidc
vault write auth/oidc/config oidc_discovery_url="https://your-idp.example.com" \
    oidc_client_id="vault" oidc_client_secret="<secret>" default_role="dev"
vault write auth/oidc/role/dev allowed_redirect_uris="http://localhost:8250/oidc/callback" \
    user_claim="email" groups_claim="groups" token_policies="dev-rw"
vault login -method=oidc role=dev       # opens a browser for SSO
```

### 6.6 AppRole (the standard for applications)

AppRole is the most common method for apps and pipelines that don't run on a platform with its own identity.

Two values are needed to log in:

| Value | Like a | Properties |
|---|---|---|
| **Role ID** | username | Identifies the role. Not very secret. Can be baked into config |
| **Secret ID** | password | Secret, short-lived, ideally single-use. Delivered at runtime |

An attacker must steal both, and the two travel through **different channels** (for example Role ID in the deployment config, Secret ID injected by the pipeline).

**Pull mode** (the default): Vault generates the Secret ID and a trusted component (CI/CD, orchestrator) *pulls* it and passes it to the app.
**Push mode**: you supply your own Secret ID (`custom-secret-id`). Rarely needed.

```mermaid
sequenceDiagram
    participant Admin as Admin (once)
    participant CI as Trusted pipeline
    participant App as Application
    participant V as Vault

    Admin->>V: create role + policy
    CI->>V: read role_id
    CI->>V: generate secret_id (wrapped, single-use)
    CI->>App: deliver role_id and secret_id
    App->>V: login(role_id, secret_id)
    V-->>App: token (policy app-read, TTL 20m)
    App->>V: read secrets
```

Hands-on:

```bash
vault auth enable approle

vault write auth/approle/role/myapp-role \
    token_policies=app-read \
    token_ttl=20m \
    token_max_ttl=1h \
    secret_id_ttl=10m \
    secret_id_num_uses=1

ROLE_ID=$(vault read -field=role_id auth/approle/role/myapp-role/role-id)
SECRET_ID=$(vault write -f -field=secret_id auth/approle/role/myapp-role/secret-id)

# Act as the app
APP_TOKEN=$(vault write -field=token auth/approle/login role_id="$ROLE_ID" secret_id="$SECRET_ID")

VAULT_TOKEN=$APP_TOKEN vault kv get secret/myapp/config           # works
VAULT_TOKEN=$APP_TOKEN vault kv put secret/myapp/config a=b       # denied (read-only policy)

# Prove the Secret ID was single-use
vault write auth/approle/login role_id="$ROLE_ID" secret_id="$SECRET_ID"   # fails: invalid secret id
```

Useful role settings:

| Setting | Purpose |
|---|---|
| `secret_id_ttl` | How long a Secret ID stays valid |
| `secret_id_num_uses` | How many logins it allows (0 means unlimited) |
| `token_ttl`, `token_max_ttl` | Life of the resulting token |
| `secret_id_bound_cidrs`, `token_bound_cidrs` | Restrict by source IP |
| `bind_secret_id` | Whether a Secret ID is required (keep true) |

Other operations:

```bash
vault list auth/approle/role
vault read auth/approle/role/myapp-role
vault list auth/approle/role/myapp-role/secret-id                # list Secret ID accessors
vault write auth/approle/role/myapp-role/secret-id-accessor/destroy secret_id_accessor=<accessor>

# Push mode: you choose the Secret ID
vault write auth/approle/role/myapp-role/custom-secret-id secret_id="my-chosen-id"
```

In real pipelines, hand over the Secret ID using **response wrapping** ([section 12](#12-response-wrapping)) so it never shows up in logs.

### 6.7 Kubernetes

Pods authenticate with their **service account token**. Vault verifies it with the Kubernetes API. No secret is stored in the pod.

```bash
vault auth enable kubernetes

# Run from inside the cluster, or provide host and CA explicitly
vault write auth/kubernetes/config kubernetes_host="https://kubernetes.default.svc:443"

vault write auth/kubernetes/role/myapp \
    bound_service_account_names=myapp \
    bound_service_account_namespaces=prod \
    token_policies=app-read \
    token_ttl=1h
```

Any pod running as service account `myapp` in namespace `prod` gets the `app-read` policy. This is the standard pattern in Kubernetes ([section 16](#16-real-world-devops-patterns)).

### 6.8 AWS

For EC2, Lambda and ECS workloads. The machine proves its identity with its **IAM role**, and Vault verifies that with AWS. There is no secret to leak.

```bash
vault auth enable aws

vault write auth/aws/role/web-role \
    auth_type=iam \
    bound_iam_principal_arn="arn:aws:iam::123456789012:role/web-role" \
    token_policies=app-read \
    token_ttl=30m

# On the EC2 instance:
vault login -method=aws role=web-role
```

Azure and GCP auth work on the same principle (managed identity or service account identity).

### 6.9 JWT/OIDC for CI/CD (for example GitHub Actions)

CI systems issue each job a short-lived signed JWT. Vault trusts the issuer and maps claims such as repository or branch to policies. No stored secret.

```bash
vault auth enable jwt

vault write auth/jwt/config \
    oidc_discovery_url="https://token.actions.githubusercontent.com" \
    bound_issuer="https://token.actions.githubusercontent.com"

vault write auth/jwt/role/ci-role \
    role_type=jwt \
    user_claim=repository \
    bound_audiences="https://github.com/my-org" \
    bound_claims_type=glob \
    bound_claims='{"repository":"my-org/my-repo","ref":"refs/heads/main"}' \
    token_policies=app-read \
    token_ttl=15m
```

`bound_audiences` must match the audience your workflow requests. Vault must be reachable from the CI runners. Bind to repository and branch so a fork or feature branch can't read production secrets.

### 6.10 Choosing a method

```mermaid
flowchart TD
    Q{"Who is logging in?"} -->|Person| H{"Do you have SSO or an IdP?"}
    Q -->|Machine| M{"Where does it run?"}
    H -->|Yes| OIDC["OIDC or LDAP"]
    H -->|No| UP["userpass or GitHub"]
    M -->|Kubernetes| K8S["Kubernetes auth"]
    M -->|AWS, Azure or GCP| CLOUD["Cloud IAM auth"]
    M -->|CI/CD runner| JWT["JWT or OIDC"]
    M -->|VM or on-prem| AR["AppRole"]
```

| Situation | Use |
|---|---|
| Developers using the CLI or UI | OIDC (SSO), LDAP, or GitHub |
| Lab, small team, break-glass account | userpass |
| App on Kubernetes | Kubernetes auth |
| App on AWS/Azure/GCP | Cloud auth (IAM / managed identity) |
| App on plain VMs or on-prem | AppRole |
| CI/CD pipeline | JWT/OIDC (preferred) or AppRole |

> [!TIP]
> **Remember**
> - Humans use SSO. Machines use their platform identity (Kubernetes, cloud IAM, JWT) or AppRole.
> - AppRole needs two values (Role ID and Secret ID) delivered through different channels.
> - Prefer methods where **no long-lived secret exists** to steal.

---

## 7. Policies (authorization)

Policies are **deny by default**. A token can do only what its policies explicitly allow.

### 7.1 Structure

```hcl
path "secret/data/myapp/*" {
  capabilities = ["read", "list"]
}
```

A policy is a list of `path` blocks, each with a list of `capabilities`.

### 7.2 Capabilities

| Capability | HTTP | Meaning |
|---|---|---|
| `create` | POST/PUT | Create new data |
| `read` | GET | Read data |
| `update` | POST/PUT | Modify existing data |
| `delete` | DELETE | Delete data |
| `list` | LIST | List keys under a path |
| `sudo` | | Access root-protected paths |
| `deny` | | Explicitly forbid. **Overrides everything else** |

### 7.3 Path patterns

| Pattern | Matches |
|---|---|
| `secret/data/app` | Exactly that path |
| `secret/data/app/*` | Anything starting with `secret/data/app/` (`*` only works at the end) |
| `secret/data/+/config` | Exactly one segment in the `+` position, e.g. `secret/data/app1/config` |

When several paths match, the **most specific** wins.

### 7.4 The KV v2 path gotcha

KV v2 inserts `data/` and `metadata/` into API paths. The CLI hides this:

```
CLI:     vault kv get secret/myapp/config
Real:    secret/data/myapp/config          ← policies must use this
List:    secret/metadata/myapp/            ← and this
```

Writing `secret/myapp/*` in a policy is the most common beginner mistake, and it produces a permission-denied error that looks inexplicable.

### 7.5 Fine-grained control

```hcl
# Only allow writes that include these keys
path "secret/data/app/*" {
  capabilities       = ["create", "update"]
  required_parameters = ["owner"]
}

# Restrict which values are allowed
path "auth/userpass/users/*" {
  capabilities       = ["create", "update"]
  allowed_parameters = { "policies" = ["dev-rw"] }
}

# Never allow a specific parameter
path "secret/data/app/*" {
  capabilities      = ["update"]
  denied_parameters = { "password" = [] }
}

# Force response wrapping on a sensitive path
path "auth/approle/role/myapp-role/secret-id" {
  capabilities     = ["update"]
  min_wrapping_ttl = "60s"
  max_wrapping_ttl = "300s"
}
```

### 7.5.1 Templated policies

Policies can include the caller's identity, so one policy serves many users:

```hcl
path "secret/data/users/{{identity.entity.name}}/*" {
  capabilities = ["create", "read", "update", "delete"]
}
```

Each person automatically gets a private space at `secret/data/users/<their-name>/`. Entities are created automatically when someone logs in through an auth method.

### 7.6 Managing policies

```bash
vault policy list
vault policy read app-read
vault policy write app-read ./app-read.hcl        # from a file (keep these in Git!)
vault policy fmt ./app-read.hcl
vault policy delete app-read

# Attach to users and roles
vault write auth/userpass/users/alice token_policies="dev-rw,other"
vault token create -policy=app-read

# Test what a token can do
vault token capabilities <token> secret/data/myapp/config
```

Facts worth remembering:

- `root` policy: everything. Cannot be edited.
- `default` policy: attached to every token (lets it look up and renew itself). It is editable.
- Policy changes apply **immediately** to existing tokens, because policies are evaluated at request time.
- Store policy files in Git and apply them through CI or Terraform, so access control is reviewed like code.

### 7.7 Practical policy set for a team

```hcl
# platform-admin.hcl : manage Vault itself, but not read application secrets
path "sys/policies/acl/*"  { capabilities = ["create", "read", "update", "delete", "list"] }
path "sys/auth/*"          { capabilities = ["create", "read", "update", "delete", "sudo"] }
path "sys/mounts/*"        { capabilities = ["create", "read", "update", "delete", "sudo"] }
path "auth/*"              { capabilities = ["create", "read", "update", "delete", "list", "sudo"] }

# app-payments-prod.hcl : one app, one environment, read only
path "secret/data/payments/prod/*"     { capabilities = ["read"] }
path "secret/metadata/payments/prod/*" { capabilities = ["list", "read"] }
path "database/creds/payments-ro"      { capabilities = ["read"] }

# ci-deploy.hcl : pipeline may fetch a wrapped Secret ID for deployments, nothing else
path "auth/approle/role/payments/secret-id" {
  capabilities     = ["update"]
  min_wrapping_ttl = "30s"
  max_wrapping_ttl = "300s"
}
path "auth/approle/role/payments/role-id" { capabilities = ["read"] }
```

Pattern: **one policy per application per environment**, with the least privilege that works.

> [!TIP]
> **Remember**
> - Deny by default. `deny` beats everything.
> - KV v2 policies need `secret/data/...` and `secret/metadata/...`.
> - One policy per app per environment, kept in Git.

---

## 8. Secrets engines

A secrets engine is a plugin **mounted at a path**. Vault routes requests by path prefix.

### 8.1 Types

| Engine | Kind | Typical use |
|---|---|---|
| **KV** | Static | Store API keys, config values, passwords you must keep |
| **Database** | Dynamic | Per-app, short-lived DB users |
| **AWS / Azure / GCP** | Dynamic | Temporary cloud credentials |
| **Transit** | Service | Encrypt and decrypt data without holding keys |
| **PKI** | Dynamic | Issue TLS certificates automatically |
| **SSH** | Dynamic | Signed SSH certificates or one-time passwords |

Choosing an engine:

```mermaid
flowchart TD
    S{"What do you need?"} -->|"Store a value I provide"| KV["KV v2"]
    S -->|"Short-lived database user"| DB["Database engine"]
    S -->|"Temporary cloud credentials"| CL["AWS, Azure or GCP engine"]
    S -->|"Encrypt application data"| TR["Transit"]
    S -->|"TLS certificates"| PKI["PKI"]
```

### 8.2 Lifecycle and commands

```bash
vault secrets list                                   # what is mounted
vault secrets enable -path=secret kv-v2              # enable
vault secrets enable database                        # mounts at database/
vault secrets tune -default-lease-ttl=1h database/   # adjust settings
vault secrets move secret/ kv/                       # rename mount (rare)
vault secrets disable temp/                          # remove. DELETES all data at that path
```

Lifecycle: **enable → configure → use (read/write/generate) → leases expire or are revoked → disable when retired.**

Try it safely:

```bash
vault secrets enable -path=temp kv-v2
vault kv put temp/test a=1
vault secrets disable temp           # everything under temp/ is gone
```

> [!TIP]
> **Remember**
> - An engine is a plugin mounted at a path. Disabling it deletes its data.
> - Static secrets go in KV. Short-lived credentials come from dynamic engines.

---

## 9. KV secrets engine and versioning

KV stores arbitrary key/value pairs. Use **version 2**, which keeps history.

### 9.1 KV v1 vs v2

| | KV v1 | KV v2 |
|---|---|---|
| Versions | No, overwrites | Yes, keeps history |
| Recover from mistakes | No | Yes (undelete, rollback) |
| Policy paths | `secret/app` | `secret/data/app`, `secret/metadata/app` |
| Check-and-set | No | Yes |

### 9.2 Everyday commands

```bash
vault secrets enable -path=secret kv-v2

vault kv put secret/myapp/config username=admin password=pass1     # creates version 1
vault kv get secret/myapp/config
vault kv get -field=password secret/myapp/config
vault kv get -format=json secret/myapp/config | jq .data.data
vault kv list secret/myapp
vault kv put secret/myapp/config @data.json                        # from a JSON file
```

Newer CLI also accepts `-mount`:

```bash
vault kv put -mount=secret myapp/config username=admin password=pass1
vault kv get -mount=secret myapp/config
```

### 9.3 Versioning

```bash
vault kv put secret/myapp/config username=admin password=pass2    # version 2
vault kv get -version=1 secret/myapp/config                       # old value
vault kv metadata get secret/myapp/config                         # full history
```

### 9.4 `put` replaces, `patch` merges

This catches many people out:

```bash
vault kv patch secret/myapp/config api_key=abc123     # adds a field, keeps the rest
vault kv put   secret/myapp/config password=only      # WIPES username and api_key
```

Use `patch` to change one field.

### 9.5 Delete, undelete, destroy

| Command | Effect | Reversible |
|---|---|---|
| `vault kv delete` | Soft delete (marks version deleted) | Yes, `undelete` |
| `vault kv undelete` | Restores a soft-deleted version | n/a |
| `vault kv destroy` | Permanently removes version data | **No** |
| `vault kv metadata delete` | Removes the secret and **all** versions | **No** |

```bash
vault kv delete   -versions=2 secret/myapp/config
vault kv undelete -versions=2 secret/myapp/config
vault kv destroy  -versions=1 secret/myapp/config
vault kv metadata delete secret/myapp/config
```

### 9.6 Rollback and limits

```bash
vault kv rollback -version=2 secret/myapp/config        # writes v2's data as a new version

# Keep at most 5 versions, auto-delete after 30 days
vault kv metadata put -max-versions=5 -delete-version-after=720h secret/myapp/config

# Require callers to state the version they are updating (prevents overwrite races)
vault kv metadata put -cas-required=true secret/myapp/config
vault kv put -cas=3 secret/myapp/config password=new     # only succeeds if current version is 3
```

### 9.7 Recommended layout

```
secret/<team>/<app>/<environment>/<name>

secret/payments/api/prod/database
secret/payments/api/dev/database
secret/platform/shared/slack-webhook
```

A consistent layout makes policies simple: `secret/data/payments/api/prod/*`.

> [!TIP]
> **Remember**
> - `put` replaces the whole secret. `patch` merges.
> - `delete` is reversible. `destroy` and `metadata delete` are not.

---

## 10. Dynamic secrets and leases

### 10.1 Why dynamic secrets matter

Static secrets are shared, long-lived and rarely rotated. With **dynamic secrets**, Vault creates a unique credential for each requester on demand, with a short lease. When the lease ends, Vault deletes the credential.

```
Static:    one shared DB password for 3 years, in 6 config files
Dynamic:   each app instance gets its own DB user, valid 1 hour, auto-deleted
```

Benefits: a leak expires quickly, every credential is traceable to a requester, and revocation is one command.

### 10.2 Leases

Every dynamic secret comes with a **lease**:

| Term | Meaning |
|---|---|
| **Lease ID** | Identifier like `database/creds/readonly/abc123`. Used to renew or revoke |
| **Lease duration** | How long the secret is valid |
| **Renewable** | Whether the duration can be extended (up to max TTL) |
| **Revoke** | End it now. Vault deletes the underlying credential |
| **Prefix revoke** | Revoke every lease under a path at once |

Lease lifecycle:

```mermaid
flowchart LR
    R["App requests credentials"] --> G["Vault creates the credential and a lease"]
    G --> U["App uses the credential"]
    U --> N{"Lease ending?"}
    N -->|"Renew, up to max TTL"| U
    N -->|"Expire or revoke"| D["Vault deletes the credential"]
```

### 10.3 Hands-on: dynamic PostgreSQL credentials

Start a throwaway database (needs Docker, and `psql` for the check):

```bash
sudo apt install -y postgresql-client
docker run -d --name pg -e POSTGRES_PASSWORD=rootpass -p 5432:5432 postgres:16
```

Configure Vault. Vault runs on the host, so it reaches the container on `127.0.0.1`:

```bash
vault secrets enable database

vault write database/config/mypg \
    plugin_name=postgresql-database-plugin \
    allowed_roles="readonly" \
    connection_url="postgresql://{{username}}:{{password}}@127.0.0.1:5432/postgres?sslmode=disable" \
    username="postgres" \
    password="rootpass"

vault write database/roles/readonly \
    db_name=mypg \
    creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
    default_ttl=1h \
    max_ttl=24h
```

Generate credentials:

```bash
vault read database/creds/readonly
```

Output:

```
lease_id            database/creds/readonly/xxxxxxxx
lease_duration      1h
lease_renewable     true
username            v-token-readonly-abc123
password            A1b2-...
```

Verify the user exists, then revoke and verify it is gone:

```bash
PGPASSWORD='<password>' psql -h 127.0.0.1 -U '<username>' -d postgres -c '\du'

vault lease revoke database/creds/readonly/<id>
PGPASSWORD='<password>' psql -h 127.0.0.1 -U '<username>' -d postgres -c 'select 1'   # fails
```

In production, Vault's `rotate-root` can change the root DB password so that even you no longer know it (`vault write -f database/rotate-root/mypg`). Skip it in the lab unless you want to rebuild the container.

### 10.4 Managing leases

```bash
vault lease lookup <lease_id>
vault lease renew <lease_id>
vault lease renew -increment=2h <lease_id>
vault lease revoke <lease_id>
vault lease revoke -prefix database/creds/readonly      # kill every credential for that role
vault list sys/leases/lookup/database/creds/readonly    # see active leases
```

Revoking by prefix is the **incident-response button**. A leaked database role can be neutralised in one command.

### 10.5 Other dynamic engines (concept)

```bash
# AWS: temporary IAM credentials or STS tokens
vault secrets enable aws
vault write aws/roles/s3-reader credential_type=iam_user policy_document=@s3-read.json
vault read aws/creds/s3-reader

# PKI: automatic TLS certificates
vault secrets enable pki
vault secrets tune -max-lease-ttl=8760h pki
```

> [!TIP]
> **Remember**
> - Each requester gets a unique, expiring credential.
> - `vault lease revoke -prefix <path>` is the incident-response button.

---

## 11. Transit: encryption as a service

Apps that need to encrypt data (card numbers, personal data) often handle keys badly. With Transit, **keys never leave Vault**. The app sends plaintext, gets ciphertext, and stores that in its own database.

```bash
vault secrets enable transit
vault write -f transit/keys/orders          # create an encryption key

# Encrypt (input must be base64)
PLAINTEXT=$(echo -n "card-4111-1111" | base64)
vault write transit/encrypt/orders plaintext="$PLAINTEXT"
# ciphertext = vault:v1:AbCd...

# Decrypt
vault write -field=plaintext transit/decrypt/orders ciphertext="vault:v1:AbCd..." | base64 -d
```

Key rotation without breaking old data:

```bash
vault write -f transit/keys/orders/rotate                         # new key version
vault write transit/rewrap/orders ciphertext="vault:v1:AbCd..."   # re-encrypt to v2 without exposing plaintext
vault write transit/keys/orders/config min_decryption_version=2   # retire old versions
```

Policy for an app that may encrypt and decrypt but never manage keys:

```hcl
path "transit/encrypt/orders" { capabilities = ["update"] }
path "transit/decrypt/orders" { capabilities = ["update"] }
```

---

## 12. Response wrapping

**Problem:** a Secret ID (or any sensitive value) must travel from Vault to an app through an intermediary such as a pipeline. How do you stop the intermediary or its logs from seeing it?

**Solution:** Vault puts the response inside a **single-use wrapping token**'s cubbyhole. The intermediary only handles the wrapping token. The recipient unwraps it once. If anyone unwraps it first, the recipient's unwrap fails, which reveals the interception.

```bash
# Ask Vault to wrap the response for 2 minutes
vault write -wrap-ttl=120s -f auth/approle/role/myapp-role/secret-id
# Returns wrapping_token: hvs.CAES...   (NOT the Secret ID)

# The app unwraps it once
vault unwrap <wrapping_token>
# Shows the real secret_id

# Unwrapping again fails (single use)
vault unwrap <wrapping_token>
```

Typical flow:

```
 Pipeline (has limited token)  ──wrapped Secret ID──►  App  ──unwrap──►  real Secret ID  ──login──►  token
```

You can wrap any response: `vault read -wrap-ttl=60s secret/data/myapp/config`. Enforce it through policy with `min_wrapping_ttl` (section 7.5).

---

## 13. Audit devices

An audit device records **every request and response**. It answers "who read this secret, and when?" and is essential for compliance and incident investigation.

### 13.1 Enable

```bash
sudo mkdir -p /var/log/vault
sudo chown vault:vault /var/log/vault

vault audit enable file file_path=/var/log/vault/audit.log
vault audit list
```

Types: `file` (most common), `syslog`, `socket` (send to a log collector).

### 13.2 What it looks like

Each line is a JSON entry:

```bash
sudo tail -n 2 /var/log/vault/audit.log | jq .
```

```json
{
  "type": "request",
  "time": "2026-12-10T14:30:00Z",
  "auth":    { "display_name": "userpass-alice", "policies": ["dev-rw"] },
  "request": { "operation": "read", "path": "secret/data/myapp/config", "remote_address": "127.0.0.1" }
}
```

A `response` entry follows each `request` entry. Sensitive values are **HMAC-SHA256 hashed**, so logs show that a secret was accessed without exposing it. To check a value against the log:

```bash
vault write sys/audit-hash/file input="password1"
```

### 13.3 Critical behaviour

> If audit devices are enabled and **all of them fail** (disk full, socket down), **Vault stops serving requests**. Vault will not operate unaudited.

So in production: enable **at least two** devices, monitor disk space, and rotate logs. Tell Vault to reopen the file after rotation with `sudo systemctl kill -s HUP vault`, and configure `logrotate` for `/var/log/vault/audit.log`.

```bash
vault audit disable file/
```

> [!IMPORTANT]
> If every audit device fails, Vault stops serving requests. Run at least two in production.

---

## 14. The Vault HTTP API

Everything the CLI does is an API call. Apps, Terraform and CI tools use the API directly.

- Base URL: `$VAULT_ADDR/v1/<path>`
- Authentication: header `X-Vault-Token: <token>`
- Bodies: JSON

### 14.1 Examples

```bash
# Health (no token needed)
curl -s $VAULT_ADDR/v1/sys/health | jq

# Read a KV v2 secret
curl -s -H "X-Vault-Token: $VAULT_TOKEN" \
    $VAULT_ADDR/v1/secret/data/myapp/config | jq .data.data

# Write a KV v2 secret (note the "data" wrapper)
curl -s -H "X-Vault-Token: $VAULT_TOKEN" -X POST \
    -d '{"data": {"username": "admin", "password": "s3cret"}}' \
    $VAULT_ADDR/v1/secret/data/myapp/config

# List
curl -s -H "X-Vault-Token: $VAULT_TOKEN" -X LIST \
    $VAULT_ADDR/v1/secret/metadata/myapp | jq

# AppRole login, extracting just the token
curl -s -X POST \
    -d "{\"role_id\":\"$ROLE_ID\",\"secret_id\":\"$SECRET_ID\"}" \
    $VAULT_ADDR/v1/auth/approle/login | jq -r .auth.client_token
```

### 14.2 Let the CLI write the curl for you

```bash
vault kv get -output-curl-string secret/myapp/config
vault write -output-curl-string auth/userpass/users/bob password=x
```

### 14.3 Response codes

| Code | Meaning |
|---|---|
| 200 | Success with body |
| 204 | Success, no body |
| 400 | Bad request (missing or invalid parameters) |
| 403 | Permission denied (bad token or policy) |
| 404 | Path not found, or no data |
| 429 | Standby node (when checking health) |
| 500 | Internal error |
| 503 | Vault is sealed or unavailable |

`/v1/sys/health` uses status codes for state: `200` active, `429` standby, `501` not initialized, `503` sealed. Load balancers use this endpoint.

Error bodies look like `{"errors": ["permission denied"]}`.

### 14.4 Client libraries

| Language | Library |
|---|---|
| Python | `hvac` |
| Go | `github.com/hashicorp/vault/api` |
| Java | Spring Vault |
| Node.js | `node-vault` |

```python
import hvac

client = hvac.Client(url="http://127.0.0.1:8200", token="<token>")
secret = client.secrets.kv.v2.read_secret_version(path="myapp/config", mount_point="secret")
print(secret["data"]["data"]["password"])      # KV v2 nests values under data.data
```

Prefer Vault Agent (next section) so your app doesn't need Vault code at all.

---

## 15. Vault Agent

Vault Agent is a sidecar-style process that **logs in for your app, keeps the token renewed, and writes secrets to files**. Your application just reads a file or an environment file and needs no Vault knowledge.

```
 Vault Agent:  auto-auth (AppRole/K8s) → renews token → renders template → file the app reads
```

`agent.hcl`:

```hcl
pid_file = "/tmp/vault-agent.pid"

vault {
  address = "http://127.0.0.1:8200"
}

auto_auth {
  method "approle" {
    config = {
      role_id_file_path                   = "/etc/vault-agent/role_id"
      secret_id_file_path                 = "/etc/vault-agent/secret_id"
      remove_secret_id_file_after_reading = false
    }
  }
  sink "file" {
    config = { path = "/tmp/vault-token" }
  }
}

template {
  source      = "/etc/vault-agent/app.env.ctmpl"
  destination = "/etc/myapp/app.env"
  perms       = "0600"
}
```

Template `/etc/vault-agent/app.env.ctmpl`:

```
{{ with secret "secret/data/myapp/config" }}
DB_USER={{ .Data.data.username }}
DB_PASS={{ .Data.data.password }}
{{ end }}
```

Run it:

```bash
vault agent -config=agent.hcl
```

When the secret changes in Vault, Agent re-renders the file. Agent re-authenticates when its token expires, so its AppRole needs a Secret ID that survives that (for example `secret_id_num_uses=0`, or let your orchestrator write a fresh one).

---

## 16. Real-world DevOps patterns

### 16.1 Application reads static secrets (VM or container)

```
 Deploy pipeline ──wrapped Secret ID──► App host ──► Vault Agent (AppRole) ──► rendered config file ──► App
```

1. Admin creates policy `app-payments-prod` and AppRole `payments-prod`.
2. Pipeline fetches a wrapped Secret ID at deploy time.
3. Vault Agent logs in, renders `/etc/payments/app.env`.
4. The app reads the file. Secret rotation needs no redeploy: Agent re-renders.

### 16.2 Dynamic database credentials

```
 App ──► Vault (database/creds/payments-ro) ──► new DB user, 1h lease ──► App connects
                                              └─ lease ends → Vault drops the DB user
```

No shared database password exists anywhere. Each pod instance gets its own user, so the DB audit log shows who did what.

### 16.3 CI/CD pipeline secrets

```
 GitHub Actions job ─JWT─► Vault (jwt auth, bound to repo+branch) ─► 15 min token ─► read deploy secrets
```

Example workflow step using HashiCorp's action:

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: hashicorp/vault-action@v3
    with:
      url: https://vault.example.com:8200
      method: jwt
      role: ci-role
      secrets: |
        secret/data/payments/prod/deploy token | DEPLOY_TOKEN
```

No long-lived Vault credential is stored in GitHub. Jenkins and GitLab follow the same idea using AppRole or JWT.

### 16.4 Kubernetes

Three common ways to get secrets into pods:

| Approach | How it works | Good for |
|---|---|---|
| **Vault Agent Injector** | A sidecar is added through annotations, renders secrets to files in the pod | Teams who want Vault-native behaviour |
| **Vault Secrets Operator (VSO)** | A controller syncs Vault secrets into Kubernetes Secrets | GitOps and Helm-based setups |
| **External Secrets Operator** | Generic operator that syncs from Vault and other stores | Multi-store environments |

Injector annotation example:

```yaml
metadata:
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/role: "myapp"
    vault.hashicorp.com/agent-inject-secret-config: "secret/data/myapp/config"
```

Auth is Kubernetes auth ([section 6.7](#67-kubernetes)): the pod's service account is its identity.

### 16.5 Humans

- Developers sign in through OIDC (SSO) with MFA. Tokens last a few hours.
- Admins have a separate admin policy. No shared accounts.
- One **break-glass** path exists (sealed instructions, root token generated by a quorum of unseal key holders), and its use is audited.

### 16.6 Encryption without key handling

Services call Transit to encrypt sensitive columns before writing to the database ([section 11](#11-transit-encryption-as-a-service)). A database leak alone exposes only ciphertext.

### 16.7 Rotation and incident response

| Event | Action |
|---|---|
| Developer leaves | Remove from SSO group. Tokens expire within hours |
| App credential leaked (dynamic) | `vault lease revoke -prefix database/creds/<role>` |
| Token leaked | `vault token revoke -accessor <accessor>` |
| Secret leaked (static) | `vault kv put` the new value, rotate it at the source, check the audit log for access |
| Unseal key holder leaves | `vault operator rekey` |

### 16.8 Vault and Terraform

Terraform can configure Vault (policies, auth methods, mounts) using the `hashicorp/vault` provider, and that is the recommended way to keep Vault configuration in Git. Caution: reading secrets through Terraform data sources stores them in plain text in the **state file**, so protect or avoid that. Prefer passing apps a Vault role and letting them fetch secrets at runtime.

### 16.9 Capstone lab: end to end

Do this once and the whole model should make sense.

```bash
# 1. Secret
vault kv put secret/shop/prod/db host=db.internal user=shop password=S3cret!

# 2. Policy: read only that path
vault policy write shop-prod - <<'EOF'
path "secret/data/shop/prod/*"     { capabilities = ["read"] }
path "secret/metadata/shop/prod/*" { capabilities = ["list", "read"] }
EOF

# 3. AppRole bound to the policy
vault auth enable approle      # skip if already enabled
vault write auth/approle/role/shop-prod \
    token_policies=shop-prod token_ttl=20m token_max_ttl=1h \
    secret_id_ttl=10m secret_id_num_uses=1

# 4. Pipeline step: fetch Role ID and a WRAPPED Secret ID
ROLE_ID=$(vault read -field=role_id auth/approle/role/shop-prod/role-id)
WRAP=$(vault write -wrap-ttl=120s -f -field=wrapping_token auth/approle/role/shop-prod/secret-id)

# 5. App step: unwrap, log in, read
SECRET_ID=$(VAULT_TOKEN=$WRAP vault unwrap -field=secret_id)
APP_TOKEN=$(vault write -field=token auth/approle/login role_id="$ROLE_ID" secret_id="$SECRET_ID")
VAULT_TOKEN=$APP_TOKEN vault kv get secret/shop/prod/db          # works
VAULT_TOKEN=$APP_TOKEN vault kv get secret/shop/dev/db           # permission denied

# 6. Investigate and clean up
vault token lookup $APP_TOKEN
vault token revoke $APP_TOKEN
```

If `vault unwrap` complains about the token, run it as `VAULT_TOKEN=$WRAP vault unwrap` without arguments, or `vault unwrap $WRAP`. Either form uses the wrapping token.

---

## 17. Production checklist

| Area | Lab | Production |
|---|---|---|
| **TLS** | Disabled | **Mandatory.** `tls_cert_file`, `tls_key_file` on the listener |
| **Nodes** | 1 | 3 or 5 raft nodes across failure zones |
| **Unseal** | Manual, 1 key | Auto-unseal (cloud KMS), recovery keys held by several people |
| **Root token** | Used daily | Revoked after bootstrap. Regenerate only when needed |
| **mlock** | Disabled | Enabled, with swap disabled |
| **Audit** | Off | Two or more devices, shipped to central logging |
| **Auth** | userpass | SSO for humans, platform identity for systems |
| **TTLs** | Long | Short. Humans hours, apps minutes |
| **Config** | Typed by hand | Policies and auth config in Git, applied by Terraform/CI |
| **Backups** | None | Scheduled raft snapshots, tested restores |
| **Monitoring** | None | Health endpoint, metrics, audit alerts |

### TLS listener

```hcl
listener "tcp" {
  address       = "0.0.0.0:8200"
  tls_cert_file = "/etc/vault.d/tls/vault.crt"
  tls_key_file  = "/etc/vault.d/tls/vault.key"
}
api_addr = "https://vault1.example.com:8200"
```

### Three-node raft cluster sketch (node 2 shown)

```hcl
storage "raft" {
  path    = "/opt/vault/data"
  node_id = "vault2"

  retry_join { leader_api_addr = "https://vault1.example.com:8200" }
  retry_join { leader_api_addr = "https://vault3.example.com:8200" }
}
cluster_addr = "https://vault2.example.com:8201"
```

```bash
vault operator raft list-peers
```

### Backups

```bash
vault operator raft snapshot save /backup/vault-$(date +%F).snap
vault operator raft snapshot restore /backup/vault-2026-12-10.snap
```

Back up regularly, store off-box and encrypted, and **practise a restore**. An untested backup is a guess.

### Monitoring

- Alert on `/v1/sys/health` returning anything other than 200 or 429.
- Watch audit-log disk usage (see section 13.3).
- Enable telemetry and scrape metrics with Prometheus.
- Alert on unusual audit patterns: root token use, many `permission denied`, bulk reads.

### Upgrades

Upgrade standby nodes first, step down the active node (`vault operator step-down`), then upgrade it. Read the release notes before every upgrade, and snapshot before you start.

---

## 18. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `bind: address already in use` | Another process (often `vault server -dev`) holds port 8200 | `sudo ss -tlnp \| grep 8200`, then `sudo pkill vault`, then `sudo systemctl reset-failed vault && sudo systemctl start vault` |
| Service exits with status 1 and an mlock message | With raft storage, `disable_mlock` must be set explicitly | Add `disable_mlock = true` to `vault.hcl` (lab) |
| `Start request repeated too quickly` | systemd gave up after repeated failures | Fix the cause, then `sudo systemctl reset-failed vault` |
| Listener on `0.0.0.0:8200` unexpectedly | Config is still the package default | Replace `/etc/vault.d/vault.hcl` |
| `Vault is already initialized` | `init` runs only once | Lab: wipe `/opt/vault/data` (section 2.4). Otherwise use your saved keys |
| `Vault is sealed` | Restart or reboot | `vault operator unseal` with enough different keys |
| `connection refused` / HTTPS error | Wrong or missing address | `export VAULT_ADDR='http://127.0.0.1:8200'` |
| `permission denied` on a path that "should work" | Policy uses `secret/...` instead of `secret/data/...` (KV v2) | Fix the policy path (section 7.4) |
| `permission denied` right after login | You are using a token without the needed policy | `vault token lookup` and `vault token capabilities <token> <path>` |
| Still logged in as the wrong user | `vault login` saved a token to `~/.vault-token` | `vault login` again, or `rm ~/.vault-token`, or use `-no-store` |
| `no handler for route` | Secrets engine or auth method isn't enabled at that path | `vault secrets list` / `vault auth list` |
| `missing client token` | No token set | `vault login` or set `VAULT_TOKEN` |
| `invalid secret id` | Single-use or expired Secret ID | Generate a new one |
| Permission denied writing audit log | `vault` user can't write the directory | `sudo chown vault:vault /var/log/vault` |

Where to look:

```bash
sudo systemctl status vault --no-pager
sudo journalctl -u vault --no-pager -n 50
sudo journalctl -u vault --no-pager | grep -iE 'error|fail|permission'
vault status
```

Pasting `journalctl` without `--no-pager` opens `less`. Press `q` to quit.

---

## 19. Command cheat sheet

```bash
# ---------- Server / seal ----------
sudo systemctl status vault --no-pager
vault status
vault operator init -key-shares=5 -key-threshold=3
vault operator unseal
vault operator seal
vault operator rekey -init -key-shares=5 -key-threshold=3
vault operator raft snapshot save backup.snap

# ---------- Login / tokens ----------
vault login
vault login -no-store -method=userpass username=alice
vault token create -policy=<p> -ttl=1h
vault token lookup [token]
vault token renew
vault token revoke <token>
vault token revoke -accessor <accessor>
vault token capabilities <token> <path>

# ---------- Auth methods ----------
vault auth list
vault auth enable userpass
vault write auth/userpass/users/<u> password=<p> token_policies=<policy>
vault auth enable approle
vault write auth/approle/role/<r> token_policies=<p> token_ttl=20m secret_id_num_uses=1
vault read  auth/approle/role/<r>/role-id
vault write -f auth/approle/role/<r>/secret-id
vault write -wrap-ttl=120s -f auth/approle/role/<r>/secret-id
vault write auth/approle/login role_id=<id> secret_id=<id>
vault unwrap <wrapping_token>

# ---------- Policies ----------
vault policy list
vault policy read <name>
vault policy write <name> <file.hcl>
vault policy delete <name>

# ---------- Secrets engines ----------
vault secrets list
vault secrets enable -path=secret kv-v2
vault secrets disable <path>/
vault secrets tune -default-lease-ttl=1h <path>/

# ---------- KV v2 ----------
vault kv put   secret/<path> k=v
vault kv get   secret/<path>
vault kv get   -version=1 -field=<k> secret/<path>
vault kv patch secret/<path> k=v
vault kv list  secret/<path>
vault kv delete   -versions=2 secret/<path>
vault kv undelete -versions=2 secret/<path>
vault kv destroy  -versions=1 secret/<path>
vault kv rollback -version=2  secret/<path>
vault kv metadata get secret/<path>
vault kv metadata put -max-versions=5 secret/<path>
vault kv metadata delete secret/<path>

# ---------- Dynamic secrets / leases ----------
vault read database/creds/<role>
vault lease lookup <id>
vault lease renew <id>
vault lease revoke <id>
vault lease revoke -prefix database/creds/<role>

# ---------- Transit ----------
vault write -f transit/keys/<k>
vault write transit/encrypt/<k> plaintext=$(echo -n data | base64)
vault write transit/decrypt/<k> ciphertext=<vault:v1:...>
vault write -f transit/keys/<k>/rotate

# ---------- Audit ----------
vault audit enable file file_path=/var/log/vault/audit.log
vault audit list
vault audit disable file/

# ---------- Help / debug ----------
vault <command> -h
vault read -output-curl-string <path>
vault path-help <path>
```

---

## 20. Learning path and practice labs

| Step | Topic | Practice | Done |
|---|---|---|---|
| 1 | Install, init, unseal | Section 2. Seal, restart and unseal 3 times | [ ] |
| 2 | Shamir shares | Re-init with 5 shares, threshold 3. Unseal with different combinations | [ ] |
| 3 | Tokens | Create tokens with TTL, use-limit, orphan. Revoke a parent and watch children die | [ ] |
| 4 | KV v2 | Create 4 versions, rollback, delete, undelete, destroy | [ ] |
| 5 | Policies | Break a policy using the `secret/...` mistake, then fix it | [ ] |
| 6 | userpass | Log in as Alice and probe what is denied | [ ] |
| 7 | AppRole | Reproduce the single-use Secret ID failure | [ ] |
| 8 | Response wrapping | Wrap, unwrap, then try unwrapping again | [ ] |
| 9 | Audit | Enable the file device and trace your own requests | [ ] |
| 10 | Dynamic DB creds | Section 10.3: generate, use, revoke, confirm it is gone | [ ] |
| 11 | Transit | Encrypt, rotate the key, rewrap | [ ] |
| 12 | API | Repeat step 4 using only `curl` | [ ] |
| 13 | Vault Agent | Render a secret into an env file | [ ] |
| 14 | Capstone | Section 16.9 end to end | [ ] |
| 15 | Production | Add TLS, raft snapshot and restore | [ ] |

When you can explain these without notes, you understand the model:

1. Why a restarted Vault is sealed and what unsealing does.
2. The difference between an unseal key and a token.
3. Why every auth method ends with a token plus policies.
4. Why dynamic secrets are safer than shared static ones.
5. What happens to a token's children when the parent is revoked.

---

## 21. What this guide skips on purpose

These exist but are rarely needed in day-to-day DevOps work, or need a paid edition:

- **Sentinel policies, namespaces, performance and disaster-recovery replication, MFA enforcement through the Enterprise policy engine.** These are Vault Enterprise or HCP Vault features.
- **Cubbyhole details beyond response wrapping.** You rarely use it directly.
- **Legacy auth methods** such as TLS certificates, RADIUS, Okta-specific and Cloud Foundry methods. OIDC and platform auth cover most needs.
- **Seal wrap / HSM integration, FIPS builds.** Needed only in specific regulated environments.

Official documentation: https://developer.hashicorp.com/vault/docs

---

*Commands target the current Vault CLI. If a flag differs on your version, run `vault <command> -h` for the exact options.*
