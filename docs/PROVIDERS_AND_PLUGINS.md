# Providers, Model Metering & MCP Plugins (`PROVIDERS_AND_PLUGINS.md`)

> **Scope**: Complete specification of the 16 AI providers (6 CLI runners, 5 direct API key providers, 5 local model servers), structured output & connectivity contracts, token/cost metering, and 30+ built-in MCP plugin integrations observed in `/usr/bin/openhq` (`core/src/tools/*`, `core/src/keys/*`, `core/src/services/plugins/*`).

---

## 1. The 16-Provider Matrix

### 1.1 CLI / Subscription Runners (6)

| ID | Provider | Observed CLI Flags / Config / Env | Auth Mechanism |
| :--- | :--- | :--- | :--- |
| `claude` | **Claude Code** (Anthropic) | `-p --input-format stream-json --output-format stream-json --verbose --strict-mcp-config --no-session-persistence`, `ANTHROPIC_DEFAULT_*_MODEL`, `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | Browser OAuth / Claude subscription |
| `codex` | **Codex** (OpenAI) | `wire_api="responses"`, `features.network_proxy=`, `permissions.crew=`, `model_reasoning_effort=`, `CODEX_NETWORK_ALLOW_LOCAL_BINDING` | ChatGPT plan browser OAuth |
| `agy` | **Antigravity CLI / Gemini** (Google) | Google Antigravity CLI (`agy`) | Google account browser OAuth |
| `grok` | **Grok** (xAI) | `--oauth`, `.grok/config.toml`, `__grok_user_cmd <&5`, models `grok-4.7`, `grok-4.6`, `grok-4.3` | SuperGrok / X Premium+ browser OAuth |
| `muse` | **Muse Code** (Meta) | `MUSE_NO_AUTO_UPDATE=1`, `--version --json` | Meta browser OAuth |
| `opencode` | **OpenCode** | `OPENCODE_DISABLE_*`, bundled/downloaded `opencode-linux-x64` (`v2.6.7`) | Free models / user-configured accounts |

### 1.2 Direct API Key Providers (5)

| ID | Provider | Base Endpoint | Key Prefix / Header | Usage Dashboard |
| :--- | :--- | :--- | :--- | :--- |
| `claude-key` | **Anthropic API** | `https://api.anthropic.com` | `sk-ant-`, `anthropic-version: 2023-06-01` | `platform.claude.com/settings/usage` |
| `openai-key` | **OpenAI API** | `https://api.openai.com` | `sk-` (`orgId` optional) | `platform.openai.com/usage` |
| `gemini-key` | **Google AI Studio** | `https://generativelanguage.googleapis.com/v1beta/models` | `AIza` | `aistudio.google.com/usage` |
| `xai-key` | **xAI API** | `https://api.x.ai` | `xai-` | `console.x.ai` |
| `own-key` | **Custom OpenAI-Compatible** | User-provided (e.g., `https://openrouter.ai/`) | Custom key + custom input/output $/1M pricing | Provider-specific |

### 1.3 Local Model Servers (5)

| ID | Server | Default URL | Observed Configuration / Presets |
| :--- | :--- | :--- | :--- |
| `ollama` | **Ollama** | `http://localhost:11434` | `num_ctx`, `/v1/models`; presets: `qwen3.5:4b`, `qwen3.5:9b`, `qwen3-coder:30b` |
| `lm-studio` | **LM Studio** | `http://localhost:1234` | OpenAI-compatible local server |
| `jan` | **Jan** | Localhost port | OpenAI-compatible local server |
| `llama-cpp` | **`llama.cpp`** | Localhost port | `default_generation_settings`, `n_ctx` |
| `other-local` | **Custom Local / vLLM** | User-provided `http://127.0.0.1:...` | `/models`, `max_model_len`, `context_window`, `max_context_length` |

---

## 2. Provider Verification & Structured Output Contracts

1. **Connectivity Probe** (observed verbatim):
   > `"You only confirm that you can be reached. Use no tools. Answer with ok set to true."`
2. **Structured JSON-Schema Final Output** (observed verbatim):
   > `"When you are done, your last message must be only a JSON object, without any text around it, that fits this JSON Schema:"`
