<p align="center">
  <a href="https://www.managelm.com">
    <img src="https://www.managelm.com/assets/ManageLM.png" alt="ManageLM" height="60">
  </a>
</p>

<h3 align="center">Manage Linux & Windows servers with natural language</h3>

<p align="center">
  <a href="https://www.managelm.com">Website</a> &middot;
  <a href="https://app.managelm.com">Cloud Portal</a> &middot;
  <a href="https://app.managelm.com/doc/">Documentation</a> &middot;
  <a href="https://hub.docker.com/r/managelm/portal">Docker Hub</a> &middot;
  <a href="https://app.managelm.com/register">Sign Up Free</a>
</p>

<p align="center">
  <a href="https://www.managelm.com">
    <img src="https://raw.githubusercontent.com/managelm/managelm-agent/main/assets/portal.png" alt="ManageLM dashboard: fleet status, security issues, threats, vulnerabilities and compliance" width="760">
  </a>
</p>

---

ManageLM puts a lightweight agent on each of your Linux and Windows servers. You say what you need, in the portal, in Claude or in the tool you already use, and the agent does the work with the LLM you choose. Every command is checked against an allowlist before it runs.

```
> install nginx, enable it, and open port 443
✓ packages: Installed nginx 1.26.2
✓ services: nginx is active and enabled
✓ firewall: HTTPS (443/tcp) opened
```

### How it works

```
You ──────────────> ManageLM Portal <── WebSocket ── Agent on each server
(portal, Claude,    (sign-in, permissions,  (outbound   (your LLM, 33 skills,
 ChatGPT, VS Code,   routing, audit trail)   only)       command checks, sandbox)
 Slack, n8n…)
```

- **Your choice of LLM**: Ollama, LM Studio, vLLM or any OpenAI-compatible server, a cloud provider, or no LLM at all. With a local model, nothing your servers print leaves your network
- **No inbound ports**: agents only connect out, so there is no SSH or VPN to expose
- **Commands checked in code**: injection blocking, a command allowlist per skill, a guard against destructive arguments, and a kernel sandbox on Linux
- **33 built-in skills**: packages, services, firewall, web servers, databases, containers, certificates, Active Directory and more, plus your own

### More than tasks

| | |
|---|---|
| **Security** | Audits with remediation, vulnerability scans, checks for threats exploited in the wild, malware detection, 13 compliance frameworks |
| **Operations** | Monitoring, encrypted backups, scheduled tasks, inventory, cloud and hypervisor connectors |
| **Access** | Browser terminal and Windows desktop with passkey and session recording, SSH key and sudo mapping |
| **Certificates and secrets** | Internal CA and Let's Encrypt, credential rotation, PKCS#11 keystore |

### Get started

**Hosted**: [create a free account](https://app.managelm.com/register) (up to 10 servers), click **Add Agent**, and run the command it gives you on your server.

**Self-hosted**: run the [Docker image](https://hub.docker.com/r/managelm/portal) or the [Linux installer](https://github.com/managelm/managelm-server).

**From your AI client**: add the MCP server `https://app.managelm.com/mcp`, or one of the plugins below.

### Repositories

| Repository | Description |
|---|---|
| [**managelm-server**](https://github.com/managelm/managelm-server) | Self-hosted portal: installers and releases |
| [**managelm-agent**](https://github.com/managelm/managelm-agent) | The agent that runs on your Linux and Windows servers |
| [**claude-plugin**](https://github.com/managelm/claude-plugin) | Plugin for claude.ai, Cowork and Claude Code |
| [**chatgpt-plugin**](https://github.com/managelm/chatgpt-plugin) | Plugin for ChatGPT and Codex |
| [**vscode-extension**](https://github.com/managelm/vscode-extension) | `@managelm` in VS Code Copilot Chat |
| [**slack-plugin**](https://github.com/managelm/slack-plugin) | Alerts and `/managelm` commands in Slack |
| [**n8n-plugin**](https://github.com/managelm/n8n-plugin) | n8n community node with actions and event triggers |
| [**openclaw-plugin**](https://github.com/managelm/openclaw-plugin) | Plugin for OpenClaw |

Cursor, LM Studio and Goose connect over MCP too: see [all integrations](https://www.managelm.com/plugins.html).

### © 2026 RCDevs S.A.

- [Terms and Conditions](https://www.managelm.com/terms.html)
- [Privacy](https://www.managelm.com/legal/privacy.html)
