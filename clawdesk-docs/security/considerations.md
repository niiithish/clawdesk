# Security Considerations

## Overview

Security is critical for Clawdesk since it connects to user's personal Openclaw gateway and handles potentially sensitive conversations.

## Threat Model

### Assets to Protect

| Asset | Risk Level | Impact if Compromised |
|-------|-----------|----------------------|
| Gateway Token | High | Unauthorized access to Openclaw |
| Conversation History | Medium | Privacy breach |
| User Settings | Low | Minimal impact |

### Threats

| Threat | Likelihood | Impact | Mitigation |
|--------|-----------|--------|------------|
| Token theft from device | Medium | High | Secure storage |
| Man-in-the-middle attack | Low | High | TLS encryption |
| QR code interception | Low | Medium | Short-lived tokens |
| Gateway compromise | Low | Critical | Network segmentation |
| Local cache access | Medium | Medium | Device encryption |

## Security Layers

### 1. Transport Security

#### Local Network (MVP)
```
ws://192.168.1.100:18789/ws
```
- No encryption
- Protected by WiFi encryption (WPA2/WPA3)
- Suitable for trusted home networks

#### Remote Access (Future)
```
wss://openclaw.example.com/ws
```
- TLS 1.2+ encryption
- Certificate validation
- Protects against MITM attacks

### 2. Authentication

#### Token-Based (MVP)

```typescript
// Secure storage
import * as Keychain from 'react-native-keychain';

// Store token
await Keychain.setGenericPassword(
  'gateway_token',
  token,
  { service: 'com.clawdesk.gateway' }
);

// Retrieve token
const credentials = await Keychain.getGenericPassword(
  { service: 'com.clawdesk.gateway' }
);
```

**Platforms:**
- **iOS:** Keychain (kSecAttrAccessibleWhenUnlocked)
- **Android:** Keystore + EncryptedSharedPreferences

#### Device Identity (Future)

```typescript
// Generate device key pair
const keyPair = await generateKeyPair();

// Store private key securely
await SecureStorage.setItem('device_private_key', keyPair.privateKey);

// Send public key to gateway during pairing
const connectRequest = {
  device: {
    id: deviceId,
    publicKey: keyPair.publicKey,
    signature: sign(challenge, keyPair.privateKey)
  }
};
```

### 3. Local Storage Security

#### Secure Storage (react-native-keychain)
- Gateway token
- Device private key (if used)
- Connection credentials

#### Encrypted Storage (MMKV with encryption)
```typescript
import { MMKV } from 'react-native-mmkv';

const storage = new MMKV({
  id: 'clawdesk-storage',
  encryptionKey: 'your-encryption-key'
});
```

#### SQLite (Message Cache)
- Store messages in app-specific directory
- Protected by iOS/Android sandbox
- Optional: SQLCipher for encryption at rest

### 4. Network Security

#### TLS Pinning (Future)
```typescript
// Pin specific certificate
const config = {
  tlsFingerprint: 'SHA256:ABC123...'
};
```

#### Certificate Validation
- Always validate server certificates
- Don't accept self-signed certificates in production
- Use certificate pinning for known gateways

## Best Practices

### Token Management

1. **Generate strong tokens**
   - Minimum 32 characters
   - Cryptographically random
   - Example: `openssl rand -base64 32`

2. **Rotate tokens regularly**
   - Recommend monthly rotation
   - User can regenerate via `openclaw doctor --generate-gateway-token`

3. **Store securely**
   - Never in AsyncStorage (unencrypted)
   - Never in plain text files
   - Use platform secure storage only

4. **Clear on sign out**
   - Remove token from secure storage
   - Clear message cache
   - Reset connection state

### QR Code Security

```typescript
interface QRCodeData {
  version: string;
  gateway: {
    url: string;
    token: string;
    name: string;
    expiresAt?: number; // Optional: token expiration
  };
}

// Validate QR code
function validateQRCode(data: QRCodeData): boolean {
  // Check version
  if (data.version !== '1.0') return false;
  
  // Check required fields
  if (!data.gateway?.url || !data.gateway?.token) return false;
  
  // Check expiration (if set)
  if (data.gateway.expiresAt && Date.now() > data.gateway.expiresAt) {
    return false;
  }
  
  return true;
}
```

