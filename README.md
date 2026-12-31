### Hi there, I'm Jaimin! 👋

#### Systems, Network Security & AI Infrastructure Engineer

I bring **6+ years of industry experience** troubleshooting enterprise firewalls, 5G RAN virtualization, and cloud networking—and now I focus on the **control plane** (authentication, DLP, audit logging, compute limits, and token quotas) that keeps AI systems secure and reliable in production.

- 🎓 **Education:** M.Sc. in Systems Science and Engineering, **University of Ottawa** (Dec 2026, GPA 3.8)
- 💼 **Experience:** Former **Fortinet**, **Mavenir**, and **Samsung** Engineer + **uOttawa** Cybersecurity GTA
- 📡 **Core Focus:** Cloud & Network Security · 5G vRAN / O-RAN · Linux & Networking · Kubernetes Resource Governance · AI Gateways & Observability
- 🎯 **Goal:** Seeking full-time **Tier-3 Escalation Support / TAC, Cloud & Network Security, AI Infrastructure Operations, or Systems Integration** roles in Canada (starting early 2027)
- 🛠️ **Approach:** Protocol-first troubleshooting (`tcpdump`, Wireshark, routing, TLS, HTTP logs) paired with IaC and lightweight automation (Terraform, Bash, Python, Docker)

---

### 📜 Certifications

- **Active:** AWS Certified AI Practitioner (`AIF-C01`) · Oracle Cloud Infrastructure (OCI) Associate · Cisco CCNA · AWS Certified Solutions Architect – Associate  · Prior Fortinet NSE 4 & NSE 7

---

### 🛠️ Technical Stack

| Domain | Skills & Tools |
| :--- | :--- |
| **Networking & Protocols** | TCP/IP, BGP, OSPF, MPLS, LDP, RSVP, VLAN, TLS/mTLS, IPsec/SSL VPN, HTTP/REST |
| **Security & AI Control Plane** | FortiGate NGFW, IAM / RBAC, Cognito (JWT), OAuth 2.1 & MCP/A2A (concepts), DLP & PII Redaction, Token Quotas & Rate Limiting, Amazon Bedrock Guardrails |
| **Cloud & Infrastructure** | AWS, Oracle Cloud (OCI), Azure, Docker, Kubernetes (`ResourceQuota`, `LimitRange`, Day-2 triage), Terraform, Git / GitHub Actions |
| **5G & Wireless Systems** | 5G NR (FR1/FR2), CU/DU & 5GC Integration, O-RAN Architecture, OA&M / FCAPS, FOA Support, Regression Testing, RAN Troubleshooting |
| **Automation & Formats** | Bash/Shell, Python (log parsing, regex, API testing, `boto3`), YAML, XML, JSON |
| **Observability & OS** | Linux (Ubuntu/CentOS), CloudWatch Logs, Prometheus, Wireshark / `tcpdump`, Cisco IOS, Jira |

---

### 🔭 Featured Projects

- **MindMesh — Air-Gapped Private AI Knowledge Workspace** *(uOttawa GNG 5902, Completed Dec 2026 | Code Private — Client-Owned)*
  - **Role:** Project Manager (4-person team) — Agile/Jira governance, client & advisor alignment, RBAC/access-control requirements, risk register, testing validation, and AWS (`ca-central-1`) dev/test environment management.
  - **Problem & Architecture:** Built for an Ottawa consultancy (**DFFRNT** — *replace with "an Ottawa strategy & design consultancy" if NDA/naming isn't confirmed*) managing ~1 TB of confidential client, HR, and financial files. Designed around a **3-tier project workspace** running fully offline via Docker Compose (FastAPI, PostgreSQL, Qdrant, Ollama, React) with zero outbound cloud traffic.
  - **Key Security & Control-Plane Wins:**
    - Enforced **deterministic pre-retrieval RBAC** (database permission tags injected into Qdrant before search) rather than relying on probabilistic LLM prompt rules.
    - Implemented **two-way file lifecycle & deletion cascades** so removing a file purges both disk storage and vector chunks (fixing orphaned-vector data leaks found in the inherited prototype).
    - Validated on a 200-question benchmark (**80.2% accuracy** vs. 50.8% Open WebUI / 50.5% AnythingLLM on the same local model), **95.6% complete citations**, **15.9s response time**, **93.8% abstention** on unanswerable queries, **268/268 security rule tests passed** (0 leaks), **42/42 revocation tests passed**, and an **85 SUS score**.


- **[Cloud-Watchdog](https://github.com/jaimindevops/Cloud-Watchdog)** — *Hybrid-Cloud Network Monitoring & Alerting*
  - **Stack:** Python, OCI, GitHub Actions, Docker
  - **What it does:** Runs automated network path diagnostics (`tracepath`) and pushes Slack alerts when TCP/SSL services fail.

- **AWS AI Gateway Control Plane** *(In Progress — add repo link once pushed)*
  - **Focus:** Auth (Cognito JWT groups + `403` enforcement), DynamoDB token budgets (`429`), Lambda regex DLP scrubbing, CloudWatch structured JSON logs + daily summaries, and Kubernetes `ResourceQuota` YAML (`64Gi` policy-as-code)[cite: 3].
---

### 💼 Professional Background

- **Graduate Teaching Assistant (Cybersecurity & Systems) @ University of Ottawa** — Guided labs on network security fundamentals, firewall policies, threat modeling, and incident response workflows.
- **RAN Virtualization OA&M Engineer @ Samsung** — Supported virtualized 5G RAN deployments for Verizon; automated log analysis (Python/Bash) and debugged transport-layer packet drops.
- **RAN System Engineer @ Mavenir** — Integrated cloud-native CU/DU workloads with AWS; resolved MTU, signaling, and transport routing issues (Cisco/Arista).
- **Technical Support Engineer @ Fortinet** — Handled enterprise network security, VPN, and high-availability escalations (*align exact tier label — L2 / TSE-1 / Advanced Services — with your LinkedIn and resume*).

---

### 📬 Connect

- **Location:** Ottawa, ON, Canada (open to hybrid/remote roles across Canada)
- **LinkedIn:** https://www.linkedin.com/in/jaimin-sharma/
