# Gateway Module — ZeroClaw Technical Analysis

## What is the Gateway in ZeroClaw?

The **Gateway** is ZeroClaw's central HTTP/WebSocket server that serves as the primary interface between the AI agent runtime and external clients. It replaces an earlier raw TCP implementation with a modern Axum-based HTTP server.

### Core Responsibilities

| Function                | Description                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **REST API**            | Provides `/api/*` endpoints for dashboard interaction (status, config, tools, cron, memory, etc.) |
| **WebSocket Chat**      | Real-time bidirectional chat via `/ws/chat` with streaming agent responses                        |
| **Webhook Receiver**    | Handles incoming messages from WhatsApp, Linq, WATI, Nextcloud Talk, Gmail Push                   |
| **SSE Events**          | Server-Sent Events stream at `/api/events` for real-time observability                            |
| **Authentication**      | Pairing-based bearer token auth with rate limiting and brute-force protection                     |
| **Session Management**  | Persistent chat sessions with SQLite backend (optional)                                           |
| **Static File Serving** | Serves the web dashboard SPA (Single Page Application)                                            |

---

## Technical Architecture

### Technology Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    ZeroClaw Gateway                          │
├─────────────────────────────────────────────────────────────┤
│  Framework: Axum (Tokio ecosystem)                          │
│  HTTP/1.1: Hyper with proper Content-Length validation      │
│  TLS: Optional (rustls-based), supports mTLS                │
│  WebSocket: axum::extract::ws (tungstenite under hood)      │
│  Concurrency: Tokio async runtime                           │
│  Serialization: serde_json, toml                            │
│  Sync: parking_lot Mutex/Arc for shared state               │
└─────────────────────────────────────────────────────────────┘
```

### Request Flow Diagram

```
Client Request
     │
     ▼
┌──────────────────────────────────────────────────────────────┐
│  1. TCP Listener (tokio::net::TcpListener)                   │
│     └─ Optional TLS acceptor (if configured)                 │
└──────────────────────────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────────────────────────┐
│  2. Axum Router                                                │
│     ├─ Path prefix nesting (for reverse proxies)             │
│     ├─ Request body limit layer (64KB default)               │
│     └─ Timeout layer (30s default, configurable)             │
└──────────────────────────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────────────────────────┐
│  3. Authentication (PairingGuard)                            │
│     ├─ Bearer token validation                               │
│     ├─ Rate limiting (sliding window)                        │
│     └─ Brute-force protection (auth limiter)                 │
└──────────────────────────────────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────────────────────────┐
│  4. Route Handler (API/WebSocket/Webhook)                    │
│     ├─ Agent invocation (via crate::agent)                   │
│     ├─ Tool execution                                        │
│     ├─ Memory storage/recall                                 │
│     └─ Observability events                                  │
└──────────────────────────────────────────────────────────────┘
     │
     ▼
