# 💸 OfflineUPI

> A reference implementation and deep-dive study of a **decentralized offline payment system** built with Java Spring Boot — exploring how UPI-style transactions can be routed through a Bluetooth mesh network with zero internet connectivity at the point of payment.

<p align="left">
  <img src="https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=java" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3.3-brightgreen?style=flat-square&logo=springboot" />
  <img src="https://img.shields.io/badge/MySQL-8.0-blue?style=flat-square&logo=mysql" />
  <img src="https://img.shields.io/badge/Maven-Build-red?style=flat-square&logo=apachemaven" />
  <img src="https://img.shields.io/badge/Status-Study%20Project-yellow?style=flat-square" />
</p>

---

## 📌 About This Project

This repository is a **learning project** I studied and ran locally to understand the engineering behind offline-first payment systems. The codebase explores three genuinely hard distributed systems problems:

- How do you move a payment across untrusted intermediaries without any of them being able to read or tamper with it?
- How do you prevent the same payment from settling twice if it arrives via multiple paths?
- How do you design a backend that is correct under concurrent, duplicate delivery?

Working through this codebase gave me hands-on exposure to **hybrid cryptography, idempotency patterns, gossip protocols, transactional consistency, and REST API design** — concepts directly relevant to backend and distributed systems roles.

---

## 📋 Table of Contents

