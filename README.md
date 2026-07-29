# Ledger API Security Hardening

## Overview

This repository contains my solution for the **Dodo Payments Security & DevOps Engineer Assignment**.

The objective of this assignment was to identify and remediate security issues in a containerized Python application running on Kubernetes while maintaining application functionality.

---

## Security Improvements

### Kubernetes

- Removed hardcoded credentials from the Deployment manifest.
- Stored sensitive data using Kubernetes Secrets.
- Added CPU and memory resource requests and limits.
- Configured liveness and readiness probes.
- Disabled privilege escalation.
- Dropped all Linux capabilities.
- Configured the application to run as a non-root user.

### Docker

- Created a dedicated non-root user (`appuser`).
- Configured the container to run as the non-root user.
- Used `COPY --chown` to assign correct ownership to application files.

### Application

- Replaced unsafe `yaml.load()` with `yaml.safe_load()`.
- Implemented protection against Server-Side Request Forgery (SSRF) by:
  - Allowing only HTTPS URLs.
  - Blocking private, loopback, link-local, and reserved IP addresses.
  - Validating user-supplied URLs before sending requests.

---

## Vulnerabilities Fixed

| Vulnerability | Risk | Fix |
|---------------|------|-----|
| Hardcoded Secrets | Sensitive credentials exposed | Moved credentials to Kubernetes Secrets |
| Running as Root | Container compromise | Configured application to run as a non-root user |
| Privilege Escalation | Privilege abuse | Disabled privilege escalation |
| Excess Linux Capabilities | Increased attack surface | Dropped all Linux capabilities |
| Missing Resource Limits | Resource exhaustion | Added CPU and memory requests/limits |
| Missing Health Checks | Reduced availability | Added readiness and liveness probes |
| Unsafe YAML Deserialization | Arbitrary object deserialization | Replaced `yaml.load()` with `yaml.safe_load()` |
| Server-Side Request Forgery (SSRF) | Unauthorized outbound requests | Added URL validation and blocked internal IPs |

---

## Building the Application

```bash
docker build -t ledger-api:latest -f app/Dockerfile app
```

## Loading the Image into Kind

```bash
kind load docker-image ledger-api:latest --name dodo
```

## Deploying to Kubernetes

```bash
kubectl apply -f deploy/
```

## Verifying the Deployment

```bash
kubectl get pods -n payments
```

Expected output:

```text
NAME                          READY   STATUS
ledger-api-xxxxxxxxxx-xxxxx   1/1     Running
ledger-api-xxxxxxxxxx-xxxxx   1/1     Running
ledger-api-xxxxxxxxxx-xxxxx   1/1     Running
```

---

## Validation

The following functionality was verified after applying the security improvements:

- Application deployed successfully to Kubernetes.
- All pods reached the **Running** state.
- `/health` endpoint returned a successful response.
- YAML import continued to function using `yaml.safe_load()`.
- Valid HTTPS requests through the `/fetch` endpoint succeeded.
- Requests to internal or non-HTTPS destinations were blocked by the SSRF protection.

---

## Technologies Used

- Docker
- Kubernetes (Kind)
- Python
- Flask
- Git

---

## Author

**Koustubha K M**