Response / Stream
```

---

## Source Code Structure

### Module Files (`src/gateway/`)

| File                 | Purpose                                    | Key Components                                                |
| -------------------- | ------------------------------------------ | ------------------------------------------------------------- |
| `mod.rs`             | Main entry point, router setup, AppState   | `run_gateway()`, `AppState`, rate limiters, idempotency store |
| `api.rs`             | REST API handlers                          | Status, config, tools, cron, memory, cost, health endpoints   |
| `api_pairing.rs`     | Device pairing & authentication            | Pairing codes, device registry, token rotation                |
| `api_plugins.rs`     | WASM plugin management (feature-gated)     | Plugin list, install, remove                                  |
| `api_webauthn.rs`    | WebAuthn hardware key auth (feature-gated) | Registration, authentication flows                            |
| `auth_rate_limit.rs` | Brute-force protection                     | Auth attempt tracking, lockout logic                          |
| `canvas.rs`          | Live Canvas (A2UI) system                  | Canvas store, WebSocket updates                               |
| `nodes.rs`           | Dynamic node discovery                     | Node registry, WebSocket node broadcast                       |
| `session_queue.rs`   | Per-session serialization                  | Session actor queue, concurrent turn prevention               |
| `sse.rs`             | Server-Sent Events                         | Event buffer, broadcast observer                              |
| `static_files.rs`    | Web dashboard serving                      | Static assets, SPA fallback                                   |
| `tls.rs`             | TLS/mTLS configuration                     | Certificate loading, TLS acceptor builder                     |
| `ws.rs`              | WebSocket chat handler                     | Session management, message streaming                         |

---

## Key Data Structures

### `AppState` — Shared Gateway State

```rust
pub struct AppState {
    pub config: Arc<Mutex<Config>>,           // Runtime configuration
    pub provider: Arc<dyn Provider>,          // LLM provider
    pub model: String,                        // Active model ID
    pub temperature: f64,                     // Sampling temperature
    pub mem: Arc<dyn Memory>,                 // Memory backend
    pub auto_save: bool,                      // Auto-save conversations
    pub webhook_secret_hash: Option<Arc<str>>,// Webhook auth hash
    pub pairing: Arc<PairingGuard>,           // Authentication guard
    pub trust_forwarded_headers: bool,        // Proxy header trust
    pub rate_limiter: Arc<GatewayRateLimiter>,// Sliding window rate limiter
    pub auth_limiter: Arc<AuthRateLimiter>,   // Brute-force protection
    pub idempotency_store: Arc<IdempotencyStore>, // Duplicate request dedup
    // ... channel-specific fields (whatsapp, linq, wati, etc.)
    pub observer: Arc<dyn Observer>,          // Observability backend
    pub tools_registry: Arc<Vec<ToolSpec>>,   // Registered tools
    pub cost_tracker: Option<Arc<CostTracker>>,// Cost tracking
    pub event_tx: broadcast::Sender<Value>,   // SSE event broadcaster
    pub event_buffer: Arc<EventBuffer>,       // Recent event history
    pub shutdown_tx: watch::Sender<bool>,     // Graceful shutdown signal
    pub session_backend: Option<Arc<dyn SessionBackend>>, // SQLite persistence
    pub session_queue: Arc<SessionActorQueue>,// Per-session serialization
    pub canvas_store: CanvasStore,            // Live Canvas state
    // ... optional features (webauthn, plugins)
}
```

### Rate Limiter — Sliding Window

```rust
struct SlidingWindowRateLimiter {
    limit_per_window: u32,      // Max requests allowed
    window: Duration,           // Time window (60s default)
    max_keys: usize,            // Max distinct clients tracked
    requests: Mutex<(HashMap<String, Vec<Instant>>, Instant)>,
}
```

Features:
- Automatic pruning of stale entries every 5 minutes
- LRU-style eviction when max_keys reached
- Separate limits for pairing vs webhook endpoints

### Idempotency Store

```rust
struct IdempotencyStore {
    ttl: Duration,              // Entry TTL
    max_keys: usize,            // Max keys retained
    keys: Mutex<HashMap<String, Instant>>,
}
```

Prevents duplicate webhook processing via `X-Idempotency-Key` header.

---

## Security Features

### 1. Pairing-Based Authentication

One-time pairing code exchange for bearer token issuance:

```
POST /pair
Header: X-Pairing-Code: <one-time-code>
Response: { "paired": true, "token": "zc_..." }
```

Subsequent requests use:
```
Authorization: Bearer <token>
```

### 2. Rate Limiting

| Endpoint   | Default Limit | Config Key                              |
| ---------- | ------------- | --------------------------------------- |
| `/pair`    | Configurable  | `gateway.pair_rate_limit_per_minute`    |
| `/webhook` | Configurable  | `gateway.webhook_rate_limit_per_minute` |

### 3. Brute-Force Protection

Separate auth rate limiter tracks failed attempts per client IP:
- Lockout after threshold exceeded
- Progressive backoff (configurable)

### 4. Webhook Signature Verification

Supported signatures:
- **WhatsApp**: `X-Hub-Signature-256` (HMAC-SHA256)
- **Linq**: `X-Webhook-Signature` + `X-Webhook-Timestamp`
- **Nextcloud Talk**: HMAC with random nonce

### 5. TLS/mTLS Support

Optional TLS with mutual authentication:
```toml
[gateway.tls]
enabled = true
cert_path = "/path/to/cert.pem"
key_path = "/path/to/key.pem"

