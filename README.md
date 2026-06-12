# Compose Scan

**Paste a docker-compose.yml. Find what can kill you in production.**

An [Aonami Labs](https://labs.aonamitech.com) open-source tool. Parses any docker-compose.yml and audits every service against a deterministic security rule set — producing per-service risk ratings, a 0–100 score, and inline copy-paste fixes. Runs entirely in your browser.

```
docker-compose.yml  →  service-by-service audit  →  score + copy-paste remediations
```

---

## What it checks

### Critical (score −35 each)
| Finding | Why it matters |
|---|---|
| `privileged: true` | Full host kernel access — container can mount filesystems, load kernel modules, escape trivially |
| `/var/run/docker.sock` mounted | Full Docker daemon control — any process can start containers, extract secrets, escape to host |
| `cap_add: ALL` | Functionally equivalent to privileged mode |

### High (score −18 each)
| Finding | Why it matters |
|---|---|
| `network_mode: host` | No network isolation — container sees all host traffic and can bind any port |
| `user: root` or `user: 0` | Root in container = easy path to host escape if any vuln exists |
| Dangerous capabilities: `SYS_ADMIN`, `SYS_PTRACE`, `SYS_MODULE`, `NET_ADMIN` | Near-root access; SYS_ADMIN alone enables most container escapes |
| Hardcoded secrets in `environment:` | Secrets committed to source control, visible in CI logs and `docker inspect` |

### Medium (score −9 each)
| Finding | Why it matters |
|---|---|
| Ports bound to `0.0.0.0` | Internal services reachable from external interfaces |
| Sensitive host paths mounted (`/etc`, `/boot`, `/sys`, `/proc`, `/root`, `/home`) | Exposes host credentials and configuration |

### Low (score −4 each)
| Finding | Why it matters |
|---|---|
| `read_only: true` not set | Writable filesystem allows malware persistence and runtime modification |
| `no-new-privileges` not set | setuid binaries inside the container can escalate privileges |

### Info (score −1 each)
| Finding | Why it matters |
|---|---|
| No `healthcheck` | Docker can't detect unhealthy containers; orchestrators can't route around them |
| No resource limits | Misbehaving container can OOM-kill the host |
| `cap_drop: ALL` not set | Default capabilities (~14) are granted unnecessarily |

---

## Three built-in samples

| Sample | Score | Key issues |
|---|---|---|
| **Hardened stack** | 100/100 | Non-root user, read-only FS, cap_drop:ALL, resource limits, healthchecks, localhost port binding |
| **Typical dev setup** | ~55/100 | Missing user, no resource limits, ports on 0.0.0.0, no healthchecks |
| **Insecure legacy app** | ~5/100 | `privileged: true`, docker.sock mounted, host networking, hardcoded secrets, root user |

---

## How to use

```bash
open compose-scan.html
# or
python3 -m http.server 8904  # http://localhost:8904/compose-scan.html
```

Paste the full contents of your `docker-compose.yml`. Results appear immediately.

---

## BYOK AI remediation plan (optional)

Add an API key (Anthropic, OpenAI, Google, or Groq) to generate a prioritized, step-by-step remediation plan — most critical fixes first, with exact YAML snippets. The AI receives finding titles and scores only — no actual config values or secrets.

---

## How the parser works

A line-by-line parser that identifies the `services:` block, extracts individual service blocks by indentation, and then runs targeted regex checks against each service block. It handles:
- Standard 2-space indented docker-compose YAML
- Tabs normalized to spaces
- Quoted and unquoted values
- Multi-service files of any size

It intentionally does not implement a full YAML parser — it scans for specific security-relevant patterns reliably rather than parsing every YAML feature.

---

## Scoring

Starts at 100 per service. Each finding deducts based on severity. The overall score is the average across all services. Grades: Secure (90+) · Low risk (80+) · Review needed (55+) · High risk (30+) · Critical (<30).

---

## Disclaimer

Compose Scan performs static analysis on the compose file as written. Runtime behavior, secret injection at deploy time, and orchestration platform policies (Kubernetes RBAC, Docker Swarm secrets) are not evaluated. Treat findings as a starting checklist, not a complete security posture assessment.

## License

MIT © Aonami Labs. See [LICENSE](LICENSE).
