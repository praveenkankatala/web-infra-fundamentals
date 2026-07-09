# HTTP Status Codes — 4xx vs 5xx

Every HTTP response carries a status code. When something goes wrong, it falls into one of two buckets:

- **4xx — "It's not me, it's you."** The server understood the request but the client did something wrong.
- **5xx — "It's not you, it's me."** The request was fine; the server failed to handle it.

## 1. The End-to-End Request Path

Knowing *where* an error is generated tells you *who* to blame and *where* to look in the logs.

```mermaid
graph LR
    A[Client: Browser / App / Postman] --> B["CDN / Load Balancer<br/>(Cloudflare, AWS ALB)"]
    B --> C["Reverse Proxy<br/>(Nginx)"]
    C --> D["App Backend<br/>(Node.js / Python / Java)"]
    D --> E[(Database)]

    D -.4xx or 5xx.-> C
    C -.response.-> B
    B -.response.-> A

    style B fill:#fff3cd
    style C fill:#fff3cd
    style D fill:#f8d7da
```

- A **4xx** almost always originates because of what the *client sent* (bad payload, missing auth, wrong URL).
- A **5xx** originates somewhere along the *server-side chain* — the proxy, the load balancer, or the app itself.

## 2. 4xx Client Errors

| Code | Meaning | Real-World Example |
|---|---|---|
| **400** Bad Request | The server can't parse what you sent — broken syntax | A signup form sends a date as `DD/MM/YYYY` when the backend expects `YYYY-MM-DD`; the server can't parse it and rejects the request. |
| **401** Unauthorized | You need to log in — the server doesn't know who you are | Your session token expired, so viewing your bank statement gets denied until you re-authenticate. |
| **403** Forbidden | The server knows who you are, but you're not allowed here | A regular employee, while logged in, tries to open `/admin-payroll` — recognized, but denied. |
| **404** Not Found | The resource doesn't exist | A mistyped URL (`/abt-us` instead of `/about-us`), or a product page still linked after the product was deleted from the DB. |
| **429** Too Many Requests | Rate limiting — you're sending too many requests | A bot hammers a ticket page 500 times/second during a high-demand drop; the server cuts it off to protect itself. |

## 3. 5xx Server Errors

| Code | Meaning | Real-World Example |
|---|---|---|
| **500** Internal Server Error | The catch-all "something broke" — backend code crashed | Clicking "Buy Now" triggers a payment-processing bug (e.g. a null-reference error); the backend crashes and returns 500. |
| **502** Bad Gateway | An upstream server gave an invalid response to a proxy | Nginx forwards a request, but the Node.js app behind it has crashed or is offline — Nginx gets nothing back and returns 502. |
| **503** Service Unavailable | The server is overloaded or down for maintenance | A massive traffic spike during a sneaker drop pushes CPU to 100%; the server temporarily refuses new connections. |
| **504** Gateway Timeout | The proxy waited too long for a backend response | A 10-year financial report takes 45 seconds to generate, but Cloudflare's proxy timeout is capped at 30 seconds — it gives up and returns 504. |

## 4. Where Each Error Tends to Originate

```mermaid
graph TD
    A[Client sends request] --> B{Reaches CDN/LB?}
    B -->|Blocked / rate-limited| E1["429 at the edge"]
    B -->|Passed through| C{Reaches Reverse Proxy?}
    C -->|Backend down/unresponsive| E2["502 / 504 at the proxy"]
    C -->|Passed through| D{Reaches App Backend?}
    D -->|Bad input from client| E3["400 / 401 / 403 / 404 from the app"]
    D -->|Code crash / DB failure| E4["500 from the app"]
    D -->|Overloaded| E5["503 from the app or LB"]
```

## 5. Summary Table

| Category | Who's to blame | Common cause | Quick fix |
|---|---|---|---|
| **4xx** | The Client | Typo in URL, missing/expired login token, malformed data | Fix the request payload, log back in, double-check the URL |
| **5xx** | The Server | Code bugs, database crashes, server overload, upstream timeouts | Check server/proxy logs, restart the service, scale up capacity |

---
⬅ [Back: Forward & Reverse Proxies](./02-proxies-forward-reverse.md) &nbsp;|&nbsp; [Index](./README.md) &nbsp;|&nbsp; Next: [SSL/TLS Certificates →](./04-ssl-tls-certificates.md)
