# Post-Quantum Encryption

Post-quantum cryptography (PQC) protects against the threat of **quantum computers**. EasyTier adds **ML-KEM-768** (FIPS 203, the NIST-standardized Kyber algorithm) on top of its existing encryption layer, providing hybrid post-quantum protection for peer session key establishment.

## What Problem It Solves

EasyTier peers establish sessions through a Noise protocol handshake (`Noise_XX_25519_ChaChaPoly_SHA256`) that uses the X25519 elliptic-curve key exchange:

- An attacker can **record** all ciphertext and key-agreement data of the handshake between peers today ("harvest now").
- Once a sufficiently powerful quantum computer exists, it can break X25519, recover the session keys, and **decrypt all recorded historical traffic** ("decrypt later").

This "harvest now, decrypt later" attack is a long-term threat for most elliptic-curve-based protocols. Post-quantum encryption aims to ensure that traffic recorded today cannot be decrypted by a quantum computer in the future.

## How EasyTier Implements It: Hybrid ML-KEM-768

EasyTier uses a **hybrid** scheme rather than replacing X25519 outright:

1. In the first Noise handshake message, the initiator attaches a fresh ML-KEM-768 encapsulation key.
2. The responder encapsulates a random shared secret to that key and returns the ciphertext in the second handshake message.
3. Both sides mix the ML-KEM shared secret with the existing session root key using HKDF-SHA-256 to derive the final session key.

This way, even if a future quantum computer breaks X25519, the attacker still lacks the ML-KEM shared secret (which exists only in the memory of the two encapsulating/decapsulating peers), so it cannot recover the final session key.

Key design points:

- **Fully backward compatible**: the new handshake fields are optional and ignored by older peers. The hybrid activates only when **both** sides support it; otherwise the session transparently falls back to the original X25519-only flow.
- **Authentication model unchanged**: ML-KEM provides quantum-resistant confidentiality; identity authentication is still performed by the Noise handshake (X25519 static keys + `network_secret` verification).
- **Applies to both direct and relay sessions**: it protects direct P2P connections as well as sessions relayed through shared nodes or public relays.

## How to Enable

The capability is provided by the `post-quantum` Cargo feature, which is included in official default builds. When the feature is compiled in, `enable_post_quantum` defaults to `true`:

```sh
# Enabled by default when the build includes the post-quantum feature
easytier-core -d --network-name office --network-secret 'secret' -p tcp://node-a.example.com:11010

# Explicitly enable
easytier-core -d --enable-post-quantum ...

# Explicitly disable (e.g., for deterministic behavior or minimal handshake overhead)
easytier-core -d --no-enable-post-quantum ...
```

Environment variable: `ET_ENABLE_POST_QUANTUM=true|false`.

In a config file:

```toml
[flags]
enable_post_quantum = true
```

## Compatibility

| Scenario | Behavior |
|----------|----------|
| Both sides enable post-quantum | ML-KEM-768 hybrid is used; the session key carries post-quantum protection |
| One side does not support / disabled | Transparently falls back to X25519-only, identical to older versions |
| Connecting through a shared node | Both direct and relay sessions follow the rules above |

Because the fields are optional with automatic fallback, enabling post-quantum does not break interoperability with older nodes. Even if a network has long-lived nodes that do not support post-quantum, only those links lack post-quantum protection; overall connectivity is unaffected.

## Notes

- **Key rotation**: Post-quantum only affects *session key establishment*. Continue following standard security practices such as rotating `network_secret` and using [Secure Mode](/en/guide/network/secure-mode) for authentication.
- **Performance**: ML-KEM-768 encapsulation/decapsulation runs once per handshake (a few tens of thousands of CPU cycles per connection) and does not affect data-plane throughput.

## Related Links

- [Secure Mode](/en/guide/network/secure-mode): authentication and end-to-end encryption
- [Privacy Policy](/en/guide/privacy): overview of encryption algorithms
