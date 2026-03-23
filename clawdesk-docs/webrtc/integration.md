# WebRTC Integration for Remote Access

## Overview

WebRTC enables peer-to-peer connections between the mobile app and Openclaw gateway, allowing remote access from anywhere.

## Why WebRTC?

| Approach | Cost | Success Rate | Latency | Infrastructure |
|----------|------|--------------|---------|----------------|
| **Direct WebSocket** | $0 | 100% (local only) | Low | None |
| **WebRTC P2P** | $0 | 85-90% | Low | Free STUN servers |
| **TURN Relay** | $5-10/month | 100% | Medium | Small VPS |

## WebRTC Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    WebRTC Connection Flow                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐                    ┌─────────────┐             │
│  │  Phone      │                    │  Gateway    │             │
│  │  (App)      │                    │  (Openclaw) │             │
│  └──────┬──────┘                    └──────┬──────┘             │
│         │                                   │                    │
│         │ 1. Both connect to STUN server    │                    │
│         │    (stun.l.google.com:19302)      │                    │
│         │                                   │                    │
│         │ 2. Exchange ICE candidates        │                    │
│         │    (via QR code signaling)        │                    │
│         │                                   │                    │
│         │ 3. STUN reveals public IPs        │                    │
│         │    • Phone: 203.0.113.5:54321     │                    │
│         │    • Gateway: 198.51.100.10:9876  │                    │
│         │                                   │                    │
│         │◄────── 4. Direct P2P connection ──►│                    │
│         │                                   │                    │
│         │ 5. WebSocket over P2P             │                    │
│         │    (encrypted with DTLS)          │                    │
│         │                                   │                    │
│  ┌──────┴──────┐                    ┌──────┴──────┐             │
│  │  Data       │◄──────────────────►│  Data       │             │
│  │  Channel    │   (Encrypted)      │  Channel    │             │
│  └─────────────┘                    └─────────────┘             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## STUN vs TURN

### STUN (Session Traversal Utilities for NAT)
- **Cost:** $0 (Google provides free servers)
- **Purpose:** Discover public IP addresses
- **Traffic:** Only small discovery messages (~100 bytes)
- **Works for:** 85-90% of connections
- **Limitation:** Fails on symmetric NATs

**Free STUN Servers:**
```
stun:stun.l.google.com:19302
stun:stun1.l.google.com:19302
stun:stun2.l.google.com:19302
stun:stun3.l.google.com:19302
stun:stun4.l.google.com:19302
```

### TURN (Traversal Using Relays around NAT)
- **Cost:** $5-10/month (small VPS)
- **Purpose:** Relay all traffic when P2P fails
- **Traffic:** All media/data (can be significant)
- **Works for:** 100% of connections
- **Limitation:** Adds latency, costs money

## Connection Success Rates

### Real-World Data

| Source | Sample | TURN Usage |
|--------|--------|------------|
| Google (libjingle) | Production | ~8% |
| callstats.io | Billions of minutes | 22% |
| appear.in | Video chat | ~20% |
| WebRTC community | Various | 20-30% |

**Verdict:** 20-30% of connections need TURN relay.

### For Clawdesk (200 users)

