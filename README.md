# Web Security Lab

A practical lab for finding, exploiting, and fixing web vulnerabilities. The
target is OWASP Juice Shop (a deliberately broken web app), running in a
container on an old laptop repurposed as a Linux server. Each vulnerability
found is documented in a short report: how it was exploited, why it works, and
how it should be fixed in code.

## How it's set up
Juice Shop runs in Docker, bound to `127.0.0.1` so the vulnerable app is never
reachable from the network. Testing is done from a separate machine over SSH.

```bash
docker-compose up -d     # start the target
docker-compose down      # tear down
```

## Findings so far
| # | Vulnerability | Report |
|---|---------------|--------|
| 01 | SQL injection — login bypass | [report](reports/01-sql-injection-login.md) |
| 02 | Cross-site scripting — search field | [report](reports/02-xss-search.md) |

## Structure
```
docker-compose.yml   # the lab environment
reports/             # a write-up per vulnerability
exploits/            # proof-of-concept scripts, where one's worth writing
evidence/            # screenshots
```