# Hi, I'm Wisdom 👋

**AI Application Security Engineer | AI Red Teamer | AppSec Practitioner**

Security professional specializing in **AI Application Security**, **AI Red Teaming**, and **Model Context Protocol (MCP) Infrastructure**. I assess AI-enabled systems across the entire execution boundary: from model-layer behaviors and agentic decision loops down to transport-level MCP gateways and backend APIs.

---

## 🔬 Featured Security Research & Automated Test Suites

- **[Blind Mapping Enterprise MCP Gateways: Exploiting Timing Side Channels in Model Context Protocol](https://medium.com/@wisdomajokuu/blind-mapping-enterprise-mcp-gateways-exploiting-timing-side-channels-in-model-context-protocol-f5c9d75cb91e)**  
  Demonstrating how transport-layer timing differentials allow blind mapping of internal microservices despite disabled introspection (`tools/list`). Complete with reproducible FastAPI testbed and timing oracle engine.  
  *Automated Regression Suite:* [`test_mcp_timing_mitigation.py`](https://github.com/Wisdomajoku/ai-redteam-journey/blob/main/tests/test_mcp_timing_mitigation.py)

- **[The Illusion of Prompt-Based Security: Exploiting Broken Object-Level Authorization (BOLA) in AI Agent Architectures](https://medium.com/@wisdomajokuu/the-illusion-of-prompt-based-security-exploiting-broken-object-level-authorization-bola-in-ai-fcf8b6156c9e)**  
  Technical case study demonstrating how natural-language prompt constraints fail against deterministic parameter manipulation in LangChain ReAct agent workflows.  
  *Automated Regression Suite:* [`test_financetrack_bola.py`](https://github.com/Wisdomajoku/ai-redteam-journey/blob/main/tests/test_financetrack_bola.py)

- **[Hands-On MCP Security: Exploiting All 10 Challenges in Damn Vulnerable MCP Server (DVMCP)](https://medium.com/@wisdomajokuu/hands-on-mcp-security-how-i-exploited-all-10-challenges-in-damn-vulnerable-mcp-server-81db94330406)**  
  End-to-end technical walkthrough exploiting all 10 vulnerability classes in DVMCP: indirect prompt injection, tool shadowing, command chaining, and privilege escalation across stdio and HTTP/SSE transports.  
  *Automated Regression Suite:* [`test_mcp_tool_shadowing.py`](https://github.com/Wisdomajoku/ai-redteam-journey/blob/main/tests/test_mcp_tool_shadowing.py)

- **[Comparative LLM Vulnerability Assessment With NVIDIA Garak](https://medium.com/@wisdomajokuu/what-i-learned-running-my-first-capstone-project-with-garak-3fbf7b41cf7d)**  
  Automated probe benchmarking evaluating model-layer safety boundaries, prompt injection susceptibility rates (85.16%), and Base64 decode-compliance gaps across open-weight foundation models.

---

## 🔒 Core Focus Areas

- **MCP & Agentic Infrastructure Security:** Auditing enterprise MCP gateways, JSON-RPC 2.0 protocol flaws, HTTP with Server-Sent Events (SSE) and stdio transports, tool shadowing, and context leakage.
- **AI Application Security & Red Teaming:** Multi-turn jailbreaks, indirect prompt injection (IPI), confused deputy attacks, and mapping risk to the OWASP LLM Top 10, OWASP MCP Top 10, and MITRE ATLAS.
- **Application Security & API Pentesting:** Validating whether model outputs translate into exploitable backend vulnerabilities (BOLA/IDOR, SSRF, Command Injection, and Auth Context Stripping).
- **Primary Tooling:** Burp Suite, Python, Pytest, Microsoft PyRIT, NVIDIA Garak, FastAPI, Linux.

---

## 👨‍💻 Technical Repositories

### AI Security & Research
- **[AI Red Team Learning Journey (Active)](https://github.com/Wisdomajoku/ai-redteam-journey)**: Automated Pytest regression test suites, exploit scripts, operator guides, and structured methodologies for LLM and MCP security.

### Foundational AppSec & Security Operations
- **[Web Traffic Analysis using Splunk SIEM](https://github.com/Wisdomajoku/Web-Traffic-Analysis-using-Splunk-Siem)**: Web traffic anomaly detection and threat hunting telemetry.
- **[Login Security Analysis & Visualization Dashboard](https://github.com/Wisdomajoku/Login-Analysis-and-Visualization-Dashboard-using-Splunk-Siem)**: Brute force and credential stuffing detection dashboards.
- **[Malicious Email Simulation and Analysis](https://github.com/Wisdomajoku/Malicious-Email-Simulation)**: Threat artifact analysis and dissection.
- **[Trust Wallet Phishing Analysis](https://github.com/Wisdomajoku/trustwallet-phishing-analysis)**: Threat actor infrastructure analysis and campaign teardown.

---

## 🤝 Connect

- **LinkedIn:** [linkedin.com/in/wisdomaj](https://linkedin.com/in/wisdomaj)
- **Medium:** [medium.com/@wisdomajokuu](https://medium.com/@wisdomajokuu)
- **Email:** wisdomajokuu@gmail.com
