# Clawdesk Implementation Plan

## Phase 1: MVP (Minimum Viable Product)

**Goal:** Basic chat functionality with direct WebSocket connection

**Timeline:** 2-3 weeks

### Week 1: Core Connection Layer

#### Day 1-2: Project Setup
- [ ] Initialize React Native project
- [ ] Set up TypeScript
- [ ] Configure ESLint and Prettier
- [ ] Install core dependencies:
  - react-native-websocket
  - zustand
  - react-native-mmkv
  - react-native-keychain
  - react-native-paper

#### Day 3-4: WebSocket Client
- [ ] Create WebSocketClient class
- [ ] Implement connection/disconnection
- [ ] Handle message framing (req/res/event)
- [ ] Implement reconnection strategy
- [ ] Add connection status tracking

**Key File:** `src/core/connection/WebSocketClient.ts`

```typescript
// Interface
interface WebSocketClient {
  connect(url: string, token: string): Promise<void>
  disconnect(): void
  send(method: string, params: any): Promise<any>
  on(event: string, handler: Function): void
  getStatus(): ConnectionStatus
}
```

#### Day 5-7: Protocol Layer
- [ ] Define message types (TypeScript interfaces)
- [ ] Implement protocol serialization
- [ ] Create RequestManager for tracking
- [ ] Implement event dispatcher
- [ ] Handle hello-ok handshake

**Key Files:**
- `src/core/protocol/MessageTypes.ts`
- `src/core/protocol/MessageHandler.ts`
- `src/core/protocol/RequestManager.ts`

### Week 2: Pairing & Security

#### Day 8-10: Secure Storage
- [ ] Implement SecureStorage wrapper
- [ ] Store gateway token in Keychain/Keystore
- [ ] Store connection settings
- [ ] Store device ID

**Key File:** `src/core/storage/SecureStorage.ts`

#### Day 11-14: QR Pairing
- [ ] Create QR code scanner screen
- [ ] Parse QR code JSON data
- [ ] Validate QR format
- [ ] Store connection info securely
- [ ] Test connection on scan success

**Key Files:**
- `src/features/pairing/PairingScreen.tsx`
- `src/features/pairing/QRScanner.tsx`
- `src/core/connection/PairingManager.ts`

**QR Code Format:**
```json
{
  "version": "1.0",
  "gateway": {
    "url": "ws://192.168.1.100:18789/ws",
    "token": "abc123...",
    "name": "My Openclaw"
  }
}
```

### Week 3: Chat UI & Integration

#### Day 15-17: Chat Screen
- [ ] Create ChatScreen component
- [ ] Implement MessageList using FlashList (virtualized)
- [ ] Create MessageBubble component (memoized)
  - User messages (right-aligned)
  - Agent messages (left-aligned)
- [ ] Add MessageInput component
- [ ] Implement send message flow

**Key Files:**
- `src/features/chat/ChatScreen.tsx`
- `src/features/chat/MessageList.tsx`
- `src/features/chat/MessageBubble.tsx`
- `src/features/chat/MessageInput.tsx`

**Performance Guidelines:**
- Use FlashList instead of ScrollView for message list
- Pass primitives (messageId, content, timestamp, isUser) to MessageBubble instead of full message object
- Use `getItemType` if supporting different message types (text, image, system)
- Memoize MessageBubble with `memo()` for efficient re-rendering
- Use Zustand selectors in MessageBubble instead of passing data from parent
- Keep MessageBubble lightweight - no heavy computations or queries inside

**Example MessageBubble:**
```typescript
import React, { memo } from 'react';
import { View, Text, StyleSheet } from 'react-native';

interface MessageBubbleProps {
  messageId: string;
  content: string;
  timestamp: number;
  isUser: boolean;
}

export const MessageBubble = memo(function MessageBubble({
  messageId,
  content,
  timestamp,
  isUser,
}: MessageBubbleProps) {
  // Derive styles inside component for memoization efficiency
  const bubbleStyle = isUser ? styles.userBubble : styles.agentBubble;
  
  return (
    <View style={[styles.container, isUser ? styles.userContainer : styles.agentContainer]}>
      <View style={bubbleStyle}>
        <Text style={styles.text}>{content}</Text>
      </View>
    </View>
  );
});

const styles = StyleSheet.create({
  container: {
    padding: 8,
  },
  userContainer: {
    alignItems: 'flex-end',
  },
  agentContainer: {
    alignItems: 'flex-start',
  },
  userBubble: {
    backgroundColor: '#007AFF',
    borderRadius: 16,
    padding: 12,
    maxWidth: '80%',
  },
  agentBubble: {
    backgroundColor: '#E5E5EA',
    borderRadius: 16,
    padding: 12,
    maxWidth: '80%',
  },
  text: {
    color: '#000',
  },
});
```

#### Day 18-19: Markdown Rendering
- [ ] Install react-native-markdown-display
- [ ] Create MarkdownRenderer component
- [ ] Style for code blocks, links, etc.
- [ ] Test with Openclaw responses

**Key File:** `src/features/chat/MarkdownRenderer.tsx`

#### Day 20-21: Local Cache
- [ ] Set up SQLite database
- [ ] Create message table schema
- [ ] Implement save/load messages
- [ ] Load recent messages on connect

