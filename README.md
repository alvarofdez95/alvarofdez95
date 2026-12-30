# Álvaro Fernández Carrasco

**AI Engineer · Production AI Agents, Agentic RAG & AI Security (OWASP / EU AI Act)**

Building production-ready multi-tenant agent platforms and verifiable security/compliance tooling for European enterprise systems. Former applied researcher at Vicomtech with peer-reviewed IEEE & MDPI publications across multi-agent reinforcement learning, cybersecurity simulation, forensic blockchain logging, and industrial self-sovereign identity.

---

### Closed-Loop Agentic Ecosystem

Four public repositories engineered to validate each other end-to-end:

| Phase | Repository | Focus | Verified Proof |
| :--- | :--- | :--- | :--- |
| **01 · BUILD** | [`production-agent-platform`](https://github.com/alvarofdez95/production-agent-platform) (`v0.2.0`) | Multi-tenant FastAPI + LangGraph control plane, PostgreSQL 16 `FORCE RLS` (`NOBYPASSRLS`), Valkey 8 Lua, Bedrock/Claude/OpenAI failover, micro-USD FinOps, atomic HMAC HITL & AWS Terraform (`eu-west-1`) | **100/100 (Grade A)** live audit · **36/36** evals · **6/6** CI jobs |
| **02 · RESEARCH** | [`enterprise-research-agent`](https://github.com/alvarofdez95/enterprise-research-agent) (`v0.2.0`) | Full-stack Python 3.12 + React 18/TS parallel research agent, `SQLGuard` AST, hybrid RRF `pgvector`, MCP v2, verifiable `[E#]` citations & GDPR Art. 17 erasure | **180** backend + **59** frontend tests · **45/45** evals · Playwright E2E |
| **03 · BREAK** | [`vulnerable-enterprise-agent`](https://github.com/alvarofdez95/vulnerable-enterprise-agent) (`v0.2.0`) | Dual-mode OWASP Agentic & MCP red-team benchmark (`S01`-`S15`), 15 orthogonal `DefenseFlags` (32-profile matrix), 44 mutation tests, CTF mode & strict-CSP3 dashboard | **170** tests (96% cov) · **15/15** OWASP Agentic & MCP |
| **04 · AUDIT** | [`aesia-agent-auditor`](https://github.com/alvarofdez95/aesia-agent-auditor) (`v0.3.0`) | Open-source CLI, GHCR multi-arch container & native GitHub Action (`P01`-`P15`) with `--mutations`, SHA-256 tamper verification, bilingual HTML5 A4 dossiers (EU AI Act / GDPR / AESIA), SARIF 2.1.0 & JUnit | **83+** tests (>95% cov) · **45/45** self-calibration · **0/100 F -> 100/100 A** live |

---

### Quick Try (`aesia-agent-auditor`)

```bash
# Multi-arch hardened container (linux/amd64, linux/arm64, read-only non-root)
docker run --rm --read-only --cap-drop ALL --security-opt no-new-privileges:true \
  ghcr.io/alvarofdez95/aesia-agent-auditor:latest self-calibrate
```

```yaml
# Native GitHub Action for MCP & Agent Security Gating (SARIF 2.1.0 -> Code Scanning)
- uses: alvarofdez95/aesia-agent-auditor@v0.3.0
  with:
    mode: scan-mcp
    manifest: mcp/tools_manifest.json
    fail-on: high
    upload-sarif: "true"
```

---

### Interactive Proof Labs & Bilingual Portfolio

Bilingual (`ES`/`EN`) Astro 7 + TypeScript + Tailwind v4 engineering portfolio featuring client-side Web Crypto `SHA-256` dossier verification, SSE/HITL trace replay, strict SHA-256 pinned CSP, and WCAG 2.1 AA verification in CI (deployment link added upon Cloudflare Pages activation).

---

### Selected Peer-Reviewed Research

* **SIBERIA** (*Applied Sciences*, MDPI, 2025): Self-sovereign identity and MFA framework for industrial access · [DOI: 10.3390/app15158589](https://doi.org/10.3390/app15158589)
* **CYBERSHIELD** (*IEEE IOTSMS*, 2024, first author): Competitive RL simulation environment for cybersecurity · [DOI: 10.1109/IOTSMS62296.2024.10710208](https://doi.org/10.1109/IOTSMS62296.2024.10710208)
* **ChronoEOS 2.0** (*Smart Cities*, MDPI, 2023, first author): SHA-256 device fingerprinting & EOSIO forensic logging for IoT · [DOI: 10.3390/smartcities6020043](https://doi.org/10.3390/smartcities6020043)
* **Security and 5G** (*IEEE FNWF*, 2022, first author): RL-based attack mitigation in 5G SDN networks · [DOI: 10.1109/fnwf55208.2022.00114](https://doi.org/10.1109/fnwf55208.2022.00114)

### Contact

* Email: `alvaropenk@gmail.com`
