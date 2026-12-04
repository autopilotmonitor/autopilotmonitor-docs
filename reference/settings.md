---
type: Reference
tags: [settings, configuration]
description: >-
  Every tenant setting explained — access, device validation, notifications,
  SLA targets, agent behavior, diagnostics, data retention, and tenant
  offboarding.
---

# Settings Reference

The **Settings / Configuration** area (managed by Tenant Admins; Operators and Viewers see it read-only with secrets redacted, except Bootstrap Sessions for Operators if granted) controls how Autopilot Monitor behaves for your tenant. Settings are grouped into **Tenant**, **Agent**, **Maintenance**, and **Reporting**.

{% hint style="info" %}
Two groups are tied to your [plan](../plans.md): **Bootstrap Sessions** and **Unrestricted Mode** are Pro-plan capabilities that are additionally activated on request — they only appear after the platform operators have enabled them for your tenant.
{% endhint %}

## Tenant

### Access Management

| Setting | Description |
| --- | --- |
| Team Members & Roles | Add members by UPN and assign **Admin**, **Operator**, or **Viewer**. Click a member in the list to change the role, disable or remove the entry, or let an Operator manage bootstrap tokens. The first member of your organization to sign in becomes Admin automatically. An entry belongs to the account that first signs in with it; adding a member who is already in the list replaces the entry, which hands it to a re-created account with the same name. A member renamed in Entra keeps their entry under the new name. Switch the form to **Service principal** to add an application from your Entra tenant (by application ID) as a read-only member for unattended MCP automation, or an app of your own whose users connect through it (always read-only for them). See [Roles & Permissions](../concepts/roles-and-permissions.md), [Service principals and automation](../integrations/ai-integration-mcp.md#service-principals-and-automation) and [Your own app on behalf of users](../integrations/ai-integration-mcp.md#your-own-app-on-behalf-of-users). |
| Entra app roles *(on request)* | Off by default; support turns it on for your tenant. Then users and groups that hold the **Admin**, **Operator** or **Viewer** app role on the Autopilot Monitor enterprise application get that role at sign-in, without an entry here. An entry here takes precedence, and a disabled entry blocks access. See [Roles from Entra app roles](../concepts/roles-and-permissions.md#roles-from-entra-app-roles). |

### Enrollment Device Validation

| Setting | Default | Description |
| --- | --- | --- |
| Autopilot Device Validation | Disabled | Only devices registered as Windows Autopilot devices in your Intune tenant may register sessions. A session admitted this way keeps the registration's group tag, purchase order identifier, Autopilot device name and whether a user is assigned. Requires admin consent for the Graph permission `DeviceManagementServiceConfig.Read.All` (read-only). |
| Corporate Identifier Validation | Disabled | Validates devices against Intune Corporate Device Identifiers (manufacturer, model, serial). Same Graph permission. |
| Device Association Validation | Disabled | Validates devices against your tenant's [Windows Autopilot device association](https://learn.microsoft.com/autopilot/device-preparation/device-association/overview) list (Intune: Devices → Enrollment → Device association), matched by serial number. Same Graph permission. Details: [Autopilot Device Preparation](../getting-started/autopilot-device-preparation.md#device-association). |
| Windows 365 Cloud PC Validation | Disabled | Fallback for Cloud PCs, which are never Autopilot-registered: validates the device against your tenant's Cloud PC inventory, matched by the Intune device id from the device's MDM certificate. Requires the optional add-on permission `CloudPC.Read.All` (feature `W365CloudPcValidation`, see [Optional Graph Permissions](optional-graph-permissions.md)). Details: [Windows 365 Cloud PCs](../getting-started/windows-365-cloud-pcs.md). |
| Intune Enrollment Validation | Disabled | Accepts every device enrolled in your tenant's Intune, matched by the Intune device id from the device's MDM certificate. No Autopilot registration, corporate identifier or device association is needed. Checked last, only when no other method matched. It reaches as far as your Intune enrollment restrictions: if personal devices may enroll, they are accepted too. Requires the optional add-on permission `DeviceManagementManagedDevices.Read.All` (feature `IntuneDeviceBinding`, see [Optional Graph Permissions](optional-graph-permissions.md)). Details: [Autopilot Device Preparation](../getting-started/autopilot-device-preparation.md#without-pre-registration). |

{% hint style="warning" %}
**At least one validation method must be enabled** — with all of them off, the backend rejects all agent requests. This is the consent gate described in [Portal Setup](../getting-started/portal-setup.md).
{% endhint %}

If Microsoft Entra keeps refusing Autopilot Monitor's access to your tenant, this section shows a red notice and the status reads **Access rejected**. See [Enrollment Monitoring Is Interrupted](../troubleshooting/enrollment-monitoring-interrupted.md).

If Cloud PC or Intune Enrollment Validation is on but its optional permission is not granted, a **Permission missing** notice appears below its switch and the status reads **Permission missing**. See [Device Validation: Permission Missing](../troubleshooting/device-validation-permission-missing.md).

### Hardware Whitelist

| Setting | Default | Description |
| --- | --- | --- |
| Allowed Manufacturers | `Dell*, HP*, Lenovo*, Microsoft Corporation` | Comma-separated manufacturer names permitted to register sessions; wildcards supported. `*` allows all. |
| Allowed Models | `*` | Same mechanics for device models, e.g. `Latitude*,EliteBook*`. |

Virtual machines report their own manufacturer (for example `VMware, Inc.` or `QEMU`); Hyper-V reports `Microsoft Corporation` and is covered by the default. The [setup guide](../getting-started/portal-setup.md#step-2-check-your-hardware) adds common virtual machines and manufacturers with one click. Devices the whitelist refused are listed under the table with an add button for their manufacturer or model; a reported name that contains a wildcard character (`*`, `?`) is never offered there.

**Devices with Incompatible TPM** — this section additionally shows devices from the last 14 days whose TPM cannot sign with RSA-PSS. On such a device Windows can withhold the Intune certificate, so the agent could not connect and the enrollment was not monitored live. Some devices connect after setup and a restart: the **Status** column shows which ones did, and the **TPM** column shows the TPM manufacturer and firmware version the device reported. Remediation is a TPM firmware update from the vendor, or replacing the device. The panel only appears when a device is affected, and the reported values are self-reported by the device before authentication — hence the *Unverified* label.

### Notifications

A list of named notification channels — up to 10 per tenant, each with its own provider and triggers.

| Setting | Description |
| --- | --- |
| Channel name, Enabled | A name for the channel (e.g. *Service Desk*). **Enabled** switches the channel off without deleting it. |
| Provider | **Microsoft Teams (Workflow Webhook)** — free, no Power Automate Premium needed · **Slack** (Incoming Webhook) · **Discord** (channel webhook, embed format) · **Generic JSON** — stable JSON payload for ticketing/automation systems · **Push to paired devices** — [push notifications](../integrations/push-notifications.md) to the phones and browsers your Admins and Operators pair; one Push channel per tenant. |
| Webhook URL | The URL generated during provider setup. A Push channel has none. |
| Custom Headers | Generic JSON only, optional. HTTP headers sent with every request, e.g. `Authorization`. |
| Signing Secret | Generic JSON only, optional. When set, requests carry `X-AutopilotMonitor-Signature` (HMAC-SHA256) so the receiving endpoint can [verify authenticity](../integrations/notifications.md#verifying-signed-requests). |
| Send to this channel | The triggers: **Start**, **Success**, **Failure**, **Hardware rejection**, **SLA**, **What's new**. Keep *Failure* on so broken enrollments surface without watching the portal. See [Triggers](../integrations/notifications.md#triggers). |
| Send Test | Sends a sample message with the channel's last saved configuration. |
| Push devices | With a Push channel, Admins and Operators pair their phones and browsers here and send a test. Tenant Admins see and can remove every paired device of the tenant. See [Push Notifications](../integrations/push-notifications.md#set-up). |

Setup walkthroughs per provider: [Notifications](../integrations/notifications.md).

### SLA Targets

Define your enrollment SLA thresholds (e.g. target duration and success rate); the [SLA Compliance](../portal-guide/sla-compliance.md) view reports against them.

### Contact

| Setting | Description |
| --- | --- |
| Contact email address | Where we reach your organization about the service itself — a technical problem affecting your tenant, a security matter, or a change that needs an administrator's attention. Used for nothing else: never for marketing, and never shared. A shared team mailbox is a better choice than a personal address. |
| Company | The name of your organization as our support engineers should refer to it, used alongside the contact address for service and support matters. Your own alerts also use it to name your tenant — SLA and failure-streak alerts and push notifications; without it they show your domain. Never shared. |

On the Community plan both fields are optional; leaving them empty means there is no way to reach you before acting on a problem affecting your tenant. Both are required before starting a Pro trial or moving to Pro — the Plan section tells you what is still missing — so a paying tenant is reachable and identifiable for support. If your organization gave a notification address during sign-up (tenant activation), that address is copied here once as the initial value and is yours to change from then on — it is not kept in sync afterwards.

### Optional Graph capabilities

Opt-in, per-tenant Microsoft Graph permission grants that unlock optional features (e.g. resolving Intune Platform Script + Remediation display names in timelines) without changing the published app manifest. Copy the ready-made grant command, run it as a tenant admin, and refresh the status here. Full walkthrough: [Optional Graph Permissions](optional-graph-permissions.md).

### Bootstrap Sessions *(Pro plan — on request)*

| Setting | Description |
| --- | --- |
| Bootstrap Tokens | Create tokens that let devices register **before** device validation applies (pre-MDM scenarios). Each token has a short code + URL + ready-to-use PowerShell command, a validity of 1 h to 7 days, a status (Active / Expired / Revoked), and a usage count. Tokens can be revoked at any time. Details: [Bootstrap Script & Tokens](bootstrap-script-and-tokens.md). |

## Agent

### Agent Parameters

| Setting | Default | Description |
| --- | --- | --- |
| Self-Destruct on Complete | Enabled | The agent removes its scheduled task and files after enrollment. Recommended — the agent is temporary by design. |
| Keep Log File | Disabled | Preserve the agent's local log through self-destruct (troubleshooting). |
| Reboot on Complete | Disabled | Reboot when enrollment completes; **Reboot Delay** 0–3600 s (default 10 s). |
| Geo-Location Detection | Enabled | Looks up the device's approximate location from its public IP address at enrollment time and records both. When disabled, no lookup runs and neither is recorded. Disable if outbound third-party requests are prohibited. |
| Set Timezone Automatically | Disabled | Sets the device timezone from the geolocation result (`tzutil /s`). Requires Geo-Location Detection. |
| Set Delivery Optimization Group ID | Disabled | Sets the `DOGroupId` policy to a GUID fingerprinted from the local network (default gateway IP + MAC), so devices behind the same gateway form one Delivery Optimization peering group. Only takes effect when your Intune configuration sets DO Download Mode to Group (2). An existing `DOGroupId` or `DOGroupIdSource` policy is never overwritten. |
| Keep Awake During User-ESP | Disabled | Holds the device awake (system and display) during the User-ESP / Account Setup phase so idle standby or sleep cannot stall app installs and account provisioning. Reboots are unaffected. The hold ends when the User-ESP page closes, or after a safety cap derived from the ESP timeout. With the **RealmJoin Watcher** on, it lasts until RealmJoin starts its deployment, at most 30 minutes longer. |
| IME Pattern Match Log | Disabled | Writes matched IME log lines to `%ProgramData%\AutopilotMonitor\Logs\ime-pattern-matches.log` — the debugging tool for [IME Log Patterns](../rules/ime-log-patterns.md). |
| Show Script Output (stdout) | Enabled | Shows PowerShell script stdout in the timeline. Disable if scripts may print sensitive data; stderr is always shown. |
| Log Level | Info | Agent log verbosity: Info shows the enrollment flow, Debug adds detail, Verbose adds every detail, Trace adds each internal step. Raise only while diagnosing an agent issue. |
| Show Enrollment Summary | Disabled | Shows the end user a visual summary dialog after enrollment (success and failure). Requires the SummaryDialog companion. Sub-settings: **Auto-Close Timeout** (default 60 s; 0 = manual close), **Launch Retry Timeout** (default 120 s — retries while credential UI like Windows Hello locks the desktop), **Branding Image URL** (HTTPS URL to a 540 × 80 px banner). |

### Agent Collectors

| Setting | Default | Description |
| --- | --- | --- |
| Performance Collector | Enabled, 30 s | Periodic CPU/memory/disk/network snapshots (interval 30–300 s). Core collectors (enrollment tracking, Windows Hello detector) are always active. |
| RealmJoin Watcher | Disabled | Tracks the RealmJoin client during provisioning — client version and release channel, deployment-phase changes, and per-package start and completion — so RealmJoin packages appear as their own rows in [Install Progress](../portal-guide/session-details-and-diagnosis.md) and in the [Software](../portal-guide/software-inventory-and-vulnerabilities.md#installs) view, and the enrollment is not reported complete while a RealmJoin deployment is still running (bounded by a safety timeout that extends while packages are still installing). Enable only for tenants that provision devices with RealmJoin; elsewhere it produces no signal. |
| ConfigMgr Watcher | Disabled | Shows in [Session Info](../portal-guide/session-details-and-diagnosis.md) whether the Configuration Manager client is installed, with its service state, version and site code. The agent checks once a minute while it runs. Enable for tenants that co-manage devices with Configuration Manager; when disabled, the check does not run. |
| Hello Wait Timeout | 300 s | How long the agent waits for Windows Hello after the ESP closes before it completes the enrollment with Hello recorded as timed out (30–3600 s). Values up to 300 s use the built-in 5-minute wait; larger values extend it, up to one hour. |

### Agent Analyzers

| Setting | Default | Description |
| --- | --- | --- |
| Local Admin Analyzer | Enabled | Detects pre-enrollment local admin accounts (a known Autopilot bypass) at enrollment start and completion. **Allowed Local Accounts** defines your expected accounts, each as **Admin allowed** or **Standard user only**; a standard-user account is still reported as soon as it is a member of the local **Administrators** group. Built-in Windows accounts are always allowed in their role: the built-in Administrator (in any language) and the setup accounts `defaultuser0`–`defaultuser2` also as administrators; Guest, DefaultAccount, WDAGUtilityAccount, `kioskUser0` and `WsiAccount` (Web sign-in) only as standard users. Another account that only carries a built-in name, such as a second `Administrator`, is allowed only as a standard user. The account your Windows LAPS policy manages on the device — with automatic account management `WLapsAdmin` or your own name or prefix, otherwise the account named in **Administrator Account Name** — is allowed as an administrator without an entry once Windows LAPS has set its password; the agent checks this on the device at every scan. An account your own script creates for Windows LAPS is reported until then, so keep its entry if the script runs late in the enrollment. Accounts that Windows LAPS renamed aside (`WLapsDefuncted…`) or left behind (`WLapsPending…`) are still reported. Entries support wildcards — `*` matches any sequence of characters, `?` exactly one (e.g. `adm-*` for generated admin accounts); matching is case-insensitive and covers account names and profile folders. Disabled accounts are checked as well (a dormant account can be re-enabled after enrollment), and every account's membership in the local **Administrators** group is reported — an unexpected account with admin membership raises the finding's confidence. Feeds the ANALYZE-ID-002 rule. |
| Software Inventory & Vulnerability Analyzer | Disabled | Collects installed software at start and completion, detects during-enrollment deltas, and correlates against NVD CVEs, CISA KEV, MSRC, and FIRST EPSS exploitation scores. Feeds the [Software Inventory & Vulnerabilities](../portal-guide/software-inventory-and-vulnerabilities.md) views, the dashboard's **Vulnerabilities** card and ANALYZE-ID-003. |
| Integrity Bypass Analyzer | Enabled | Detects Windows 11 installations whose hardware gates were bypassed — LabConfig TPM / Secure Boot / CPU / RAM / disk bypass keys, the MoSetup upgrade flag, and the PC Health Check eligibility override — and flags suspicious post-OOBE `SetupComplete.cmd` / `ErrorHandler.cmd` scripts. Findings are correlated with the device's current TPM and Secure Boot state. |
| Detect OOBE Console Access (Shift+F10) | Enabled | Flags an interactive command prompt opened during enrollment — the classic Shift+F10 OOBE bypass — as a Warning event with the process signature; a startup scan of the `cmd.exe` prefetch artifact also covers a console opened before the agent was installed. Detection stops once the user's desktop arrives and is best-effort: it reports the console, it cannot block it. Disable only if your support staff knowingly use Shift+F10 during enrollment. |

### Diagnostics Package

| Setting | Default | Description |
| --- | --- | --- |
| Upload destination | Your own Azure Blob Storage | **Your own Azure Blob Storage** — agents upload via a Container SAS URL you provide; data never leaves your Azure tenant. **Hosted storage** (opt-in) — uploads to the built-in storage under a per-tenant prefix using short-lived (15 min), blob-scoped, write-only tokens minted per upload; no long-lived credentials. Switching destinations always requires an explicit admin action. |
| Blob Storage Container SAS URL | — | Only for the own-storage destination. Needs **Read, Write, Create** at container level. Stored securely in the backend, never sent to devices — agents request a short-lived upload URL per upload. The portal shows a green/amber/red expiry indicator for the SAS. |
| Upload Mode | Off | **Off** · **Always** · **On Failure Only** (recommended when storage cost matters). Any mode other than *Off* also enables [on-demand log collection](../portal-guide/session-details-and-diagnosis.md#on-demand-log-collection) from a running session's detail page; on-demand collection works in every enabled mode, including *On Failure Only*. In pre-provisioning (White Glove) scenarios, *Always* additionally uploads an intermediate package when the technician phase completes. |
| Additional Log Paths | — | Extra folders, files or wildcard patterns for the diagnostics ZIP, on top of the built-in collection and the platform-wide global paths — both are listed read-only above your own entries (the built-in list is collapsed; RealmJoin entries are collected only while the RealmJoin Watcher is enabled, the Device Preparation event log only on Device Preparation enrollments). A folder path collects every file in that folder. Environment variables are expanded; wildcards only in the last path segment; `%LOGGED_ON_USER_PROFILE%` targets the signed-in user's `AppData\Local`/`Roaming`; **Include Subfolders** collects recursively. Paths are validated against an agent-side allow-list of known log locations. Every package is [size-limited](../troubleshooting/diagnostics-and-log-collection.md#size-limits) (100 MB per file, 500 MB in total). |

### Unrestricted Mode *(Pro plan — on request)*

Relaxes the [Gather Rule guardrails](../rules/gather-rules.md#security-guardrails): any registry path, WMI query, and PowerShell/system command becomes available; file and diagnostics paths open up except `C:\Users` (always blocked for privacy). Dangerous operations (downloads, user creation, boot manipulation, persistence mechanisms) remain hard-blocked. Requires the Pro plan and platform-side activation before the toggle is visible; if the tenant leaves the Pro plan, the guardrails re-arm automatically.

## Maintenance

### Data Management

| Setting | Default | Description |
| --- | --- | --- |
| Data Retention Period | 90 days (7–90 Community, 7–365 Pro) | Sessions with their events, findings and hosted diagnostics packages are deleted automatically after this period, counted from each session's start. The minimum is 7 days; the maximum depends on your [plan](../plans.md) — 90 days on Community, 365 days on Pro. Values outside that range are rejected. The lifetimes of all other records: [Data Control, Retention & Backups](../trust/data-control-and-retention.md#how-long-data-is-kept). |
| Session Timeout | 5 hours (1–12) | *In Progress* sessions inactive past this threshold are reclassified from the evidence rather than blanket-failed: if Device Setup already finished they become **Awaiting User**, otherwise they eventually settle as **Incomplete** (a non-completion, **not** counted as a failure), and a session that later completes is reconciled to **Succeeded**. See [Sessions & Statuses](../concepts/sessions-and-statuses.md#timeouts-what-happens-to-stuck-sessions). Set it to match or slightly exceed your ESP timeout. |

### Danger Zone

| Action | Description |
| --- | --- |
| Offboard Tenant | **Deletes all tenant data** — sessions, events, rules, audit logs, configuration, and all member accounts — and signs you out. Your custom rules are kept for 90 days in case you return; what else outlives offboarding: [Data Control, Retention & Backups](../trust/data-control-and-retention.md#deleting-data). Requires typing `OFFBOARD` to confirm. |

### Delegated Access

| Setting | Description |
| --- | --- |
| Who can read this tenant | Every organization with delegated (MSP) read access to your tenant, with the people behind it. Self-service delegations can be ended here at once; operator-provisioned ones via support. While a Pro organization manages your tenant, your tenant is on Pro (badge "Pro (MSP)") — the section says so. |
| Tenants you manage (Pro) | Slot usage, the tenants you manage, single-use invitation links (valid 7 days), and which of your own members hold the read-only access. Removing or disabling a member under Access Management ends their access. Removing a tenant keeps its slot occupied for 24 hours. Reads into managed tenants draw on your own AI (MCP) budgets; every purchased slot beyond the two included extends them. See [Roles and Permissions](../concepts/roles-and-permissions.md#msp-fleet-access). |

### AI Integration

| Setting | Description |
| --- | --- |
| AI Integration | The MCP server URL for Claude, ChatGPT, VS Code, Cursor / Grok Build and other hosted assistants. Nothing to register; each user signs in with their own account. See [AI Integration (MCP)](../integrations/ai-integration-mcp.md#client-setup). |
| Registered AI clients | For Microsoft 365 Copilot and for an AI client your organization hosts itself. **Register Microsoft 365 Copilot** creates the registration and shows the values to enter at Microsoft; **Other client** takes the exact OAuth callback URL of a client you host. One registration per tenant, more on request; deleting it stops that client's sign-ins within about a minute. Tenant Admins only. See [AI Integration (MCP)](../integrations/ai-integration-mcp.md#registered-ai-clients). |

## Reporting

| Page | Description |
| --- | --- |
| MCP Usage | Usage reporting for the [AI integration (MCP)](../integrations/ai-integration-mcp.md) — your own request volumes against both quota budgets and, for tenant admins, the organization budget by account. Budgets extended by purchased delegation slots show the breakdown. Visible when MCP access is enabled. |