**Key Files:**
- `src/core/storage/MessageCache.ts`
- `src/core/storage/Database.ts`

### Week 3 (Continued): State Management

#### Day 20-21: Zustand Stores
- [ ] Create connectionStore
- [ ] Create messageStore
- [ ] Create settingsStore
- [ ] Wire up components to stores

**Key Files:**
- `src/store/connectionStore.ts`
- `src/store/messageStore.ts`
- `src/store/settingsStore.ts`

## Phase 2: Remote Access (WebRTC)

**Goal:** Enable remote access from anywhere

**Timeline:** 2 weeks

### Week 4: WebRTC Integration

- [ ] Install react-native-webrtc
- [ ] Create WebRTC manager
- [ ] Implement STUN server configuration
- [ ] Create WebRTC signaling via QR code
- [ ] Test P2P connection

**Key File:** `src/core/connection/WebRTCManager.ts`

### Week 5: Community TURN

- [ ] Create community TURN server list
- [ ] Implement TURN fallback
- [ ] Test with restrictive NATs
- [ ] Add connection diagnostics

## Phase 3: Polish & Features

**Goal:** Production-ready app

**Timeline:** 2 weeks

### Week 6: UI Polish

- [ ] Add loading states
- [ ] Add error messages
- [ ] Implement pull-to-refresh
- [ ] Add connection status indicator
- [ ] Dark/light theme support
- [ ] Animations and transitions (using Reanimated)

**Animation Guidelines:**
- Use `GestureDetector` with `Gesture.Tap()` for button press animations
- Animate only `transform` and `opacity` (GPU-accelerated)
- Store press state in shared values, derive scale via `interpolate`
- Example animated button:
```typescript
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withTiming,
  interpolate,
  runOnJS,
} from 'react-native-reanimated';

function AnimatedButton({ onPress, children }: Props) {
  const pressed = useSharedValue(0);

  const tap = Gesture.Tap()
    .onBegin(() => pressed.set(withTiming(1)))
    .onFinalize(() => pressed.set(withTiming(0)))
    .onEnd(() => runOnJS(onPress)());

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      { scale: interpolate(pressed.get(), [0, 1], [1, 0.95]) },
    ],
  }));

  return (
    <GestureDetector gesture={tap}>
      <Animated.View style={animatedStyle}>
        {children}
      </Animated.View>
    </GestureDetector>
  );
}
```

### Week 7: Additional Features

- [ ] Multiple gateway support
- [ ] Push notifications
- [ ] Voice messages (optional)
- [ ] File attachments (optional)
- [ ] Search messages
- [ ] Export conversation

## Directory Structure

```
src/
├── core/
│   ├── connection/
│   │   ├── WebSocketClient.ts
│   │   ├── PairingManager.ts
│   │   └── ReconnectionStrategy.ts
│   ├── protocol/
│   │   ├── MessageTypes.ts
│   │   ├── MessageHandler.ts
│   │   └── RequestManager.ts
│   └── storage/
│       ├── SecureStorage.ts
│       ├── MessageCache.ts
│       └── Database.ts
├── features/
│   ├── chat/
│   │   ├── ChatScreen.tsx
│   │   ├── MessageList.tsx
│   │   ├── MessageBubble.tsx
│   │   ├── MessageInput.tsx
│   │   └── MarkdownRenderer.tsx
│   ├── pairing/
│   │   ├── PairingScreen.tsx
│   │   └── QRScanner.tsx
│   └── settings/
│       └── SettingsScreen.tsx
├── store/
│   ├── connectionStore.ts
│   ├── messageStore.ts
│   └── settingsStore.ts
├── utils/
│   └── helpers.ts
└── App.tsx
```

## Testing Strategy

### Unit Tests
- WebSocketClient
- MessageHandler
- RequestManager
- SecureStorage

### Integration Tests
- Connection flow
- Message sending/receiving
- QR pairing
- State management

### Manual Testing
- Different networks (WiFi, 4G)
- Different Openclaw versions
- Error scenarios
- UI/UX flow

## Key Decisions

### Authentication: Token-Only (MVP)
- Simpler to implement
- Sufficient for personal use
- Device identity can be added later

### Connection: Direct WebSocket (MVP)
- Local network only
- Fast to implement
- WebRTC added in Phase 2

### State: Zustand
- Lightweight
- TypeScript support
- No boilerplate

### Storage: Hybrid
- Secure: Keychain (token)
- Fast: MMKV (settings)
- Structured: SQLite (messages)

## Success Criteria

### MVP Done When:
- [ ] User can scan QR and connect
- [ ] User can send/receive text messages
- [ ] Messages are persisted locally
- [ ] Connection status is visible
- [ ] App handles disconnections gracefully

### Phase 2 Done When:
- [ ] Remote access works via WebRTC
- [ ] 80%+ success rate on different networks
- [ ] Community TURN fallback works

### Phase 3 Done When:
- [ ] App feels polished and professional
- [ ] No major bugs
- [ ] Ready for App Store submission

## Next Steps

1. Set up React Native project
2. Implement WebSocketClient
3. Test connection to Openclaw
4. Build QR scanner
5. Create chat UI

See [Getting Started](../getting-started.md) for initial setup instructions.
