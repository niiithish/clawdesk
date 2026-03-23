# Getting Started with Clawdesk

## Prerequisites

### Development Environment

- Node.js 18+
- npm or yarn
- React Native CLI
- Xcode 14+ (for iOS development on macOS)
- Android Studio (for Android development)

### Openclaw Gateway

Before using Clawdesk, you need a running Openclaw gateway:

1. **Install Openclaw:**
   ```bash
   # Using Homebrew (macOS/Linux)
   brew install openclaw
   
   # Or download from GitHub releases
   ```

2. **Configure for remote access:**
   ```bash
   # Generate token
   openclaw doctor --generate-gateway-token
   
   # Configure gateway
   openclaw config set gateway.mode remote
   openclaw config set gateway.bind lan
   openclaw config set gateway.auth.mode token
   ```

3. **Start gateway:**
   ```bash
   openclaw gateway start
   ```

4. **Get your IP address:**
   ```bash
   # macOS/Linux
   ifconfig | grep "inet "
   
   # Your gateway URL will be:
   # ws://YOUR_IP:18789/ws
   ```

## Initial Setup

### 1. Create React Native Project

```bash
# Using React Native CLI
npx react-native@latest init Clawdesk

# Navigate to project
cd Clawdesk
```

### 2. Install Dependencies

```bash
# Core dependencies
npm install zustand react-native-mmkv react-native-keychain
npm install react-native-paper react-native-vector-icons
npm install react-native-markdown-display

# Navigation
npm install @react-navigation/native @react-navigation/stack
npm install react-native-gesture-handler react-native-reanimated

# QR Code scanning
npm install react-native-camera react-native-qrcode-scanner

# TypeScript types
npm install -D @types/react @types/react-native
```

### 3. iOS Setup

```bash
cd ios
pod install
cd ..
```

### 4. Android Setup

Update `android/app/build.gradle`:
```gradle
android {
    // ...
    
    defaultConfig {
        // ...
        minSdkVersion 21
        targetSdkVersion 33
    }
}
```

### 5. Configure Permissions

**iOS - `ios/Clawdesk/Info.plist`:**
```xml
<key>NSCameraUsageDescription</key>
<string>Camera is needed to scan QR codes for pairing with Openclaw gateway</string>
```

**Android - `android/app/src/main/AndroidManifest.xml`:**
```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

## Project Structure

Create the following directory structure:

```
src/
├── core/
│   ├── connection/
│   │   └── WebSocketClient.ts
│   ├── protocol/
│   │   └── MessageTypes.ts
│   └── storage/
│       └── SecureStorage.ts
├── features/
│   ├── chat/
│   │   └── ChatScreen.tsx
│   ├── pairing/
│   │   └── PairingScreen.tsx
│   └── settings/
│       └── SettingsScreen.tsx
├── store/
│   └── connectionStore.ts
└── App.tsx
```

## First Connection Test

### 1. Create Basic WebSocket Client

```typescript
// src/core/connection/WebSocketClient.ts

export class WebSocketClient {
  private ws: WebSocket | null = null;
  private url: string;
  private token: string;

  constructor(url: string, token: string) {
    this.url = url;
    this.token = token;
  }

  connect(): Promise<void> {
    return new Promise((resolve, reject) => {
      this.ws = new WebSocket(this.url);

      this.ws.onopen = () => {
        console.log('Connected to gateway');
        this.sendConnectRequest();
      };

      this.ws.onmessage = (event) => {
        const data = JSON.parse(event.data);
        console.log('Received:', data);
        
        if (data.type === 'res' && data.payload?.type === 'hello-ok') {
          console.log('Authentication successful!');
          resolve();
        }
      };

      this.ws.onerror = (error) => {
        console.error('WebSocket error:', error);
        reject(error);
      };
    });
  }

  private sendConnectRequest() {
    const connectRequest = {
      type: 'req',
      id: '1',
      method: 'connect',
      params: {
        minProtocol: 3,
        maxProtocol: 3,
        client: {
          id: 'clawdesk-test',
          version: '1.0.0',
          platform: 'ios',
          mode: 'operator'
        },
        role: 'operator',
        scopes: ['operator.read', 'operator.write'],
        auth: { token: this.token },
        locale: 'en-US',
        userAgent: 'clawdesk/1.0.0'
      }
    };

    this.ws?.send(JSON.stringify(connectRequest));
  }
}
```

### 2. Create Test Screen

```typescript
// src/App.tsx

import React, { useState } from 'react';
import { View, Text, Button, TextInput, StyleSheet } from 'react-native';
import { WebSocketClient } from './core/connection/WebSocketClient';

export default function App() {
  const [url, setUrl] = useState('ws://192.168.1.100:18789/ws');
  const [token, setToken] = useState('');
  const [status, setStatus] = useState('Not connected');

  const connect = async () => {
    try {
      setStatus('Connecting...');
      const client = new WebSocketClient(url, token);
      await client.connect();
      setStatus('Connected!');
    } catch (error) {
      setStatus(`Error: ${error.message}`);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Clawdesk Test</Text>
      
      <Text>Gateway URL:</Text>
      <TextInput
        value={url}
        onChangeText={setUrl}
        style={styles.input}
      />
      
      <Text>Token:</Text>
      <TextInput
        value={token}
        onChangeText={setToken}
        secureTextEntry
        style={styles.input}
      />
      
      <Button title="Connect" onPress={connect} />
      
      <Text style={styles.status}>Status: {status}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 20,
  },
  title: {
    fontSize: 20,
    marginBottom: 20,
  },
  input: {
    borderWidth: 1,
    padding: 10,
    marginVertical: 10,
  },
  status: {
    marginTop: 20,
  },
});
```

### 3. Run the App

```bash
# iOS
npx react-native run-ios

# Android
npx react-native run-android
```

### 4. Test Connection

1. Enter your gateway URL (e.g., `ws://192.168.1.100:18789/ws`)
2. Enter your gateway token
3. Tap "Connect"
4. Check console for "Authentication successful!"

## Troubleshooting

### Connection Refused

- Verify Openclaw gateway is running: `openclaw gateway status`
- Check gateway is configured for remote mode: `openclaw config get gateway.mode`
- Verify bind address: `openclaw config get gateway.bind`
- Check firewall rules
- Ensure device and gateway are on same network (for MVP)

### Authentication Failed

- Verify token is correct
- Regenerate token: `openclaw doctor --generate-gateway-token`
- Check token is properly copied (no extra spaces)

### Network Issues

- Test with browser WebSocket client first
- Check if port 18789 is accessible
- Verify no VPN is blocking connections

## Next Steps

Once you have a basic connection working:

1. **Implement proper message handling** - See [Protocol Docs](./openclaw/protocol.md)
2. **Add QR code pairing** - See [Implementation Plan](./plan/implementation.md)
3. **Create chat UI** - Build message bubbles and input
4. **Add local storage** - Cache messages for offline viewing

## Resources

- [React Native Docs](https://reactnative.dev/docs/getting-started)
- [Openclaw Protocol](./openclaw/protocol.md)
- [Implementation Plan](./plan/implementation.md)
- [Architecture Overview](./architecture/overview.md)

## Support

For issues or questions:
- Open an issue on GitHub
- Check Openclaw documentation: https://docs.openclaw.ai
- Join the Openclaw community Discord
