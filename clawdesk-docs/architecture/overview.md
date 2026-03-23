# Clawdesk Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Clawdesk Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Clawdesk Mobile App                     │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │  │
│  │  │  UI Layer   │  │  State Mgmt │  │   Local Cache   │   │  │
│  │  │             │  │   (Zustand) │  │ (SQLite + MMKV) │   │  │
│  │  │ • Chat      │  │             │  │                 │   │  │
│  │  │ • Pairing   │  │ • Messages  │  │ • Recent msgs   │   │  │
│  │  │ • Settings  │  │ • Connection│  │ • User settings │   │  │
│  │  └──────┬──────┘  └──────┬──────┘  └─────────────────┘   │  │
│  │         │                │                                 │  │
│  │         └────────────────┘                                 │  │
│  │                  │                                          │  │
│  │         ┌────────▼────────┐                                │  │
│  │         │  Core Layer     │                                │  │
│  │         │                 │                                │  │
│  │         │ • WebSocket     │                                │  │
│  │         │ • Protocol      │                                │  │
│  │         │ • Pairing       │                                │  │
│  │         │ • Security      │                                │  │
│  │         └────────┬────────┘                                │  │
│  │                  │                                          │  │
│  └──────────────────┼──────────────────────────────────────────┘  │
│                     │                                             │
│                     │  WebSocket / WebRTC                          │
│                     │                                             │
│  ┌──────────────────┼──────────────────────────────────────────┐  │
│  │                  ▼          Openclaw Gateway                │  │
│  │  ┌───────────────┴─────────────┐  ┌──────────────────────┐ │  │
│  │  │     Gateway Server          │  │    Agent Runtime     │ │  │
│  │  │  (WebSocket on port 18789)  │  │                      │ │  │
│  │  │                             │  │ • LLM inference      │ │  │
│  │  │ • Session management        │  │ • Tool execution     │ │  │
│  │  │ • Protocol handling         │  │ • Context assembly   │ │  │
│  │  │ • Auth validation           │  └──────────────────────┘ │  │
│  │  └───────────────┬─────────────┘                           │  │
│  │                  │                                          │  │
│  │         ┌────────▼────────┐                                │  │
│  │         │   Memory Store  │                                │  │
│  │         │                 │                                │  │
│  │         │ • memory/       │                                │  │
│  │         │   YYYY-MM-DD.md │                                │  │
│  │         │ • MEMORY.md     │                                │  │
│  │         │ • Session files │                                │  │
│  │         └─────────────────┘                                │  │
│  │                                                            │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow

### Sending a Message

```
1. User types message → ChatScreen
2. Message added to local state → Zustand store
3. Message saved to cache → SQLite
4. Message sent via WebSocket → Gateway
5. Gateway processes → Agent Runtime
6. Agent generates response → Gateway
7. Gateway sends events (chat.delta, chat.final) → App
8. App renders response → UI
9. Response saved to cache → SQLite
```

### Connection Establishment

```
1. User opens app
2. App checks stored connection info (MMKV)
3. App attempts WebSocket connection
4. Gateway sends connect.challenge event
5. App sends connect request with token
6. Gateway validates token
7. Gateway sends hello-ok response
8. Connection established
9. App subscribes to chat events
```

## Component Architecture

### Core Layer

| Module | Responsibility |
|--------|---------------|
| **WebSocketClient** | Manages WebSocket connection, reconnection |
| **ProtocolHandler** | Serializes/deserializes messages |
| **RequestManager** | Tracks requests/responses by ID |
| **EventDispatcher** | Routes events to handlers |
| **PairingManager** | Handles QR scanning and device pairing |
| **SecureStorage** | Stores tokens securely |

### Feature Layer

| Feature | Components |
|---------|-----------|
| **Chat** | ChatScreen, MessageList, MessageBubble, MessageInput |
| **Pairing** | PairingScreen, QRScanner, ConnectionStatus |
| **Settings** | SettingsScreen, GatewayConfig |

### State Layer

| Store | State |
|-------|-------|
| **connectionStore** | Connected, connecting, error, gateway info |
| **messageStore** | Messages by session, loading states |
| **settingsStore** | User preferences, theme, notifications |

## Security Architecture

```
┌─────────────────────────────────────────┐
│            Security Layers              │
├─────────────────────────────────────────┤
│                                         │
│  1. Transport Security                  │
│     • WebSocket (ws:// or wss://)       │
│     • TLS for remote connections        │
│                                         │
│  2. Authentication                      │
│     • Gateway token (stored in Keychain)│
│     • Device identity (optional)        │
│                                         │
│  3. Local Security                      │
│     • Encrypted token storage           │
│     • Secure message cache              │
│     • Biometric auth (optional)         │
│                                         │
│  4. Network Security                    │
│     • Token validation on each connect  │
│     • Challenge-response (optional)     │
│                                         │
└─────────────────────────────────────────┘
```

## Storage Architecture

### Secure Storage (react-native-keychain)
- Gateway token
- Device ID
- Private key (if using device identity)

### Fast Storage (MMKV)
- Connection settings
- User preferences
- App state

### Structured Storage (SQLite)
- Message history
- Session metadata
- Cached responses

## Connection Strategy

### MVP (Direct WebSocket)
```
Local Network Only:
┌─────────┐      ┌──────────┐
│  App    │◄────►│  Gateway │
│ (WiFi)  │  WS  │  (WiFi)  │
└─────────┘      └──────────┘
```

### Future (WebRTC P2P)
```
Remote Access:
┌─────────┐      ┌─────────┐      ┌──────────┐
│  App    │◄────►│  STUN   │◄────►│  Gateway │
│ (4G)    │ P2P  │ Server  │      │ (Home)   │
└─────────┘      └─────────┘      └──────────┘
```

## Error Handling Strategy

| Error Type | Handling |
|-----------|----------|
| Network error | Retry with exponential backoff |
| Auth error | Prompt for re-pairing |
| Gateway offline | Queue messages, retry when online |
| Protocol error | Log, disconnect, reconnect |
| Timeout | Show timeout message, allow retry |

## Scalability Considerations

### Current (Single Gateway)
- One app → One gateway connection
- Local cache for recent messages
- SQLite for message history

### Future (Multiple Gateways)
- Support multiple saved connections
- Switch between gateways
- Sync across devices (optional)

## Performance Targets

| Metric | Target |
|--------|--------|
| App launch time | < 2 seconds |
| Message send latency | < 100ms |
| First response latency | < 500ms |
| UI update on new message | < 16ms (60fps) |
| Cache query time | < 50ms |

## References

- [React Native Architecture](https://reactnative.dev/docs/architecture-overview)
- [Openclaw Architecture](../openclaw/architecture.md)
- [WebRTC Architecture](../webrtc/architecture.md)
