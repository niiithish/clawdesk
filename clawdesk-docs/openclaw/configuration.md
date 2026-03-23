# Openclaw Configuration

## Gateway Configuration

Openclaw stores configuration in `~/.openclaw/openclaw.json` (JSON5 format with Zod validation).

## Key Settings for Remote Access

### Mode

```bash
openclaw config set gateway.mode remote
```

| Value | Description |
|-------|-------------|
| `local` | Loopback only (127.0.0.1) - default |
| `remote` | Allow external connections |

### Bind Address

```bash
openclaw config set gateway.bind lan
```

| Value | Description |
|-------|-------------|
| `loopback` | 127.0.0.1 only |
| `lan` | 0.0.0.0 (all interfaces) - recommended |
| `tailnet` | Tailscale network |

### Port

```bash
openclaw config set gateway.port 18789
```

Default: 18789

### Authentication Mode

```bash
openclaw config set gateway.auth.mode token
```

| Value | Description |
|-------|-------------|
| `token` | Token-based auth (recommended) |
| `password` | Password-based auth |

### Authentication Token

```bash
# Generate token
openclaw doctor --generate-gateway-token

# Or set manually
openclaw config set gateway.auth.token "YOUR_TOKEN_HERE"
```

## Security Settings

### Control UI Origins

```bash
openclaw config set gateway.controlUi.allowedOrigins '["https://yourdomain.com"]'
```

Prevents cross-origin WebSocket hijacking.

### File Permissions

```bash
chmod 600 ~/.openclaw/openclaw.json
chmod 700 ~/.openclaw
```

## TLS Configuration

### TLS Fingerprint Pinning

```bash
openclaw config set gateway.remote.tlsFingerprint "SHA256_FINGERPRINT"
```

## Sample Configuration

```json
{
  "gateway": {
    "mode": "remote",
    "bind": "lan",
    "port": 18789,
    "auth": {
      "mode": "token",
      "token": "your-secure-token-here"
    },
    "controlUi": {
      "allowedOrigins": ["*"]
    }
  }
}
```

## Commands

### Start Gateway
```bash
openclaw gateway start
```

### Restart Gateway
```bash
openclaw gateway restart
```

### Check Status
```bash
openclaw gateway status
openclaw gateway probe
```

### Generate Token
```bash
openclaw doctor --generate-gateway-token
```

## Troubleshooting

### Gateway Won't Start
- Check if port 18789 is already in use: `lsof -i :18789`
- Check if another Openclaw instance is running
- Remove stale PID: `rm ~/.openclaw/gateway.pid`

### Connection Refused
- Verify `gateway.mode` is set to `remote`
- Verify `gateway.bind` is set to `lan` or `0.0.0.0`
- Check firewall rules
- Verify token is set correctly

### Token Mismatch
- Regenerate token: `openclaw doctor --generate-gateway-token`
- Update client with new token
- Ensure token is properly stored in config file

## References

- [Openclaw Gateway Security Docs](https://docs.openclaw.ai/gateway/security)
- [Openclaw Configuration Reference](https://docs.openclaw.ai/gateway/configuration-reference)
