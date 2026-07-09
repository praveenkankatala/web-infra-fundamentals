# SSL/TLS Certificates — Trust, Issuance & the Handshake

**Note on naming:** "SSL" is the term everyone still uses, but the actual technology in use today is **TLS (Transport Layer Security)** — the modern, secure successor. Same underlying principles.

## 1. Architecture: The Trust Model (PKI)

SSL/TLS runs on **Public Key Infrastructure (PKI)**, built on **asymmetric encryption** — a mathematically linked key pair:

- **Public Key** — shared openly inside the certificate; used to *encrypt* data.
- **Private Key** — kept secret on the server; used to *decrypt* data.

To stop anyone from just fabricating a public key and claiming to be a legitimate site, PKI relies on a **Chain of Trust**:

| Layer | Role |
|---|---|
| **Root Certificate Authority (CA)** | Organizations like DigiCert, Let's Encrypt, GlobalSign. Their root certs are pre-installed in every OS/browser trust store. |
| **Intermediate CA** | Root CAs rarely sign end-user certificates directly (to protect their sensitive root key) — they sign an Intermediate CA to do it instead. |
| **Leaf / Server Certificate** | The specific certificate issued to your website (e.g. `www.example.com`), signed by the Intermediate CA. |

```mermaid
graph TD
    Root["Root CA<br/>(pre-installed in browser trust store)"] -->|signs| Inter["Intermediate CA"]
    Inter -->|signs| Leaf["Leaf / Server Certificate<br/>www.example.com"]

    style Root fill:#d4f4dd
    style Leaf fill:#cfe2ff
```

When a browser sees a server certificate, it walks this chain upward — Leaf → Intermediate → Root — and trusts the site only if that chain resolves to a trusted Root CA.

## 2. The Certificate Lifecycle (Issuance)

**Step 1 — Generate keys and CSR.** The server admin generates a Private Key and a Certificate Signing Request (CSR) containing the domain name, org details, and the new Public Key.

**Step 2 — Submit to the CA.** The CSR is submitted to a Certificate Authority.

**Step 3 — Validation.** The CA confirms domain ownership at one of three levels:

| Level | What's verified | Speed |
|---|---|---|
| **DV** — Domain Validation | Email to domain owner, or a file/DNS record placed on the server | Fastest, fully automated |
| **OV** — Organization Validation | The organization's existence, checked against government databases | Manual, slower |
| **EV** — Extended Validation | The strictest background checks | Slowest; historically showed a green address-bar padlock |

**Step 4 — Issuance and installation.** The CA signs the certificate (binding domain ↔ public key) and returns it; the admin installs it on the server alongside the private key.

```mermaid
graph LR
    A["1. Generate Private Key + CSR"] --> B["2. Submit CSR to CA"]
    B --> C{"3. Validate ownership<br/>DV / OV / EV"}
    C --> D["4. CA signs certificate"]
    D --> E["5. Install cert + private key on server"]
```

## 3. The TLS Handshake (Real-Time Flow)

This is the invisible, sub-second exchange that happens the moment you load an `https://` page.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server

    B->>S: 1. Client Hello (supported TLS versions + cipher suites)
    S->>B: 2. Server Hello (chosen version + cipher suite)
    S->>B: 3. Sends SSL Certificate (contains Public Key)
    B->>B: 4. Verify signature chain, expiry date, domain match
    B->>B: 5. Generate random "premaster secret"
    B->>S: 6. Send premaster secret, encrypted with Server's Public Key
    S->>S: 7. Decrypt premaster secret using Private Key
    Note over B,S: Both sides now share the same premaster secret
    B->>B: 8. Derive Symmetric Session Keys
    S->>S: 8. Derive Symmetric Session Keys
    B->>S: 9. Secure session — all data now encrypted with Session Keys
```

**Step-by-step in plain terms:**

1. **Client Hello** — browser announces which TLS versions and cipher suites it supports.
2. **Server Hello** — server picks the strongest mutually-supported version/cipher.
3. **Certificate Exchange** — server sends its certificate (with its Public Key).
4. **Authentication** — browser checks the cert against trusted Root CAs, confirms it hasn't expired, and confirms the domain matches.
5. **Key Exchange** — browser generates a random "premaster secret," encrypts it with the server's Public Key, and sends it over.
6. **Decryption** — only the server's Private Key can decrypt that secret, proving the server is who it claims to be.
7. **Session Key Generation** — both sides derive identical **Symmetric Session Keys** from the shared secret.
8. **Secure Connection** — the (slow) asymmetric keys are discarded; all further data (passwords, pages, cookies) is encrypted with the (fast) symmetric session keys.

Once this completes, the padlock icon appears in the browser.

---
⬅ [Back: HTTP Status Codes](./03-http-status-codes.md) &nbsp;|&nbsp; [Index](./README.md) &nbsp;|&nbsp; Next: [Project: Secure Cloud Deployment →](./05-project-cloud-devops.md)
