# Clawdesk Tech Stack

## Framework

| Technology | Version | Purpose |
|------------|---------|---------|
| **React Native** | 0.72+ | Mobile framework |
| **TypeScript** | 5.0+ | Type-safe development |
| **Metro** | Bundler | React Native bundler |

## Core Libraries

### WebSocket
| Library | Purpose |
|---------|---------|
| `react-native-websocket` | Native WebSocket implementation |

### State Management
| Library | Purpose |
|---------|---------|
| **Zustand** | State management (recommended) |
| **Redux Toolkit** | Alternative state management |

### Storage
| Library | Purpose |
|---------|---------|
| **MMKV** | Fast key-value storage |
| **react-native-sqlite-storage** | SQLite for message cache |
| **react-native-keychain** | Secure token storage (iOS Keychain / Android Keystore) |

### UI Components
| Library | Purpose |
|---------|---------|
| **React Native Paper** | Material Design components |
| **react-native-markdown-display** | Markdown rendering |
| **react-native-vector-icons** | Icon library |
| **react-native-gesture-handler** | Gestures |
| **react-native-reanimated** | Animations |

### Navigation
| Library | Purpose |
|---------|---------|
| **React Navigation 6** | Screen navigation |

### QR Code
| Library | Purpose |
|---------|---------|
| **react-native-camera** | Camera access |
| **react-native-qrcode-scanner** | QR code scanning |
| **react-native-qrcode-svg** | QR code generation |

### WebRTC (Future)
| Library | Purpose |
|---------|---------|
| **react-native-webrtc** | WebRTC for P2P connections |

## Development Tools

| Tool | Purpose |
|------|---------|
| **ESLint** | Code linting |
| **Prettier** | Code formatting |
| **Husky** | Git hooks |
| **Jest** | Unit testing |
| **Detox** | E2E testing |

## Project Structure

```
clawdesk/
├── src/
│   ├── core/              # Core functionality
│   │   ├── connection/    # WebSocket, pairing
│   │   ├── protocol/      # Message types, handlers
│   │   └── storage/       # Secure storage, cache
│   ├── features/          # Feature modules
│   │   ├── chat/          # Chat screen, components
│   │   ├── pairing/       # QR pairing
│   │   └── settings/      # Settings screen
│   ├── store/             # State management
│   └── App.tsx           # Entry point
├── android/              # Android-specific
├── ios/                  # iOS-specific
└── __tests__/           # Test files
```

## Platform Support

| Platform | Minimum Version |
|----------|-----------------|
| iOS | 12+ |
| Android | 5.0+ (API 21+) |

## Build Tools

| Tool | Purpose |
|------|---------|
| **Xcode** | iOS builds |
| **Android Studio** | Android builds |
| **CocoaPods** | iOS dependencies |
| **Gradle** | Android builds |

## Package Manager

- **npm** or **yarn** (recommended: yarn)
- **CocoaPods** for iOS native modules

## Recommended VS Code Extensions

- ESLint
- Prettier
- React Native Tools
- TypeScript Importer
- Auto Rename Tag

## Environment

| Requirement | Version |
|-------------|---------|
| Node.js | 18+ |
| npm/yarn | Latest |
| React Native CLI | Latest |
| Xcode | 14+ (for iOS) |
| Android SDK | API 33+ |
| Java | 11+ |

## Dependencies Summary

```json
{
  "dependencies": {
    "react": "18.2.0",
    "react-native": "0.72.0",
    "react-native-websocket": "^1.0.0",
    "zustand": "^4.4.0",
    "react-native-mmkv": "^2.11.0",
    "react-native-sqlite-storage": "^6.0.1",
    "react-native-keychain": "^8.1.0",
    "react-native-paper": "^5.10.0",
    "react-native-markdown-display": "^7.0.0",
    "@react-navigation/native": "^6.1.0",
    "react-native-camera": "^4.2.1",
    "react-native-qrcode-scanner": "^1.5.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "typescript": "^5.0.0",
    "eslint": "^8.0.0",
    "prettier": "^3.0.0",
    "jest": "^29.0.0"
  }
}
```

## Alternative Stacks Considered

| Alternative | Pros | Cons | Decision |
|-------------|------|------|----------|
| **Expo** | Easier setup, managed workflow | Limited native module support | Not chosen - need native modules |
| **Flutter** | Fast UI, single codebase | Different ecosystem, Dart | Not chosen - prefer React ecosystem |
| **Native (Swift/Kotlin)** | Best performance | Separate codebases | Not chosen - too complex for MVP |

## Why This Stack?

1. **React Native**: Matches Openclaw's Node.js/TypeScript ecosystem
2. **TypeScript**: Type safety across client and protocol
3. **Zustand**: Simple, lightweight state management
4. **MMKV**: Fast storage for React Native
5. **React Native Paper**: Material Design, good UX
6. **WebSocket**: Native support, no extra dependencies
