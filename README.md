# AI Operations for Zabbix 8.0

**A custom AI module for Zabbix 8.0 LTS that explains problems, scores host risk and answers questions about your monitoring data in plain English, right inside the Zabbix UI. Read-only by design.**

![Zabbix](https://img.shields.io/badge/Zabbix-8.0%20LTS-d40000) ![Version](https://img.shields.io/badge/version-1.3.1-blue) ![Mode](https://img.shields.io/badge/access-read--only-green) ![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB)

---

## What it is

Zabbix 8.0 LTS is a full observability platform: metrics, logs and traces through native OpenTelemetry, APM, and an **official Zabbix MCP server** that lets AI models read Zabbix data in a controlled way.

**AI Operations** is a custom application built on top of that MCP server. It adds a new **AI Operations** menu to Zabbix with four pages:

| Page | What it does |
| --- | --- |
| **AI Insights** | KPI tiles, host risk distribution, a problems trend (6 h / 24 h / 7 days), the top 10 hosts by risk score with CPU and memory, and an AI root-cause summary with recommended actions |
| **Problem Explainer** | Filter active problems by severity, host group, host, acknowledgement and time. One click on **Explain** collects the evidence from Zabbix and returns a plain-language explanation: summary, likely root cause, 3–5 recommended checks, related problems and impact for the shift lead. **Copy for ticket** copies it all for a handover or ITSM ticket |
| **Assistant** | A chat inside Zabbix. Ask "Which problems are not acknowledged yet?" or "List hosts that are not available" and get answers from live Zabbix data, with quick prompts, conversation history, Copy and Export |
| **Integration status** | Health of the AI backend, the model chain, the MCP server, the token user, the Zabbix version and the read-only tools offered to the AI |

## How it works

```
Engineer browser ──(Zabbix login + CSRF)──> Zabbix frontend + AI Operations module (PHP)
                 ──(127.0.0.1:8090 + shared secret)──> AI backend (zabbix-ai-backend, Python)
                 ──(127.0.0.1:8443, read-only token)──> Official Zabbix MCP server ──> Zabbix API
                 ──(HTTPS :443)──> AI model providers (Groq → Gemini → OpenRouter)
```

- **The browser only talks to Zabbix.** API keys, the token and the shared secret stay on the server.
- **The backend listens on 127.0.0.1 only.**
- **Automatic model fallback.** If one provider is rate limited or down, the next one in the chain answers.
- **Evidence first.** Problem data, item values, recurrence and the risk score are collected from Zabbix by code; the AI only writes the explanation.

### Risk score (0–100)

A fixed, transparent formula. The AI explains the score; it does not invent it.

- Highest active problem severity: Disaster 75, High 55, Average 35, Warning 20, Information 5
- +5 for each extra problem (at most +15)
- CPU and memory each: +15 at 90% or more, +10 at 80% or more, +5 at 70% or more
- Levels: **Critical** 75+, **High** 50+, **Moderate** 25+, otherwise **Low**

## Security

- **Read-only.** The AI uses a dedicated user (`mcp-readonly`) with a role that allows only `*.get` API methods. The MCP server exposes only seven `*_get` tools. Nothing is ever written to Zabbix.
- **Secrets on the server only**, in `/etc/zabbix-ai/backend.env` (mode 600). This repository contains only `backend.env.example`, with empty values.
- **Rate limit** per user (10 questions per 5 minutes by default).
- **Logs contain no secrets and no answers.**
- **Lab use with free AI tiers:** free model tiers may use your prompts. Use them with lab data only, never with client or production data.
- **Known limitation:** every user sees what the `mcp-readonly` token can see. Zabbix per-user permissions are not applied to AI answers yet.

## Screenshots

> Update the file names below to match the screenshots in this repository.

| AI Insights | Problem Explainer |
| --- | --- |
| ![AI Insights](screenshots/ai-insights.png) | ![Problem Explainer](screenshots/problem-explainer.png) |

| Assistant | Integration status |
| --- | --- |
| ![Assistant](screenshots/assistant.png) | ![Integration status](screenshots/integration-status.png) |

## What's in the zip

| File | Purpose | Installed to |
| --- | --- | --- |
| `backend.py`, `insights.py`, `explainer.py`, `zabbix_ai_chat.py` | AI backend service | `/opt/zabbix-ai/` |
| `zabbix-ai-backend.service` | systemd unit | `/etc/systemd/system/` |
| `module/AIOperations/` | Zabbix frontend module (PHP, JS, CSS) | `<Zabbix frontend>/modules/AIOperations/` |
| `deploy_aiops.sh` | One-step installer; safe to run again for upgrades | Run from the extracted folder |
| `backend.env.example` | Settings template (no secrets) | Copy to `/etc/zabbix-ai/backend.env` |
| `requirements.txt` | Python packages | Installed into the venv |
| `qa_backend_live.py`, `qa_live.py` | Live QA scripts | Run on the server |
| `test_backend.py`, `test_zabbix_ai_chat.py`, `fake_services.py` | Offline tests (no internet needed) | Run anywhere |
| `DEPLOY_AIOPS.md` | Full deployment guide, troubleshooting and rollback | Read first |
| `QA_REPORT.md` | QA rounds and fixed defects | Reference |

---

## Requirements

| Item | Requirement |
| --- | --- |
| Zabbix | 8.0 LTS (tested on 8.0.0), server and frontend on the same host |
| OS | RHEL 9 family (Rocky, Alma, RHEL); the installer uses `rpm` and `dnf` |
| Web server | Apache + PHP-FPM (the Zabbix default) |
| Python | 3.11 or newer (3.12 recommended) |
| MCP server | Official `zabbix-mcp-server` package from the Zabbix 8.0 repository |
| Network | Outbound HTTPS (443) from the Zabbix server to the AI providers |
| Access | root on the Zabbix server, and a Zabbix Super admin account |
| AI keys | At least one Groq API key (free); Gemini and OpenRouter keys are optional fallbacks |

Allow about 1.5 hours for a first install.

---

## Installation: what to do after downloading the zip

### Step 1: Copy the zip to the Zabbix server

From your laptop (PowerShell or a terminal):

```bash
scp ZabbixAIOps-v1.3.1.zip root@<zabbix-server>:/root/
```

### Step 2: Install and configure the Zabbix MCP server

```bash
dnf install zabbix-mcp-server
```

Edit `/etc/zabbix/zabbix_mcp_server.conf` and set these lines. Order matters: the catch-all `DenyToolRegexp=.*` must be last.

```ini
ListenPort=8443
FrontendURL=http://127.0.0.1/zabbix/api_jsonrpc.php
AllowedIP=127.0.0.1,::1
DenyTool=item_get
DenyTool=lld_get
DenyTool=interface_get
DenyTool=macro_get
DenyTool=history_get
AllowToolRegexp=^(hostgroup|templategroup|host|template|trigger|problem|maintenance)_get$
DenyToolRegexp=.*
```

Validate and start it:

```bash
zabbix_mcp_server -c /etc/zabbix/zabbix_mcp_server.conf -T && systemctl enable --now zabbix-mcp-server
```

### Step 3: Create the read-only role, user and API token in Zabbix

1. **Users > User roles > Create user role:** name `MCP Read-only`, user type **User**. Clear every item under **Access to actions**. Under **Access to API**, choose **Enabled** and **Allow list**, and add:
   `hostgroup.get`, `templategroup.get`, `host.get`, `template.get`, `trigger.get`, `problem.get`, `maintenance.get`, `item.get`, `event.get`, `history.get`
   Never add write methods such as `problem.acknowledge` or `maintenance.create`.
2. **Users > User groups > Create user group:** name `MCP Read-only`, with **Read** permission on the host groups the AI may see.
3. **Users > Users > Create user:** username `mcp-readonly`, a long random password, group `MCP Read-only`, role `MCP Read-only`.
4. **Users > API tokens > Create API token:** name `ai-backend`, user `mcp-readonly`, with an expiry date. Copy the token now; it is shown only once.

Test the MCP server:

```bash
TOKEN='<your API token>'
curl -s http://127.0.0.1:8443/mcp -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```

Expected: a reply containing `"serverInfo"`. If you get "Not authorized", add `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1` inside the Zabbix `<Directory>` block of the Apache configuration and run `systemctl reload httpd`.

### Step 4: Get your AI API keys

| Provider | Where | Needed? |
| --- | --- | --- |
| Groq | console.groq.com > API Keys | Required |
| Gemini | aistudio.google.com > Get API key | Recommended fallback |
| OpenRouter | openrouter.ai > Keys | Optional fallback |

A provider with an empty key is skipped automatically. Free-tier limits change often; check them in each console.

### Step 5: Prepare Python and unzip the package

```bash
dnf install -y python3.12 python3.12-pip unzip
mkdir -p /opt/zabbix-ai && cd /opt/zabbix-ai
python3.12 -m venv venv
./venv/bin/python -m ensurepip --upgrade
cd /root && rm -rf ZabbixAIOps && unzip -q ZabbixAIOps-v1.3.1.zip -d ZabbixAIOps
/opt/zabbix-ai/venv/bin/python -m pip install -r /root/ZabbixAIOps/requirements.txt
```

### Step 6: Create the settings file

```bash
mkdir -p /etc/zabbix-ai
cp /root/ZabbixAIOps/backend.env.example /etc/zabbix-ai/backend.env
chmod 600 /etc/zabbix-ai/backend.env
vi /etc/zabbix-ai/backend.env
```

Fill in at least:

```ini
GROQ_API_KEY=<your Groq key>
GEMINI_API_KEY=<optional>
OPENROUTER_API_KEY=<optional>
ZABBIX_MCP_TOKEN=<the mcp-readonly API token>
ZABBIX_MCP_URL=http://127.0.0.1:8443/mcp
ZABBIX_API_URL=http://127.0.0.1/zabbix/api_jsonrpc.php
```

Leave `AIOPS_SHARED_SECRET` empty: the installer generates it. Keep the other settings at their defaults.

### Step 7: Run the installer

```bash
cd /root/ZabbixAIOps && bash deploy_aiops.sh
```

It runs seven steps and stops with a clear `ERROR:` line if something is missing:

1. Copies the application files to `/opt/zabbix-ai`.
2. Generates the shared secret and writes `/etc/zabbix-ai-frontend/secret`.
3. Creates the `zabbix-ai` system user and starts the `zabbix-ai-backend` service.
4. Installs the module into the Zabbix frontend `modules` folder.
5. If SELinux is enforcing, allows Apache to reach 127.0.0.1:8090.
6. Sets the Apache proxy timeout to 180 s.
7. Runs a health check.

Success looks like `"status":"ok"` and `"token_user":"mcp-readonly"` in the final output.

### Step 8: Enable the module in Zabbix

1. Go to **Administration > General > Modules**, click **Scan directory**, and enable **AI Operations**.
2. In **Users > User roles**, make sure each role that should use it has access to the module.
3. Reload the page. The **AI Operations** menu appears.

### Step 9: Check that it works

1. Open **AI Operations > Integration status**. Every row should be green, with 7 read tools listed.
2. Open **Assistant** and ask "List my host groups".
3. Open **AI Insights** and click **Analyse now**.
4. Open **Problem Explainer** and click **Explain** on any problem.

Optional live QA (about 25 automated checks):

```bash
cd /opt/zabbix-ai
QA_UI_USER=Admin QA_UI_PASSWORD='<your password>' ./venv/bin/python qa_backend_live.py
```

Expected result: 0 failures.

---

## Day-to-day commands

```bash
systemctl status zabbix-ai-backend
journalctl -u zabbix-ai-backend -f        # model fallback and tool calls
tail -f /var/log/zabbix-ai/chat.log       # one line per question (no secrets, no answers)
systemctl restart zabbix-ai-backend       # after changing backend.env
```

## Upgrading

Copy the new zip to the server, unzip it, and run `bash deploy_aiops.sh` again. Your settings and secret are kept. Then go to **Administration > General > Modules**, click **Scan directory**, and hard-reload the browser (Ctrl+F5).

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| No **AI Operations** menu | Enable the module and give the role access (Step 8) |
| "Cannot reach the AI backend ... Permission denied" | `setsebool -P httpd_can_network_connect on` |
| "Cannot reach the AI backend ... Connection refused" | `systemctl restart zabbix-ai-backend`, then check `journalctl -u zabbix-ai-backend` |
| "The web server stopped waiting (HTTP 504)" | Check `/etc/httpd/conf.d/zz-zabbix-aiops.conf`, then `systemctl reload httpd` |
| "Zabbix rejected the token" | Create a new token, put it in `ZABBIX_MCP_TOKEN`, restart the service |
| "All providers are rate limited" | Free-tier limit reached; wait, or add a fallback key |
| "Limited data" note on AI Insights | Add the missing `*.get` methods to the role's API allow list (Step 3) |
| Page layout looks wrong after an upgrade | Hard-reload the browser (Ctrl+F5) |

`DEPLOY_AIOPS.md` in the zip has the full troubleshooting table.

## Rollback

```bash
systemctl disable --now zabbix-ai-backend
rm -f /etc/systemd/system/zabbix-ai-backend.service /etc/httpd/conf.d/zz-zabbix-aiops.conf /etc/logrotate.d/zabbix-ai
systemctl daemon-reload && systemctl reload httpd
```

Then disable the module in **Administration > General > Modules** and delete `<Zabbix frontend>/modules/AIOperations`.

---

## Author

Developed and deployed by **syed.**.

Built on Zabbix 8.0 LTS and its official MCP server. Zabbix is a trademark of Zabbix LLC; this project is not affiliated with or endorsed by Zabbix.