[gateway.tls.client_auth]
enabled = true  # Require client certificates
```

---

## How to Read This Source Code

### Recommended Reading Order

1. **Start with `mod.rs`** (lines 1-400)
   - Understand `AppState` structure
   - See how `run_gateway()` initializes components
   - Review router setup and middleware stack

2. **Read `ws.rs`** for real-time chat
   - WebSocket upgrade flow
   - Session lifecycle (connect → message → done)
   - Streaming response handling

3. **Read `api.rs`** for REST endpoints
   - Common auth pattern (`require_auth()`)
   - Request/response shapes
   - Error handling conventions

4. **Explore specialized modules** as needed:
   - `api_pairing.rs` — authentication flow
   - `sse.rs` — event broadcasting
   - `canvas.rs` — A2UI live updates

### Key Patterns to Notice

| Pattern                 | Location                                     | Purpose                                        |
| ----------------------- | -------------------------------------------- | ---------------------------------------------- |
| **State passing**       | All handlers                                 | `State<AppState>` extractor for shared context |
| **Auth middleware**     | `api.rs:require_auth()`                      | Reusable bearer token validation               |
| **Error responses**     | Throughout                                   | Consistent JSON error format                   |
| **Observability hooks** | `handle_webhook()`, `process_chat_message()` | Event recording before/after operations        |
| **Graceful shutdown**   | `mod.rs:run_gateway()`                       | Watch channel for clean termination            |

### Entry Points

```rust
// Primary entry point — called from main.rs
pub async fn run_gateway(
    host: &str,
    port: u16,
    config: Config,
    external_event_tx: Option<broadcast::Sender<Value>>,
) -> Result<()>
```

### Testing Strategy

Unit tests exist in:
- `ws.rs` — token extraction precedence
- `api_pairing.rs` — pairing code generation/validation
- `auth_rate_limit.rs` — lockout behavior

Integration tests in:
- `tests/component/gateway.rs` — full request/response cycles

---

## API Endpoints Summary

### Public Endpoints (No Auth)

| Method   | Path              | Purpose                                |
| -------- | ----------------- | -------------------------------------- |
| GET      | `/health`         | Health check (includes pairing status) |
| GET      | `/metrics`        | Prometheus metrics                     |
| POST     | `/pair`           | Exchange pairing code for token        |
| GET      | `/pair/code`      | Get current pairing code               |
| POST     | `/webhook`        | Simple chat webhook                    |
| GET/POST | `/whatsapp`       | Meta webhook (verification + messages) |
| POST     | `/linq`           | iMessage/RCS/SMS webhook               |
| GET/POST | `/wati`           | WATI webhook                           |
| POST     | `/nextcloud-talk` | Nextcloud Talk bot webhook             |
| POST     | `/webhook/gmail`  | Gmail Pub/Sub push                     |

### Protected Endpoints (Bearer Token Required)

| Method                | Path                | Purpose                   |
| --------------------- | ------------------- | ------------------------- |
| GET                   | `/api/status`       | System status overview    |
| GET/PUT               | `/api/config`       | View/update configuration |
| GET                   | `/api/tools`        | List registered tools     |
| GET/POST/DELETE       | `/api/memory`       | Memory CRUD operations    |
| GET/POST/DELETE/PATCH | `/api/cron`         | Cron job management       |
| GET                   | `/api/integrations` | Integration status        |
| GET                   | `/api/cost`         | Cost tracking summary     |
| GET                   | `/api/sessions`     | Chat session listing      |
| GET                   | `/api/events`       | SSE event stream          |

### WebSocket Endpoints

| Path              | Purpose                     |
| ----------------- | --------------------------- |
| `/ws/chat`        | Real-time agent chat        |
| `/ws/canvas/{id}` | Live Canvas updates         |
| `/ws/nodes`       | Node discovery (if enabled) |

---

## Configuration Options

```toml
[gateway]
port = 9000
host = "127.0.0.1"
require_pairing = true
pair_rate_limit_per_minute = 5
webhook_rate_limit_per_minute = 60
idempotency_ttl_secs = 3600
idempotency_max_keys = 10000
rate_limit_max_keys = 10000
session_persistence = true
session_ttl_hours = 168
trust_forwarded_headers = false
allow_public_bind = false
path_prefix = ""  # For reverse proxy deployments

[gateway.tls]
enabled = false
cert_path = ""
key_path = ""

[gateway.tls.client_auth]
enabled = false
ca_cert_path = ""
```

---

## Observability Integration

The gateway integrates with ZeroClaw's observability subsystem:

1. **Event Broadcasting**: All agent events (start, chunk, tool_call, end) are published to a broadcast channel
2. **SSE History**: Last 500 events retained in ring buffer for replay
3. **Prometheus Metrics**: Request latency, error rates, active connections
4. **Health Snapshots**: Component-level health tracking

---

## Future Enhancement Areas

Based on code review:

1. **Connection pooling** for upstream provider calls
2. **Request tracing** with distributed correlation IDs
3. **Multi-tenant support** (isolated configs per tenant)
4. **GraphQL API** alternative to REST
5. **Offline mode** with queued request processing