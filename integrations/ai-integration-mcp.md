---
type: Integration Guide
tags: [mcp, ai, integration]
description: >-
  Query your enrollment data in natural language — connect Claude, ChatGPT,
  Microsoft 365 Copilot, VS Code, Cursor / Grok Build or a command-line AI
  client to the Autopilot Monitor MCP server, step by step.
---

# AI Integration (MCP)

Autopilot Monitor exposes a **Model Context Protocol (MCP)** server that lets AI assistants query enrollment data conversationally: *"show me all failed enrollments from the last 24 hours"*, *"why did session X fail?"*, *"which devices are affected by CVE-2024-30078?"*. Connect Claude, ChatGPT, Microsoft 365 Copilot, VS Code with GitHub Copilot, Cursor / Grok Build, or a command-line client such as Claude Code — see [Supported AI clients](#supported-ai-clients).

## How it works

```
AI client  →  MCP server  →  Backend API  →  Your data
```

Your existing sign-in token is forwarded with every request — the MCP server stores no credentials, and the backend authorizes every request exactly like in the portal: the assistant sees what your role allows.

## Ways to connect

| Way | For | What you set up | Sign-in |
| --- | --- | --- | --- |
| [Hosted AI assistant](#client-setup) | Claude, ChatGPT, VS Code, Cursor / Grok Build, and command-line clients such as Claude Code or Codex | Add the server URL in the client — nothing to register | Each user with their own account, in the browser |
| [Microsoft 365 Copilot](#microsoft-365-copilot) | Copilot in your organization's Microsoft 365 | A Tenant Admin registers Copilot in the portal once and finishes the setup at Microsoft with the values the portal shows | Each user with their own account; only accounts of your tenant |
| [Self-hosted AI client](#self-hosted-ai-clients) | An AI client your organization hosts itself | A Tenant Admin registers its callback URL once; the client uses the issued client ID | Each user with their own account; only accounts of your tenant |
| [Your own app on behalf of users](#your-own-app-on-behalf-of-users) | A client that signs users in through its own app registration and sends their token, such as a self-hosted AI client in on-behalf-of mode | An app registration with the delegated permission and admin consent, added as a member | Each user with their own account, through your app; always read-only |
| [Service principal](#service-principals-and-automation) | Scheduled reports, pipelines and agents without a person | An app registration with the application permission, added as a member | No sign-in; the application's own token, always read-only |

## Prerequisites

1. **An organization that uses Autopilot Monitor** — the server answers from your organization's enrollment data. If your organization has not set it up yet, start with [Requirements & Access](../getting-started/requirements-and-access.md). Every plan includes the AI integration, within its [usage limits](#rate-limits-and-usage-plans).
2. **A role in your organization's tenant** — MCP access follows your portal role: every account with a role (Admin, Operator or Viewer) can connect, an account without one cannot. There is no separate MCP allow-list.
   * **Ending access** — a Tenant Admin disables or removes the account's member entry under **Settings → Access Management**. That ends its portal and MCP access together.
   * **On request** — MCP can be blocked for individual accounts while they keep their portal access, or switched off for your whole organization. With MCP switched off, every connection attempt is refused with the recorded reason, while portal and API access stay unchanged.
   * **Usage** — Tenant admins see it under **Configuration → Reporting → MCP Usage**.
3. **An MCP client** — one of the [supported AI clients](#supported-ai-clients), an AI client your organization hosts itself (registered by a Tenant Admin first — see [Self-hosted AI clients](#self-hosted-ai-clients)), an app of your own that sends its users' tokens (added as a member first — see [Your own app on behalf of users](#your-own-app-on-behalf-of-users)), or unattended automation with its own application identity (see [Service principals and automation](#service-principals-and-automation)).

## Client setup

**Server URL:**

```
https://mcp.autopilotmonitor.com/mcp
```

### Supported AI clients

The sign-in hands its result back only to addresses the server knows. Supported today:

* **Claude** — connectors on claude.ai and claude.com, including the Claude desktop and mobile apps
* **ChatGPT** — connectors
* **Microsoft 365 Copilot** — through a registration a Tenant Admin makes in the portal; see [Microsoft 365 Copilot](#microsoft-365-copilot)
* **VS Code** — including GitHub Copilot, in the desktop app and on vscode.dev
* **Cursor / Grok Build** — the web app and its cloud agents. The desktop app signs in on your own computer, like the clients below
* **Clients that sign in on your own computer**, such as Claude Code, Codex or Gemini CLI — their sign-in returns to a local address, which is always accepted

Your AI assistant is not on this list? Tell us with the [AI client request form](https://github.com/okieselbach/AutopilotMonitor/issues/new?template=ai-client.yml) on GitHub or with **Help (?) → Send feedback** in the portal. A hosted AI service is added after a review. An AI client your organization hosts itself is not added here; a Tenant Admin registers it in the portal — see [Self-hosted AI clients](#self-hosted-ai-clients).

### Setting up a client

* **Claude** (web and desktop app): **Customize → Connectors → + → Add custom connector**, enter the URL. On Team and Enterprise plans an owner adds the connector once under **Organization settings → Connectors**; each member then connects it with their own account. OAuth authentication runs automatically in the browser.
* **In the portal:** **Settings → Tenant → AI Integration** shows the server URL to copy. Hosted assistants such as Claude, ChatGPT and VS Code need nothing registered there.
* **VS Code** (including GitHub Copilot): add to `.vscode/mcp.json` in your workspace, or run **MCP: Open User Configuration** to use it in every workspace:

```json
{
  "servers": {
    "autopilot-monitor": {
      "type": "http",
      "url": "https://mcp.autopilotmonitor.com/mcp"
    }
  }
}
```

### Optional: readable (indented) results

Tool results are compact JSON by default because indentation costs your assistant tokens on every call. If you read raw results yourself (for example in an IDE), send the request header `X-MCP-Pretty: 1` and the server returns indented JSON for that client only.

* **VS Code:** add a `headers` object to the server entry:

```json
{
  "servers": {
    "autopilot-monitor": {
      "type": "http",
      "url": "https://mcp.autopilotmonitor.com/mcp",
      "headers": {
        "X-MCP-Pretty": "1"
      }
    }
  }
}
```

* **Claude Code (CLI):** pass the header when adding the server:

```
claude mcp add --transport http autopilot-monitor https://mcp.autopilotmonitor.com/mcp --header "X-MCP-Pretty: 1"
```

Remove the header again when you no longer read raw results — every indented response costs roughly 15–45 % more tokens.

**Verify:** ask your assistant *"List all available tools from Autopilot Monitor"* — you should see 20+ tools. If the connection fails or is refused, see [If connecting fails](#if-connecting-fails).

## Signing in — which account goes where

Connecting the MCP server involves **two sign-ins**, and they are often two *different* accounts: the account of your AI subscription (e.g. your personal Claude account) and the work account you use for Autopilot Monitor (often a separate admin account). This is the most common source of confusion during setup.

**First, Autopilot Monitor asks you to confirm the connection.** When you connect an assistant that runs on the web, a page from `mcp.autopilotmonitor.com` names the assistant and the address the sign-in result goes to. Select **Continue to sign-in** only if you just started the connection yourself in that assistant. If someone sent you a link to this page, select **Cancel**. Clients that sign in on your own computer, such as Claude Code, do not show this page.

The page sets one cookie for the sign-in. It carries a random value and no identity, expires after 20 minutes at the latest, and ties the sign-in to the browser that confirmed it. Finish the sign-in in the same browser; a browser that refuses this cookie cannot complete the connection.

```mermaid
flowchart TD
    A(["You click <b>Connect</b> on the Autopilot Monitor MCP in your AI client"])
    A --> P["<b>Autopilot Monitor asks you to confirm the connection</b>"]
    P --> B["<b>Step 1 — Microsoft sign-in</b> opens in your browser<br/><br/>Sign in with your <b>Autopilot Monitor account</b><br/>e.g. adm.luke@contoso.com"]
    B --> C["<b>Step 2 — Browser returns to your AI vendor's site</b><br/>e.g. claude.ai<br/><br/>The browser must already be signed in there with your<br/><b>AI account</b> — the same one as in the app, e.g. luke@contoso.com"]
    C --> D(["✅ Done — the assistant now queries Autopilot Monitor<br/>with your work identity"])
```

{% hint style="info" %}
**The one rule to remember:** your **default browser** needs **two sign-ins** — at your AI vendor (e.g. claude.ai) with your **AI account** (the same one used in the app), and at the Microsoft sign-in with your **Autopilot Monitor account**. This only matters when those are two different accounts — if you use one and the same account for both, you won't notice any of this.
{% endhint %}

If the connect hangs or fails after the Microsoft sign-in succeeded, it is almost always the first half that's missing: the browser is not (or with the wrong account) signed in at your AI vendor's site. Typical causes are multiple browser profiles, or being signed in to the desktop app only but not in the browser. Sign in to the vendor site in your default browser first, then retry the connect.

## If connecting fails

### The AI client cannot sign in at all

Your AI client reports that it cannot register with the server or that its address is not accepted, before any Microsoft sign-in opens. The server hands a sign-in result only to addresses it knows, and this client's address is not among them yet. Where the client shows the server's answer, it names the address and where to tell us.

* **A hosted AI service:** tell us with the [AI client request form](https://github.com/okieselbach/AutopilotMonitor/issues/new?template=ai-client.yml) or with **Help (?) → Send feedback** in the portal. We see refused clients on our side too, but not who tried.
* **Microsoft 365 Copilot or a client your organization hosts itself:** a Tenant Admin registers it first — see [Registered AI clients](#registered-ai-clients).

### The sign-in stops after the confirmation page

The server reports that the sign-in was not started and confirmed in this browser. The Microsoft sign-in was finished in another browser or profile than the one that showed the confirmation page, or the browser did not keep the page's cookie. Start the connection again in your AI client and finish it in one browser window. The confirmation page stays valid for 10 minutes.

### The sign-in works, but the connection is refused

The Microsoft sign-in completes, and your AI client then reports that it cannot use the server. The wording depends on the client: the server refused the request, the connector is not connected or not responding, or the client asks you to authenticate again.

The server accepted the sign-in but not the account. The usual reasons:

* **The account has no role.** Ask your organization's Autopilot Monitor admin to add you under **Settings → Access Management**. [Signed in, but only the Progress Portal](../troubleshooting/progress-portal-only.md) explains how to find your admin.
* **It is the wrong account.** Sign in with the work account that holds your Autopilot Monitor role — see [Signing in — which account goes where](#signing-in-which-account-goes-where).
* **Your organization does not use Autopilot Monitor yet.** See [Requirements & Access](../getting-started/requirements-and-access.md).
* **MCP is blocked for your account or switched off for your organization.** Ask your Autopilot Monitor admin.

Then connect again.

### The AI client cannot reach the server

Your AI client reports that it cannot reach the server, or that it cannot tell how to sign in. After a quiet period the server needs up to a minute for its first answer. Wait a minute and try again.

## Available tools

| Category | Tools |
| --- | --- |
| **Search & Discovery** | `search_sessions` (by status, device properties, serial, model, Autopilot group tag, OS, location…) · `search_sessions_by_event` · `search_sessions_by_cve` · `search_events` (hybrid keyword + semantic — finds "machine restarted unexpectedly" without literal word overlap) · `search_knowledge` (semantic search over the built-in analysis rules, gather rules and IME log patterns; an error code in the query also returns its catalog entry) · `lookup_error_code` (explains one Windows, MSI, Windows Update, AppX or Intune error code by hex, decimal, symbol or IME enforcement state) · `search_docs` (semantic search over this documentation) |
| **Session Analysis** | `get_session_summary` (the best starting point: overview, observation coverage with a `gaps` list of what the agent could not see, key events, rule analysis, annotations, stats) · `get_session` · `get_session_events` · `get_session_diagnostics` (a short-lived download link for the session's diagnostics package, if one was uploaded; clients with file access such as Claude Code unpack it and search the IME and agent logs, chat apps hand you the link) |
| **Metrics & Observability** | `get_metrics` · `get_app_install_metrics` (incl. Delivery Optimization rollup) · `get_time_attribution` (where enrollment time goes — one session or the fleet) · `get_device_history` (a device's enrollment attempts, or the fleet's first-time-right rate) · `get_geographic_metrics` / `get_geographic_sessions` · `get_vulnerability_summary` · `get_rule_stats` (incl. active rule regressions) · `get_ime_version_history` · `get_usage_metrics` |
| **Inventory & Audit** | `get_software_inventory` · `get_audit_logs` |
| **Raw Data** | `query_raw_events` · `query_raw_sessions` · `get_resource` (discovery catalogs) |
| **Rule Authoring** | `validate_rule` (checks a draft gather or analyze rule against the schema and the collection allowlists) · `test_analyze_rule` (dry-runs a draft analyze rule against a real session of your tenant; nothing is saved) · `test_log_pattern` (tests a log-parsing regex with the agent's own engine). The two test tools are listed for the Admin role only; see [AI-Assisted Rule Authoring](../rules/ai-assisted-rule-authoring.md) |

Two **discovery resources** help the assistant use the right vocabulary: `event_types` (every event type string, by category) and `device_properties` (dot-notation property keys like `tpm_status.specVersion` or `hardware_spec.ramTotalGB`).

`search_docs` searches this documentation site, so the assistant can answer product questions — setup, roles, settings, notifications, security and privacy — and cite the page it used. It is a separate corpus from `search_knowledge`: ask *"how does X work?"* and it answers from the docs; ask *"why did this enrollment fail?"* and it reaches for the built-in rules and your session data instead.

## Example prompts

* *"Show me all failed enrollments from the last 24 hours"*
* *"Summarize session abc-123 and suggest fixes"*
* *"Which apps cause the most timeouts during enrollment?"*
* *"Compare enrollment performance between Germany and the US"*
* *"Find enrollments with BitLocker issues"*
* *"Which devices are affected by CVE-2024-30078?"*
* *"How has the failure rate changed this week?"*
* *"Where does enrollment time go in our user-driven enrollments, and which blocking app costs the most?"*
* *"Which devices needed more than one attempt this month, and what failed the first time?"*
* *"How do I roll the agent out with Intune?"* (answered from this documentation)

The assistant picks the right tools and chains them — e.g. finding a session by device name first, then pulling its event timeline.

## Built-in prompts

Clients that support MCP prompts list four ready-made workflows. Each takes a session ID, a CVE or a plain-language scenario and walks the assistant through the right tools in the right order:

| Prompt | What it does |
| --- | --- |
| `investigate-failed-session` | Root-causes one session from its summary, key events and rule analysis, and reports the outcome, the cause with its evidence, the remediation and a confidence level. |
| `debug-session` | The deep variant: it also downloads the session's diagnostics package, searches the agent and IME logs, and merges them with the session's events into one timeline. Downloading the package needs a client that works with files, such as Claude Code. |
| `cve-exposure-audit` | Finds every device a CVE affects and ranks the exposure by severity and exploitation priority. |
| `author-rule` | Drafts a gather or analyze rule from a scenario, validates it and, for the Admin role, dry-runs it against a session. See [AI-Assisted Rule Authoring](../rules/ai-assisted-rule-authoring.md). |

Both investigation prompts end with the same step: when the cause could happen again, the assistant drafts an analyze rule for it, so the next occurrence is detected automatically. How a client offers prompts differs; Claude Code, for example, lists them as slash commands. Without prompt support, a plain-language request reaches the same result, and **Copy full prompt** on a failed session in the portal hands you one ([When no rule explains a failure](../portal-guide/session-details-and-diagnosis.md#when-no-rule-explains-a-failure)).

## Registered AI clients

Two kinds of clients sign in through a registration a Tenant Admin makes under **Settings → Tenant → AI Integration**, section **Registered AI clients**: Microsoft 365 Copilot, and an AI client your organization hosts itself. Claude, ChatGPT, VS Code, Cursor / Grok Build and the other [supported AI clients](#supported-ai-clients) need no registration.

Only accounts in your tenant's Microsoft Entra directory can sign in through a registration, and each user's portal role applies. A tenant can register one client; more are available on request.

A registered client receives its refresh tokens only encrypted and bound to the registration; only the MCP server can open them. Deleting a registration therefore ends the client's access within about a minute: no new sign-ins and no token refreshes, including refresh tokens copied out of the client's storage. An access token already issued stays valid until it expires, typically after about an hour. Every registration and deletion is written to your audit log.

### Microsoft 365 Copilot

Copilot connects through a connector your Microsoft 365 administrators set up once. Autopilot Monitor needs one registration for it; the portal then shows every value to enter at Microsoft, each with a copy button.

1. **Register Copilot in the portal.** Under **Settings → Tenant → AI Integration**, section **Registered AI clients**, select **Register Microsoft 365 Copilot**. The portal opens **Microsoft 365 Copilot: finish the setup at Microsoft** with the values for the next two steps.
2. **Register the OAuth client at Microsoft.** In the Teams Developer Portal under **Tools → OAuth client registration → Register client**, enter the values from the portal: the base URL, your `amc_…` client ID, and the authorization, token and refresh endpoints. Restrict usage to your organization, leave the scope empty and enable PKCE. The form asks for a client secret; enter any text, Autopilot Monitor issues none and does not use it. Save, and copy the **OAuth client registration ID**.
3. **Add the connector.** In the Microsoft 365 admin center under **Copilot → Connectors**, add the MCP server with the endpoint URL, privacy policy URL and terms of use URL from the portal. Choose **OAuth 2.0** as the authentication type and enter the ID from step 2 as the reference ID. Then choose **Authorize**.
4. **Connect.** Each user connects in Copilot under **Settings → Sources → Connect** and signs in with their account of your tenant. Autopilot Monitor first asks them to [confirm the connection](#signing-in-which-account-goes-where).

Microsoft names and arranges these forms; if a label differs from the portal's list, the values stay the same. You need the rights at Microsoft that both forms require.

### Self-hosted AI clients

This part applies to an AI client your organization hosts itself under its own domain, such as a chat front end, whether on premises or in the cloud. It connects through the same browser sign-in as Claude. A Tenant Admin registers the client's exact callback URL once; the client then uses the client ID the portal shows.

1. **Find the client's callback URL.** It is the address the client's sign-in returns to; the client's MCP server settings or its documentation show it. A typical callback looks like `https://<your-self-hosted-ai>/api/mcp/<server identifier>/oauth/callback`, where the server identifier is the name the client gives this MCP server.
2. **Register it.** Under **Settings → Tenant → AI Integration**, section **Registered AI clients**, box **Other client**, enter a name and the callback URL and select **Register**. The URL must use `https` (plain `http` only on `localhost`) and match exactly, without a query or wildcard.
3. **Configure the client.** Server URL `https://mcp.autopilotmonitor.com/mcp`, transport Streamable HTTP, authentication **OAuth**. Enter the `amc_…` client ID from the list and leave the client secret empty. Leave the authorization and token URLs empty; the client discovers them.
4. **Connect.** The client opens the sign-in: Autopilot Monitor first asks the user to [confirm the connection](#signing-in-which-account-goes-where), then the Microsoft sign-in follows. Only accounts in your tenant's Microsoft Entra directory can sign in through the registration, and each user's portal role applies.

**"Failed to initialize MCP server" in a self-hosted client** usually has one of three causes:

* The client registers itself dynamically instead of using the registered client ID. Its own domain is on no allowlist, so enter the `amc_…` client ID.
* The callback URL differs from the registered one. Check the server identifier in the path.
* The client is set to a mode that brings its own token, such as on-behalf-of. Choose **OAuth**, or set that mode up as described in [Your own app on behalf of users](#your-own-app-on-behalf-of-users).

## Your own app on behalf of users

Some clients sign users in through their own Microsoft Entra app registration and send the resulting token themselves, for example a self-hosted AI client in on-behalf-of mode or an in-house tool. The server accepts such a token only from an app a Tenant Admin added as a member, and everyone who connects through it is read-only.

1. **Grant the app the delegated permission.** On the app registration's **API permissions** page choose *APIs my organization uses* → **Autopilot Monitor** → *Delegated permissions* → `access_as_user`, then **Grant admin consent** for your tenant. Users cannot consent to this permission themselves.
2. **Add the app as a member.** Under **Settings → Access Management** switch the add form to **Service principal** and enter the app's application (client) ID. It is the same entry as for automation and always shows the **Viewer** role.
3. **Configure the client.** Let it request its tokens for the scope `api://886ab5e2-6144-442c-80cc-9b28e0667731/access_as_user` and send them as `Authorization: Bearer …` to `https://mcp.autopilotmonitor.com/mcp` (Streamable HTTP).

Each person keeps their own identity. They need a role in your tenant like any MCP user, their requests count against their own and your organization's MCP budget, and disabling or removing their own member entry ends their access. Through the app they can only read, whatever their role; as delegated (MSP) administrators they read the tenants they manage. Removing or disabling the app's member entry ends access for all of its users within about two minutes.

**Connection refused?**

* *"The application … that obtained this token is not registered in your organization"*: step 2 is missing, or the member entry is disabled.
* *Invalid token* (401): the client requested its token for another resource. Use the scope from step 3.

## Service principals and automation

A scheduled report, a pipeline or an agent that runs without a person signed in connects with its **own application identity** rather than a user's. It is granted like a team member and is always read-only.

1. **Register the application in your Entra tenant** (or use one you already have — a federated credential, a certificate or a client secret all work; the platform only sees the resulting token).
2. **Grant it the Autopilot Monitor application permission.** On the application's **API permissions** page choose *APIs my organization uses* → **Autopilot Monitor** → *Application permissions* → `access_as_application`, then **Grant admin consent** for your tenant. Without this consent the token is refused before any role check.
3. **Add it as a member.** Under **Settings → Access Management** switch the add form to **Service principal**, enter the application (client) ID and add it. Service principals always hold the **Viewer** role; the role selector is fixed. To let it read tenants you manage as an MSP, assign it under **Settings → Tenant → Delegated Access** like any other member.
4. **Obtain a token and call the server.** Request a client-credentials token for `api://886ab5e2-6144-442c-80cc-9b28e0667731/.default` from your tenant's Entra endpoint and send it as `Authorization: Bearer …` to `https://mcp.autopilotmonitor.com/mcp` (Streamable HTTP). There is no OAuth sign-in and no browser step; the token typically lasts about an hour, after which the application requests a new one.

Its calls count against your organization's MCP budget like a person's and appear on the **MCP Usage** page marked **App**; disabling or removing the member blocks it, including its reads of tenants you manage. After re-enabling it, assign it again under **Delegated Access**. A service principal can never change configuration, annotate sessions or trigger device actions, whatever its Entra permissions say.

## Rate limits and usage plans

Requests are rate-limited to **60 per minute per user** (sliding window). Exceeding it returns HTTP 429 with `retryAfterSeconds`; clients typically retry automatically. Overall MCP usage is additionally **tied to your tenant's usage plan**, with two budgets: a daily and monthly quota **per account**, and a daily and monthly quota **for your whole organization** that every member's requests count against — adding accounts does not add budget. When either is exhausted, the assistant receives a message naming which budget it was and when it resets. Tenant admins can track consumption against both budgets under **Configuration → Reporting → MCP Usage**, including a breakdown of the organization budget by account.

**Delegated (MSP) administrators:** every request you make — into your own tenant or into a tenant you manage — counts against **your** organization's budget and your own per-account budget, both from your home tenant's plan. A managed tenant's budget is never touched and never blocks you. Each managed-tenant slot you buy beyond the two included in Pro extends both of your budgets; the MCP Usage page shows the breakdown.

## Protocol support

The server implements the **current MCP specification (revision 2026-07-28)** — the stateless Streamable HTTP transport with `server/discover`, cache hints on tool and resource listings, and header-based request routing — and stays compatible with clients that still use the previous (2025) handshake. You do not have to configure anything: a client picks the newest revision it understands, and the tools, resources and instructions it sees are identical on either path.

Authentication follows the specification's OAuth 2.1 profile: PKCE (S256) is mandatory, the authorization response carries the RFC 9207 issuer so clients can detect mix-up attacks, and clients register either through a **Client ID Metadata Document** (the client identifies itself with an HTTPS URL that serves its metadata — the mechanism the current specification recommends) or, for older clients, through Dynamic Client Registration. Redirect targets are checked against a fixed allowlist of AI-vendor callback URLs plus loopback, whichever registration mechanism a client uses; a registered client, Microsoft 365 Copilot or one your organization hosts itself, may redirect only to the exact callback a Tenant Admin registered for it.

Tokens are issued by Microsoft Entra ID and follow its lifetimes: an access token typically lasts about an hour, and a refresh token renews itself while it is in use. Whether a Tenant Admin disables or removes a person's member entry or MCP is blocked for their account on request, the change takes effect on their next request within about two minutes, whatever token they hold. Revoking the user's sessions in Entra also invalidates the refresh tokens already issued; a password change by the user alone does not.

### Sign-in methods

When the connection form of an AI client asks how to authenticate, this table shows what the server supports.

| Method | Supported | For | What to choose in the client |
| --- | --- | --- | --- |
| Client ID Metadata Document | Yes | Hosted assistants that identify themselves with an HTTPS URL | Nothing. Enter the server URL; the client does the rest |
| Dynamic Client Registration without a client secret, with PKCE | Yes | The [supported AI clients](#supported-ai-clients) and clients that sign in on your own computer | Nothing. Enter the server URL; the client registers itself |
| Client ID registered in the portal, without a client secret, with PKCE | Yes | Microsoft 365 Copilot and an AI client your organization hosts itself — see [Registered AI clients](#registered-ai-clients) | **OAuth** with the `amc_…` client ID from the portal. Leave the client secret empty; where a form requires one, enter any text |
| Your own app registration on behalf of users | Yes | A client that signs users in through its own app — see [Your own app on behalf of users](#your-own-app-on-behalf-of-users) | The mode in which the client sends its users' tokens, often called on-behalf-of |
| Service principal | Yes | Automation without a person — see [Service principals and automation](#service-principals-and-automation) | A bearer token of the application |
| Registration that requires a client secret | No | | The server issues no client secrets. Choose a method without one |
| No authentication | No | | Every request needs a signed-in account or application |
| API key | No | | There are no API keys. Use a service principal for automation |
