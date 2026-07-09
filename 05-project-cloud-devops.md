# Project: Secure, Load-Balanced Web App Deployment on AWS

A hands-on portfolio project that puts all four concepts — **ports, proxies, HTTP errors, and SSL/TLS** — into a single real deployment you can push to GitHub. It's sized to be doable in a weekend and substantial enough to talk through in an interview.

## What You're Building

A containerized app, deployed redundantly behind a load balancer with HTTPS termination, with monitoring that surfaces 4xx/5xx errors — the exact stack most production web services run on.

```mermaid
graph TB
    U[User Browser] -->|"HTTPS :443"| DNS["Route 53 DNS"]
    DNS --> ALB["AWS ALB<br/>Reverse Proxy + SSL Termination (ACM cert)"]
    ALB -->|"HTTP :80 internal"| SG["Security Group<br/>Inbound: 443, 80, 22 only"]
    SG --> EC2A["EC2 Instance A<br/>Docker: app on :8080"]
    SG --> EC2B["EC2 Instance B<br/>Docker: app on :8080"]
    EC2A --> RDS[("RDS PostgreSQL<br/>:5432")]
    EC2B --> RDS
    ALB -.access logs: 4xx/5xx.-> CW["CloudWatch Alarms"]

    style ALB fill:#fff3cd
    style SG fill:#f8d7da
    style CW fill:#cfe2ff
```

## Phase 1 — Containerize the App (Ports)

1. Write a `Dockerfile` for a simple API (Node/Express, Flask, or similar) that listens on port `8080`.
2. Run it locally and map the port to confirm it works:
   ```bash
   docker run -p 8080:8080 my-app
   curl http://localhost:8080/health
   ```
3. Push the image to a registry (Docker Hub or AWS ECR).

**Skills exercised:** container port mapping, `docker run -p`, verifying a listening port with `ss -tulpn` / `lsof -i :8080`.

## Phase 2 — Provision the Network (Ports + Security Groups)

Using Terraform (or the AWS console if you're starting out):

1. Create a VPC with public and private subnets.
2. Create a **Security Group** that only allows inbound traffic on:
   - `443` (HTTPS, from the internet)
   - `80` (HTTP, for the ACME/Let's Encrypt challenge or ALB health checks)
   - `22` (SSH, restricted to your IP only)
3. Launch two EC2 instances (or an ECS/EKS cluster) in private subnets — no direct internet exposure.

**Skills exercised:** well-known port ranges, inbound vs outbound rules, the principle of least-privilege networking.

## Phase 3 — Add the Reverse Proxy + Load Balancer (Proxies)

Choose one path:

- **Managed path (recommended for AWS):** Use an **Application Load Balancer (ALB)** as your reverse proxy — it load-balances across both EC2 instances and terminates SSL.
- **Manual/learning path:** Install **Nginx** on a small "edge" EC2 instance as a reverse proxy in front of your two app servers, mirroring the config from the [proxies doc](./02-proxies-forward-reverse.md).

Either way, document:
- How traffic is distributed across the two backend instances.
- What happens (test it!) if you stop one instance — confirm the LB routes around it.

**Skills exercised:** reverse proxy routing, load balancing, hiding backend IPs from the public internet.

## Phase 4 — Add SSL/TLS (Certificates)

- **Managed path:** Request a free certificate via **AWS Certificate Manager (ACM)**, validate the domain via DNS (Route 53), and attach it to the ALB listener on port `443`.
- **Manual path:** Use **Certbot** (Let's Encrypt) on your Nginx edge server:
  ```bash
  sudo apt install certbot python3-certbot-nginx
  sudo certbot --nginx -d yourdomain.com
  ```

Verify the chain of trust in your browser (padlock → certificate → issuer chain) and confirm it matches the [chain-of-trust diagram](./04-ssl-tls-certificates.md#1-architecture-the-trust-model-pki).

**Skills exercised:** DV certificate issuance, TLS termination at the proxy layer, HTTPS redirect from port 80 → 443.

## Phase 5 — Monitor & Troubleshoot HTTP Errors

1. Enable **ALB access logs** to S3 (or Nginx access logs if self-managed).
2. Set up a **CloudWatch Alarm** (or Prometheus + Grafana) that triggers when the 5xx rate crosses a threshold.
3. Deliberately break something and observe the result, matching it back to the [status codes doc](./03-http-status-codes.md):
   - Stop the app process → expect **502** from the proxy.
   - Add an artificial 40-second delay to an endpoint → expect **504** from the ALB/proxy timeout.
   - Send a malformed request body → expect **400** from the app.
4. Write a short `RUNBOOK.md` documenting: "If you see a 502, check X. If you see a 504, check Y."

**Skills exercised:** distinguishing client vs server faults from logs, alerting on error rates, incident-response documentation.

## Stretch Goals

- Swap EC2 for **Kubernetes (EKS)**: use a `Service` (`port`/`targetPort`) + an `Ingress` controller (Nginx Ingress or ALB Ingress Controller) for routing, and `cert-manager` for automated TLS renewal instead of ACM/Certbot.
- Add **rate limiting** at the ALB/Nginx layer and intentionally trigger a **429**.
- Convert all manual steps into a single `terraform apply`, so the whole stack is reproducible infrastructure-as-code.

## What to Put in the GitHub README

- The architecture diagram above (Mermaid renders natively on GitHub).
- A short "How I tested each failure mode" section — this is what stands out in interviews.
- Your Terraform/Nginx/Dockerfile source, so it's a working reference, not just a write-up.

---
⬅ [Back: SSL/TLS Certificates](./04-ssl-tls-certificates.md) &nbsp;|&nbsp; [Index](./README.md)
