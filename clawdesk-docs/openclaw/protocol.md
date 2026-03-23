# Openclaw Gateway Protocol

## Overview

Openclaw uses a WebSocket-based protocol for communication between clients and the gateway.

**Default Endpoint:** `ws://localhost:18789/ws` (local)
**Remote Endpoint:** `ws://<host>:18789/ws` or `wss://<host>/ws` (with TLS)

## Connection Flow

```
1. Client connects to WebSocket endpoint
2. Gateway sends: connect.challenge event
3. Client sends: connect request with auth
4. Gateway validates
5. Gateway sends: hello-ok response
6. Connection established!
```

## Message Framing

All messages are JSON objects with these types:

### Request
```typescript
{
  type: "req",
  id: string,           // Unique request ID
  method: string,       // Method name
  params: object        // Method parameters
}
```

### Response
```typescript
{
  type: "res",
  id: string,           // Matches request ID
  ok: boolean,          // Success/failure
  payload?: object,     // Success data
  error?: object        // Error details
}
```

### Event
```typescript
{
  type: "event",
  event: string,        // Event name
  payload: object,      // Event data
  seq?: number,         // Sequence number
  stateVersion?: number
}
```

## Handshake (Connect)

### 1. Challenge Event (Gateway → Client)

```json
{
  "type": "event",
  "event": "connect.challenge",
  "payload": {
    "nonce": "...",
    "ts": 1737264000000
  }
}
```

### 2. Connect Request (Client → Gateway)

```json
{
  "type": "req",
  "id": "1",
  "method": "connect",
  "params": {
    "minProtocol": 3,
    "maxProtocol": 3,
    "client": {
      "id": "clawdesk-mobile",
      "version": "1.0.0",
      "platform": "ios|android",
      "mode": "operator"
    },
    "role": "operator",
    "scopes": ["operator.read", "operator.write", "chat.send"],
    "caps": [],
    "commands": [],
    "permissions": {},
    "auth": {
      "token": "YOUR_GATEWAY_TOKEN"
    },
    "locale": "en-US",
    "userAgent": "clawdesk/1.0.0"
  }
}
```

### 3. Hello-OK Response (Gateway → Client)

```json
{
  "type": "res",
  "id": "1",
  "ok": true,
  "payload": {
    "type": "hello-ok",
    "protocol": 3,
    "policy": {
      "tickIntervalMs": 15000
    },
    "auth": {
      "deviceToken": "...",
      "role": "operator",
      "scopes": ["operator.read", "operator.write"]
    }
  }
}
```

## Chat Methods

### Send Message

**Request:**
```json
{
  "type": "req",
  "id": "2",
  "method": "chat.send",
  "params": {
    "text": "Hello, agent!",
    "sessionId": "session-123"
  }
}
```

### Chat Events

#### chat.delta (Streaming)
```json
{
  "type": "event",
  "event": "chat.delta",
  "payload": {
    "delta": "Hello",
    "sessionId": "session-123"
  }
}
```

#### chat.final (Complete)
```json
{
  "type": "event",
  "event": "chat.final",
  "payload": {
    "text": "Hello! How can I help you today?",
    "sessionId": "session-123",
    "messageId": "msg-456"
  }
}
```

#### chat.error
```json
{
  "type": "event",
  "event": "chat.error",
  "payload": {
    "error": "...",
    "sessionId": "session-123"
  }
}
```

## Scopes (Operator)

| Scope | Permission |
|-------|------------|
| `operator.read` | Read operations |
| `operator.write` | Write operations |
| `operator.admin` | Administrative access |
| `chat.send` | Send chat messages |

## Error Codes

| Code | Description |
|------|-------------|
| `DEVICE_AUTH_NONCE_REQUIRED` | Missing device nonce |
| `DEVICE_AUTH_NONCE_MISMATCH` | Stale/wrong nonce |
| `DEVICE_AUTH_SIGNATURE_INVALID` | Invalid signature |
| `DEVICE_AUTH_SIGNATURE_EXPIRED` | Signature too old |
| `AUTH_TOKEN_MISMATCH` | Invalid auth token |

## Ping/Pong

The gateway expects periodic pings to keep connection alive:

**Client → Gateway:**
```json
{
  "type": "req",
  "id": "ping-1",
  "method": "ping",
  "params": {}
}
```

Or use WebSocket native ping frames.

Default interval: 15 seconds (from `tickIntervalMs`)

## References

- [Openclaw Gateway Protocol Docs](https://docs.openclaw.ai/gateway/protocol)
- [Openclaw Configuration Reference](https://docs.openclaw.ai/gateway/configuration-reference)
