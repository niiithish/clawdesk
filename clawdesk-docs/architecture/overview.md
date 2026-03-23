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

## React Native Performance Guidelines

### List Performance (Critical)
- **Use FlashList** for message lists instead of ScrollView
- **Pass primitives** to list items (messageId, content, timestamp) instead of full objects
- **Memoize components** with `memo()` for efficient re-renders
- **Hoist callbacks** to list root, pass IDs to children
- **Avoid inline styles** in renderItem - use StyleSheet.create
- **Use getItemType** if messages have different layouts (text, image, system)
- **Keep list items lightweight** - no data fetching or heavy computations inside

### State Management
- **Use Zustand selectors** instead of React Context in list items
- **Derive values** during render instead of storing in state
- **Use `undefined` as initial state** with nullish coalescing for reactive fallbacks
- **Minimize context usage** - prefer Zustand for shared state

### Navigation
- **Use native-stack navigator** instead of JS stack for better performance
- Use `@react-navigation/native-stack` instead of `@react-navigation/stack`

### Animations
- **Animate only transform and opacity** (GPU-accelerated)
- **Use GestureDetector** with shared values instead of Pressable for press animations
- **Store state** (pressed, progress) in shared values, derive visuals via interpolate
- **Use useDerivedValue** instead of useAnimatedReaction for computed animations

### Images
- **Use expo-image** for optimized image loading with caching and blurhash placeholders
- Request appropriately-sized images (2x display size for retina)
- Use priority and cachePolicy props for control

### Styling
- **Use StyleSheet.create** instead of inline style objects
- **Use gap** instead of margin for spacing between elements
- **Use CSS box-shadow** string syntax for shadows
- **Avoid multiple font sizes** - use weight and color for emphasis

### Rendering
- **Never use && with potentially falsy values** (0, "") - use ternary or !!
- **Wrap strings in Text components** - React Native crashes if strings are direct children of View

## References

- [React Native Architecture](https://reactnative.dev/docs/architecture-overview)
- [Openclaw Architecture](../openclaw/architecture.md)
- [WebRTC Architecture](../webrtc/architecture.md)