1. [How It Works](#-how-it-works)
2. [Key Concepts Explored](#-key-concepts-explored)
3. [Tech Stack](#-tech-stack)
4. [System Architecture](#-system-architecture)
5. [Project Structure](#-project-structure)
6. [Getting Started](#-getting-started)
7. [API Reference](#-api-reference)
8. [Security Design](#-security-design)
9. [Honest Limitations](#-honest-limitations)
10. [What I Learned](#-what-i-learned)
11. [Future Scope](#-future-scope)
12. [License](#-license)

---

## ⚙️ How It Works

Picture this: you're underground with no signal. You want to send ₹500 to a friend.

1. Your phone **encrypts the payment** using the server's RSA public key and wraps it in a `MeshPacket`
2. The packet **hops device-to-device** via Bluetooth gossip — strangers' phones carry it without being able to read it
3. The moment **any device** in the chain gets internet access, it POSTs the packet to the backend
4. The backend **decrypts, deduplicates, and settles** — even if five devices uploaded the same packet simultaneously, it settles exactly once

This repo is the **Spring Boot backend** for that system, plus a full software simulator of the mesh so the entire flow runs on a single laptop.

---

## 🧠 Key Concepts Explored

| Concept | Implementation |
|---|---|
| **Hybrid Encryption** | RSA-2048 (key wrap) + AES-256-GCM (payload) — intermediaries never see plaintext |
| **Idempotent Settlement** | SHA-256 hash of ciphertext claimed atomically before any DB write |
| **Gossip Protocol** | TTL-decremented packet flooding across simulated virtual devices |
| **Optimistic Locking** | `@Version` on `Account` entity prevents concurrent balance corruption |
| **Transactional Consistency** | `@Transactional` debit + credit + ledger insert in a single unit of work |
| **Replay Attack Prevention** | `signedAt` timestamp — packets older than 24h are rejected |
| **Concurrency Testing** | 3-thread simultaneous delivery test asserts exactly one `SETTLED` outcome |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.3 (Web, Data JPA, Validation) |
| Database | MySQL 8.0 |
| ORM | Hibernate / Spring Data JPA |
| Build Tool | Maven (wrapper bundled — no install needed) |
| Templating | Thymeleaf (interactive demo dashboard) |
| Testing | JUnit 5 + Spring Boot Test |
| Cryptography | Java JCE — RSA-OAEP, AES-GCM, SHA-256 |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  SENDER PHONE (offline)                 │
│                                                         │
│  PaymentInstruction {                                   │
│    sender, receiver, amount, pinHash, nonce, timestamp  │
│  }                                                      │
│         │                                               │
│         ▼  RSA-OAEP + AES-256-GCM encryption           │
│  MeshPacket { packetId, ttl, createdAt, ciphertext }   │
└─────────────────────────┬───────────────────────────────┘
                          │  Bluetooth Gossip (TTL-based)
                          ▼
       ┌──────────┐  hop  ┌──────────┐  hop  ┌──────────┐
       │ Stranger │──────▶│ Stranger │──────▶│  Bridge  │◀── walks outside
       │  Phone 1 │       │  Phone 2 │       │  (4G ✓)  │    gets internet
       └──────────┘       └──────────┘       └────┬─────┘
                                                  │ HTTPS POST
                                                  ▼
┌─────────────────────────────────────────────────────────┐
│              SPRING BOOT BACKEND  (this repo)           │
│                                                         │
│  POST /api/bridge/ingest                                │
│       │                                                 │
│       ├─ [1] SHA-256 hash of ciphertext                 │
│       ├─ [2] Atomic hash claim  →  idempotency gate     │
│       ├─ [3] RSA decrypt  →  PaymentInstruction         │
│       ├─ [4] Freshness check  (signedAt within 24h)     │
│       └─ [5] @Transactional: debit + credit + ledger    │
│                                                         │
│  Outcome: SETTLED / DUPLICATE_DROPPED / INVALID         │
└─────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
offlineupi/
├── pom.xml                          Maven build descriptor
├── mvnw  /  mvnw.cmd                Maven wrapper (no local install needed)
│
└── src/
    ├── main/
    │   ├── resources/
    │   │   ├── application.properties     DB config, port, TTLs
    │   │   └── templates/dashboard.html   Interactive demo UI
    │   │
    │   └── java/com/offlineupi/
    │       ├── OfflineUPIApplication.java
    │       │
    │       ├── model/
    │       │   ├── Account.java               JPA entity — @Version optimistic lock
    │       │   ├── AccountRepository.java
    │       │   ├── Transaction.java            Ledger — unique index on packetHash
    │       │   ├── TransactionRepository.java
    │       │   ├── MeshPacket.java             Wire format; ciphertext is opaque
    │       │   └── PaymentInstruction.java     Decrypted payment payload
    │       │
    │       ├── crypto/
    │       │   ├── ServerKeyHolder.java        RSA-2048 keypair lifecycle
    │       │   └── HybridCryptoService.java    Encrypt/decrypt + ciphertext hashing
    │       │
    │       ├── service/
    │       │   ├── MeshSimulatorService.java   Gossip protocol across virtual devices
    │       │   ├── VirtualDevice.java          One simulated phone node
    │       │   ├── IdempotencyService.java     ConcurrentHashMap atomic SETNX
    │       │   ├── SettlementService.java      Transactional debit + credit
    │       │   └── BridgeIngestionService.java Full ingestion pipeline
    │       │
    │       └── controller/
    │           ├── ApiController.java
    │           └── DashboardController.java
    │
    └── test/
        └── java/com/offlineupi/
            └── IdempotencyConcurrencyTest.java  3-thread idempotency test
```

---

## 🚀 Getting Started

### Prerequisites

- **JDK 17+** — verify with `java -version`
- **MySQL 8.0** running locally
- Nothing else — Maven wrapper is bundled

### 1. Database Setup

```sql
CREATE DATABASE offlineupi;
```

### 2. Configure `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/offlineupi
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
server.port=8080
```

### 3. Run

**Windows:**
```cmd
mvnw.cmd spring-boot:run
```

**Mac / Linux:**
```bash
./mvnw spring-boot:run
```

> First run downloads Maven + dependencies (~90 MB). Subsequent starts take ~5 seconds.

Once you see `Started OfflineUPIApplication in X.XXX seconds`, open **http://localhost:8080**

### 4. Run Tests

```cmd
mvnw.cmd test
```

The most interesting test is `IdempotencyConcurrencyTest` — it fires three threads delivering the same packet simultaneously and asserts exactly one settles.

---

## 📡 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Interactive demo dashboard |
| `GET` | `/api/server-key` | Server RSA public key (base64) |
| `GET` | `/api/accounts` | All accounts and current balances |
| `GET` | `/api/transactions` | Last 20 settled transactions |
| `GET` | `/api/mesh/state` | State of all virtual devices |
| `POST` | `/api/demo/send` | Simulate sender — encrypt and inject packet |
| `POST` | `/api/mesh/gossip` | Run one gossip round across the mesh |
| `POST` | `/api/mesh/flush` | Bridge nodes upload packets to backend |
| `POST` | `/api/mesh/reset` | Clear mesh + idempotency cache |
| `POST` | `/api/bridge/ingest` | **Core endpoint** — bridge node submits a packet |

### `POST /api/bridge/ingest`

**Request:**
```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: node-42
X-Hop-Count: 3

{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "<base64-encoded-blob>"
}
```

**Response:**
```json
{
  "outcome": "SETTLED",
  "packetHash": "a3f8c9...",
  "reason": null,
  "transactionId": 42
}
```

`outcome` values: `SETTLED` · `DUPLICATE_DROPPED` · `INVALID`

---

## 🔐 Security Design

| Threat | Mitigation |
|---|---|
| Eavesdropping by intermediaries | RSA-OAEP + AES-256-GCM — ciphertext is opaque to all relay nodes |
| Packet tampering in transit | SHA-256 integrity check; tampered packets return `INVALID` |
| Replay attacks | `signedAt` timestamp — packets older than 24 hours are rejected |
| Double settlement | Atomic hash claim (compare-and-set) before any DB write |
| Concurrent duplicate delivery | `ConcurrentHashMap` SETNX pattern — only one thread wins the claim |
| Balance corruption | `@Transactional` + `@Version` optimistic locking on account rows |

---

## ⚠️ Honest Limitations

These are architectural constraints inherent to offline-first payments, not implementation bugs:

1. **No offline balance proof** — The receiver cannot verify the sender has sufficient funds until settlement. Real offline UPI (UPI Lite) addresses this with a pre-funded, hardware-backed wallet.

2. **Double-spend window** — A sender could create two payment packets while offline in different locations. The first to reach the backend settles; the second is rejected. The receiver of the rejected packet has no recourse.

3. **Simulated mesh only** — Real BLE on Android has been heavily restricted since Android 8. iOS peripheral mode is not freely accessible. Actual device-to-device mesh networking remains a hard problem in mobile OSes.

4. **Metadata leakage** — Relay devices cannot read payment contents, but the existence of a packet on their device is observable metadata.

The accurate term for what this system does is **mesh-routed deferred settlement** — not real-time offline UPI.

---

## 📖 What I Learned

Studying this codebase gave me practical exposure to concepts I'd previously only encountered in theory:

- **Hybrid encryption in practice** — why you don't encrypt payloads directly with RSA, and how AES session keys are wrapped
- **The idempotency pattern** — why it matters in any distributed system where the same message can arrive more than once
- **Gossip protocols** — how data propagates across a network without a central coordinator
- **Optimistic locking** — why `@Version` is the right concurrency tool for account balance updates over pessimistic locking
- **Concurrency testing** — how to write tests that actually stress-test race conditions, not just happy paths
- **The production gap** — identifying the difference between a demo-shaped system and a production-shaped one, and articulating that clearly

---

## 🔭 Future Scope

If this system were taken toward production, the key engineering changes would be:

- **Distributed idempotency store** — replace `ConcurrentHashMap` with Redis `SET NX EX` for multi-instance deployments
- **HSM-backed private key** — move RSA private key management to AWS KMS or HashiCorp Vault
- **Pre-funded offline wallets** — similar to UPI Lite, provide cryptographic proof of available funds at transaction time to eliminate the double-spend window
- **Real BLE transport** — implement actual device-to-device mesh on Android using GATT server/client APIs
- **Bridge node authentication** — mutual TLS on `/api/bridge/ingest` so only verified nodes can submit packets
- **Fraud detection layer** — structured logging and alerting on `INVALID` outcome spikes
- **Rate limiting** — per-bridge-node and per-sender velocity checks to prevent abuse

---

## 📄 License

**MIT License** — free to use, modify, and distribute.

*This repository is a personal study project. The implementation is based on publicly available concepts in distributed systems and offline payment design, explored and documented by **Trishna Sharma** as part of self-directed learning in backend engineering and distributed computing.*