**Recommendations:**
- Display QR code only when user requests
- Optional: Set expiration time (5 minutes)
- Log pairing attempts
- Allow revoking paired devices

### Connection Security

```typescript
class SecureWebSocketClient {
  private token: string;
  private url: string;
  private ws: WebSocket | null = null;
  
  async connect(): Promise<void> {
    // 1. Validate URL format
    if (!this.isValidUrl(this.url)) {
      throw new Error('Invalid gateway URL');
    }
    
    // 2. Use wss:// for remote connections
    if (this.isRemoteUrl(this.url) && !this.url.startsWith('wss://')) {
      console.warn('Using unencrypted connection for remote gateway');
    }
    
    // 3. Connect with timeout
    this.ws = new WebSocket(this.url);
    
    // 4. Authenticate immediately
    this.ws.onopen = () => {
      this.authenticate();
    };
  }
  
  private isValidUrl(url: string): boolean {
    try {
      const parsed = new URL(url);
      return parsed.protocol === 'ws:' || parsed.protocol === 'wss:';
    } catch {
      return false;
    }
  }
}
```

## Error Handling

### Authentication Errors

```typescript
enum AuthError {
  TOKEN_INVALID = 'AUTH_TOKEN_MISMATCH',
  TOKEN_EXPIRED = 'AUTH_TOKEN_EXPIRED',
  DEVICE_UNAUTHORIZED = 'DEVICE_AUTH_NONCE_REQUIRED'
}

function handleAuthError(error: AuthError): void {
  switch (error) {
    case AuthError.TOKEN_INVALID:
      // Prompt user to re-pair
      showError('Invalid token. Please scan QR code again.');
      navigateToPairingScreen();
      break;
      
    case AuthError.TOKEN_EXPIRED:
      // Prompt for new token
      showError('Token expired. Please generate a new token.');
      break;
      
    case AuthError.DEVICE_UNAUTHORIZED:
      // Device needs approval
      showError('Device not authorized. Please approve in gateway settings.');
      break;
  }
}
```

## Privacy Considerations

### Data Collection

**Minimal data collection:**
- No analytics without user consent
- No crash reporting without consent
- No third-party services

**Local-only processing:**
- Messages processed locally
- No cloud sync (unless user enables)
- All data stays on device

### User Control

```typescript
interface PrivacySettings {
  enableAnalytics: boolean;
  enableCrashReporting: boolean;
  cacheDuration: number; // days to keep messages
  autoClearOnSignOut: boolean;
}
```

## Security Checklist

### Pre-Release

- [ ] Use secure storage for tokens
- [ ] Validate all URLs
- [ ] Implement certificate pinning (for production)
- [ ] Add connection timeout handling
- [ ] Clear sensitive data on sign out
- [ ] Disable debugging in production
- [ ] Review dependency vulnerabilities
- [ ] Enable iOS/Android app sandbox
- [ ] Test on different networks
- [ ] Document security practices

### Ongoing

- [ ] Monitor for security updates
- [ ] Rotate test tokens regularly
- [ ] Review access logs
- [ ] Update dependencies
- [ ] Security audit (if possible)

## Incident Response

### Token Compromised

1. User regenerates token on gateway
2. App detects invalid token
3. Prompt user to re-pair
4. Clear old token from storage

### Gateway Compromised

1. Disconnect all clients
2. Regenerate all tokens
3. Review access logs
4. Re-pair all devices

## References

- [OWASP Mobile Security](https://owasp.org/www-project-mobile-security/)
- [React Native Security](https://reactnative.dev/docs/security)
- [iOS Keychain Services](https://developer.apple.com/documentation/security/keychain_services)
- [Android Keystore](https://developer.android.com/training/articles/keystore)
- [WebSocket Security](https://devcenter.heroku.com/articles/websocket-security)