| Scenario | Users Needing TURN | Cost/Month |
|----------|-------------------|------------|
| STUN only | 0 (but 20% can't connect) | $0 |
| STUN + TURN | 40 users (20%) | $5-10 |
| Community TURN | Distributed | $0 |

## Implementation Strategy

### Tiered Connection

```
Priority 1: Local Network (same WiFi)
  └─ Success: 100%
  └─ Cost: $0

Priority 2: WebRTC P2P via STUN
  └─ Success: 85-90%
  └─ Cost: $0

Priority 3: Community TURN Servers
  └─ Success: 95-98%
  └─ Cost: $0 (community hosted)

Priority 4: Your TURN Server (Optional)
  └─ Success: 100%
  └─ Cost: $5-10/month
```

### QR Code Signaling

```json
{
  "version": "1.0",
  "type": "webrtc-offer",
  "gateway": {
    "localUrl": "ws://192.168.1.100:18789/ws",
    "token": "abc123..."
  },
  "webrtc": {
    "type": "offer",
    "sdp": "v=0\r\no=- 123...",
    "iceServers": [
      {"urls": "stun:stun.l.google.com:19302"}
    ]
  }
}
```

## React Native WebRTC

### Installation

```bash
npm install react-native-webrtc
npx pod-install ios  # iOS
```

### Basic Setup

```typescript
import { RTCPeerConnection } from 'react-native-webrtc';

const peerConnection = new RTCPeerConnection({
  iceServers: [
    { urls: 'stun:stun.l.google.com:19302' }
  ]
});

// Create data channel for WebSocket traffic
const dataChannel = peerConnection.createDataChannel('websocket', {
  ordered: true
});

// Handle ICE candidates
peerConnection.onicecandidate = (event) => {
  if (event.candidate) {
    // Send to peer via QR or signaling
    console.log('ICE Candidate:', event.candidate);
  }
};

// Handle connection state
peerConnection.onconnectionstatechange = (event) => {
  console.log('State:', peerConnection.connectionState);
};

// Create offer
const offer = await peerConnection.createOffer();
await peerConnection.setLocalDescription(offer);

// Offer is now ready to send to peer
```

### WebSocket over WebRTC

```typescript
// Once P2P is established, use data channel as WebSocket

class WebRTCWebSocket {
  private dataChannel: RTCDataChannel;
  
  constructor(peerConnection: RTCPeerConnection) {
    this.dataChannel = peerConnection.createDataChannel('websocket');
    
    this.dataChannel.onopen = () => {
      console.log('Data channel open');
    };
    
    this.dataChannel.onmessage = (event) => {
      // Handle incoming WebSocket message
      this.handleMessage(event.data);
    };
    
    this.dataChannel.onerror = (error) => {
      console.error('Data channel error:', error);
    };
  }
  
  send(data: string) {
    if (this.dataChannel.readyState === 'open') {
      this.dataChannel.send(data);
    }
  }
  
  close() {
    this.dataChannel.close();
  }
}
```

## Community TURN Network

### Concept

Instead of YOU paying for TURN, make it community-driven:

```
Community members host TURN servers
  ↓
App fetches list from GitHub
  ↓
App tries servers in random order
  ↓
Success → Connect
Failure → Try next server
```

### TURN Server List (GitHub)

```json
{
  "version": "1.0",
  "turn_servers": [
    {
      "url": "turn:turn1.clawdesk.io:3478",
      "username": "user",
      "credential": "pass",
      "hosted_by": "Clawdesk Team",
      "location": "US-East"
    },
    {
      "url": "turn:turn2.community.com:3478",
      "username": "user",
      "credential": "pass",
      "hosted_by": "Community Member",
      "location": "EU-West"
    }
  ]
}
```

### Self-Host TURN (coturn)

```bash
# Docker
docker run -d \
  -p 3478:3478 \
  -p 3478:3478/udp \
  -p 5349:5349 \
  -p 5349:5349/udp \
  coturn/coturn \
  -n --log-file=stdout \
  --lt-cred-mech \
  --user=user:password

# Or use docker-compose
docker-compose up -d turn-server
```

## Testing STUN

### Browser Console Test

```javascript
const pc = new RTCPeerConnection({
  iceServers: [{ urls: 'stun:stun.l.google.com:19302' }]
});

pc.onicecandidate = (e) => {
  if (e.candidate) {
    console.log('Type:', e.candidate.type);
    // host = local
    // srflx = STUN worked
    // relay = TURN used
  }
};

pc.createDataChannel('test');
pc.createOffer().then(o => pc.setLocalDescription(o));
```

### Expected Results

| Candidate Type | Meaning |
|---------------|---------|
| `host` | Local IP (same network) |
| `srflx` | Public IP via STUN ✅ |
| `relay` | TURN server used |

## Cost Comparison

| Approach | Monthly Cost | 200 Users | 500 Users |
|----------|-------------|-----------|-----------|
| **STUN Only** | $0 | $0 | $0 |
| **STUN + Your TURN** | $5-10 | $5-10 | $10-20 |
| **STUN + Community TURN** | $0 | $0 | $0 |

## Recommendations

### For MVP (Phase 1)
- Start with **Direct WebSocket** only
- Local network connections
- No WebRTC needed

### For Remote Access (Phase 2)
- Add **WebRTC P2P** with STUN
- Success rate: 85-90%
- Cost: $0

### For Production (Phase 3)
- Add **Community TURN** fallback
- Fetch server list from GitHub
- Success rate: 95-98%
- Cost: $0

### Optional
- Host one small TURN server yourself
- For users who need guaranteed connectivity
- Cost: $5-10/month

## References

- [WebRTC.org](https://webrtc.org/)
- [react-native-webrtc](https://github.com/react-native-webrtc/react-native-webrtc)
- [STUN/TURN Servers Explained](https://webrtc.link/en/articles/stun-turn-servers-webrtc-nat-traversal/)
- [WebRTC Usage Stats](https://webrtchacks.com/usage-stats/)