3. **Reasoning & Model Metadata**:
   - Supports reasoning effort tiers (`medium`, `xhigh`, `ultra`) and `context_window` / `max_context_length` discovery via `/models`, `/v1/models`, `/v1beta/models`.
   - Normalized run telemetry events observed: `run.model.configured`, `run.usage`, `run.terminal.completed`, `run.terminal.details`, `task.lifecycle.proposed`, `task.lifecycle.status`, `tool.result`, `total_cost_usd`, `session_id`.

---

## 3. Token Metering, Cost Ledger & Budget Controls

- **Per-Step Ledger (`usage` table)**: Records `(project_id, task, role, tool, session, input, cached, output, step, model, ran, cost, at)`.
- **Monthly Rollup (`paid` table)**: Aggregates `(tool, month, model, what, price, amount, usd)`.
- **User Controls**:
  - `set_limit` / `add_to_limit` — per-tool spend cap.
  - `set_budget` — per-project token/cost cap.
  - `set_thrift` — economy mode (prefers smaller/cheaper models for routine tasks).

---

## 4. Built-In MCP Plugin Catalog (30+ Observed Integrations)

Plugins are configured via `.mcp.json` / `mcp_config.json` and gated by a per-plugin write-permission toggle (`set_plugin: { id, writes }`).

| Category | Observed Services & Endpoints |
| :--- | :--- |
| **Developer & Cloud** | **GitHub** (`api.githubcopilot.com/mcp/`, PAT), **Cloudflare** (`mcp.cloudflare.com/mcp`), **Netlify** (`netlify-mcp.netlify.app/mcp`), **Supabase** (`mcp.supabase.com/mcp`), **Neon** (`mcp.neon.tech/mcp`), **Sentry** (`mcp.sentry.dev/mcp`), **PostHog** (`mcp.posthog.com/mcp`), **Hugging Face** (`huggingface.co/mcp`), **Context7** (`mcp.context7.com/mcp`), **DeepWiki** (`mcp.deepwiki.com/mcp`), **Postgres** |
| **Project & Docs** | **Atlassian / Jira** (`mcp.atlassian.com/v1/mcp`), **Linear** (`mcp.linear.app/mcp`), **Notion** (`mcp.notion.com/mcp`), **Airtable** (`mcp.airtable.com/mcp`), **Monday** (`mcp.monday.com/mcp`), **Todoist** (`ai.todoist.net/mcp`), **Dropbox** (`mcp.dropbox.com/mcp`), **Google Drive** (`drivemcp.googleapis.com/mcp/v1`) |
| **Design & Web** | **Canva** (`mcp.canva.com/mcp`), **Miro** (`mcp.miro.com/`), **Gamma** (`mcp.gamma.app/mcp`), **Webflow** (`mcp.webflow.com/mcp`), **Wix** (`mcp.wix.com/mcp`) |
| **Comms & Marketing** | **Gmail** (`gmailmcp.googleapis.com/mcp/v1`), **Slack** (`mcp.slack.com/mcp`), **Intercom** (`mcp.intercom.com/mcp`), **Resend** (`mcp.resend.com/mcp`), **MailerLite** (`mcp.mailerlite.com/mcp`), **Buffer** (`mcp.buffer.com/mcp`), **Calendly** (`mcp.calendly.com`), **Facebook/Meta** (`graph.facebook.com/v27.0`), **Telegram** (`api.telegram.org`) |
| **Payments & Automation** | **Stripe** (`mcp.stripe.com`), **PayPal** (`mcp.paypal.com/mcp`), **Square** (`mcp.squareup.com/mcp`), **Zapier** (`mcp.zapier.com/api/v1/connect`) |

---

## 5. Clean-Room Design for ZysQ

- **MVP (v0.1)**: Implement a clean `ProviderAdapter` trait supporting **Ollama**, **Anthropic API**, **OpenAI API**, **Gemini API**, **Custom OpenAI-compatible**, and **Claude Code / OpenCode CLI** runners.
- **v0.2+**: Add **Codex**, **Gemini CLI**, **Grok**, and generic `.mcp.json` stdio/HTTP MCP server management (without hardcoding proprietary OAuth client IDs).
