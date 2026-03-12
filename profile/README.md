# OpenClaw.Direct — Fully Managed AI Assistant Hosting

**Deploy your own AI assistant in under 5 minutes. No servers, no DevOps, no hassle.**

OpenClaw.Direct is a managed cloud hosting platform for [OpenClaw](https://github.com/open-claw/open-claw), the open-source AI assistant. We handle infrastructure, updates, monitoring, and integrations — so you can focus on using AI, not managing it.

[Get Started](https://openclaw.direct) · [Pricing](https://openclaw.direct/pricing) · [MCP Integration](https://openclaw.direct/mcp) · [Blog](https://openclaw.direct/blog)

---

## Table of Contents

- [What is OpenClaw.Direct?](#what-is-openclawdirect)
- [Key Features](#key-features)
- [Who Is It For?](#who-is-it-for)
- [How It Works](#how-it-works)
- [MCP Integration](#mcp-integration)
- [Pricing Plans](#pricing-plans)
- [Security](#security)
- [Getting Started](#getting-started)
- [FAQ](#faq)
- [Support & Community](#support--community)

---

## What is OpenClaw.Direct?

OpenClaw is a powerful open-source AI assistant — but self-hosting requires provisioning servers, configuring integrations, managing updates, and monitoring uptime. **OpenClaw.Direct eliminates all of that.**

Each user gets a **dedicated, isolated cloud instance** running on Kubernetes infrastructure with:

- Automatic zero-downtime updates
- 24/7 uptime monitoring
- Pre-configured messaging integrations
- A web dashboard for full control

No shared resources. No noisy neighbors. Your own AI assistant, running in the cloud, always on.

---

## Key Features

### Managed Infrastructure
- **Dedicated cloud instances** — isolated Kubernetes pods, not shared hosting
- **Automatic updates** — OpenClaw releases applied with zero downtime
- **24/7 monitoring** — health checks, alerting, and automatic recovery
- **Multiple tiers** — 2GB to 8GB RAM to match your workload

### Messaging App Integration
- **Telegram** — connect your bot and chat with your AI assistant from any device
- **More platforms coming** — WhatsApp, Discord, Slack, and Signal support in development
- **No new apps to install** — use the messaging tools your team already knows

### Bring Your Own API Key (BYOK)
- **Use your own Anthropic API key** — full transparency, no markup on AI usage
- **Support for multiple AI providers** — Anthropic (Claude), OpenAI, and more
- **Encrypted at rest and in transit** — keys are never stored on our servers unencrypted
- **You control your AI spend** — pay hosting to us, API usage directly to the provider

### MCP (Model Context Protocol) Support
- **Manage your fleet from AI editors** — Claude Code, Claude Desktop, Cursor, Windsurf, ChatGPT
- **11 built-in tools** — provision, monitor, configure, suspend, and terminate instances
- **OAuth 2.0 authentication** — secure, standards-based access
- **Never leave your IDE** — full instance management without switching to a browser

### Web Dashboard
- **Instance provisioning wizard** — 4-step guided setup
- **Real-time status tracking** — pending, provisioning, active, suspended
- **Usage analytics** — per-token cost reporting and billing history
- **API key management** — add, rotate, and remove keys securely
- **Channel configuration** — connect and manage messaging integrations

---

## Who Is It For?

OpenClaw.Direct is built for anyone who wants a dedicated AI assistant without the infrastructure overhead:

- **Startup founders** — automate support, workflows, and content creation
- **Marketing teams** — schedule social media posts, generate content, manage campaigns
- **Consultants & freelancers** — delegate research, drafting, and data analysis
- **Real estate agents** — automate lead follow-ups and listing descriptions
- **Developers** — get a managed alternative to self-hosting with full MCP control
- **Small businesses** — add AI capabilities without hiring a DevOps team

---

## How It Works

1. **Sign up** at [openclaw.direct](https://openclaw.direct) and choose a plan
2. **Add your API key** — bring your own Anthropic or OpenAI key
3. **Connect a messaging app** — link your Telegram bot in one click
4. **Start chatting** — your AI assistant is live and ready

The entire process takes under 5 minutes. No terminal commands. No configuration files. No Docker.

---

## MCP Integration

Control your OpenClaw.Direct instances directly from AI-powered editors and tools using the [Model Context Protocol](https://modelcontextprotocol.io).

**Supported clients:**
- Claude Code
- Claude Desktop
- ChatGPT
- Cursor
- Windsurf

**Available tools:**

| Tool | Description |
|------|-------------|
| List instances | View all your AI assistant instances |
| Provision instance | Create a new instance with a chosen tier |
| Monitor health | Check instance status and uptime |
| View usage | See token consumption and costs |
| Configure settings | Update instance configuration |
| Suspend/Resume | Pause and restart instances |
| Terminate | Shut down instances permanently |
| View subscriptions | Check billing and plan details |

**Quick setup:**
```
MCP Endpoint: https://openclaw.direct/mcp
Authentication: OAuth 2.0
```

Full setup instructions: [openclaw.direct/mcp](https://openclaw.direct/mcp)

---

## Pricing Plans

All plans include automatic updates, 24/7 monitoring, and a web dashboard. Cancel anytime.

| | **Basic** | **Advanced** | **Turbo** |
|---|---|---|---|
| **Monthly** | $19/mo | $29/mo | $59/mo |
| **Annual** | $219/yr | $339/yr | $699/yr |
| **RAM** | 2 GB | 4 GB | 8 GB |
| **AI Models** | 1 (Claude) | Unlimited | Unlimited |
| **Messaging Channels** | 3 | All | All |
| **Support** | Community | Priority | Dedicated |
| **Bonus Credits** | $15 | $20 | $50 |

All plans use **Bring Your Own API Key** — you pay the AI provider directly for usage. No hidden fees, no markup.

[View full pricing details](https://openclaw.direct/pricing)

---

## Security

- **Isolated instances** — each tenant runs in its own Kubernetes pod
- **Encrypted API keys** — AES-256 encryption at rest, TLS in transit
- **OAuth 2.0** — standards-based authentication for MCP and API access
- **Passkey support** — WebAuthn-based passwordless login
- **No key storage on our servers** — API keys are encrypted and never exposed
- **Soft-delete architecture** — full audit trail for compliance

---

## Getting Started

### Option 1: Web Dashboard
1. Visit [openclaw.direct](https://openclaw.direct)
2. Create an account (email or passkey)
3. Follow the 4-step instance creation wizard
4. Connect your messaging app and start chatting

### Option 2: MCP (for developers)
1. Create an account at [openclaw.direct](https://openclaw.direct)
2. Add the MCP endpoint to your AI editor: `https://openclaw.direct/mcp`
3. Authenticate via OAuth
4. Use MCP tools to provision and manage instances from your IDE

---

## FAQ

**Do I need technical skills to use OpenClaw.Direct?**
No. The platform is designed for non-technical users. Setup takes under 5 minutes through a guided wizard.

**What AI models are supported?**
Claude (Anthropic) is supported on all plans. Advanced and Turbo plans support unlimited models including OpenAI.

**Can I cancel anytime?**
Yes. No long-term contracts. Cancel your subscription at any time from the dashboard.

**How is this different from self-hosting OpenClaw?**
Self-hosting requires server management, manual updates, and infrastructure monitoring. OpenClaw.Direct handles all of that for you with dedicated, isolated cloud instances.

**Is my data secure?**
Yes. Each instance is isolated. API keys are encrypted. All connections use TLS. We never access your conversations.

**What messaging apps are supported?**
Telegram is fully supported today. WhatsApp, Discord, Slack, and Signal are in development.

---

## Support & Community

- **Email**: [hello@openclaw.direct](mailto:hello@openclaw.direct)
- **Help**: [help@openclaw.direct](mailto:help@openclaw.direct)
- **Twitter/X**: [@openclaw_direct](https://x.com/openclaw_direct)
- **Blog**: [openclaw.direct/blog](https://openclaw.direct/blog)

---

## Available in 14 Languages

OpenClaw.Direct is localized in Arabic, Bengali, German, English, Spanish, French, Hindi, Indonesian, Japanese, Portuguese, Ukrainian, Urdu, Vietnamese, and Traditional Chinese.

---

<p align="center">
  <a href="https://openclaw.direct">openclaw.direct</a> · <a href="https://openclaw.direct/pricing">Pricing</a> · <a href="https://openclaw.direct/mcp">MCP</a> · <a href="https://openclaw.direct/blog">Blog</a>
</p>

<p align="center">
  Copyright &copy; 2025-2026 OpenClaw.Direct. All rights reserved.
</p>
