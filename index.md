---
okf_version: "0.1"
---

# Autopilot Monitor — Customer Documentation Bundle

Customer-facing product documentation for [Autopilot Monitor](https://www.autopilotmonitor.com), organized as an
[Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
knowledge bundle and published via GitBook at https://docs.autopilotmonitor.com.
Contributor-facing technical documentation lives in the main product repository (separate bundle).

# Getting Started

* [How Autopilot Monitor Works](getting-started/how-it-works.md) - Architecture in one page: on-device agent, backend, portal, and how telemetry flows.
* [Requirements & Access](getting-started/requirements-and-access.md) - Prerequisites, licensing, and who needs which permissions before onboarding.
* [Portal Setup](getting-started/portal-setup.md) - Tenant onboarding and admin consent in the portal.
* [Deploy the Agent](getting-started/deploy-the-agent.md) - Rolling out the agent with Intune (platform script bootstrap).
* [Windows 365 Cloud PCs](getting-started/windows-365-cloud-pcs.md) - Opt-in Cloud PC monitoring: dedicated validation method, deployment group, and what is covered.
* [Autopilot Device Preparation](getting-started/autopilot-device-preparation.md) - Device Preparation monitoring: MSI line-of-business delivery in the first phase, enrollment-time group scoping, Corporate Identifier validation.
* [Your First Monitored Enrollment](getting-started/your-first-monitored-enrollment.md) - Walkthrough of a first end-to-end monitored Autopilot enrollment.

# Concepts

* [Sessions & Statuses](concepts/sessions-and-statuses.md) - What a session is, every status it can take, how attempts group into a device journey, and how completion is decided.
* [Roles & Permissions](concepts/roles-and-permissions.md) - Portal roles, roles from Entra app roles (users or groups, on request), tenant scoping, and the permission model.
* [Agent Lifecycle & Security](concepts/agent-lifecycle-and-security.md) - How the agent installs, authenticates, runs, and removes itself.
* [Protective Limits](concepts/protective-limits.md) - The upload rate and event limits that pause or end a session's monitoring, how long downloads stay below them, and what you see when one applies.

# Portal Guide

* [Dashboard & Sessions](portal-guide/dashboard-and-sessions.md) - The main dashboard and session list.
* [Session Details & Diagnosis](portal-guide/session-details-and-diagnosis.md) - Timeline, events, rule findings, time attribution, device history, and diagnosing a single enrollment.
* [Progress Portal](portal-guide/progress-portal.md) - Real-time enrollment progress view for helpdesk and end users.
* [Fleet Health](portal-guide/fleet-health.md), [Geographic Performance](portal-guide/geographic-performance.md), [SLA Compliance](portal-guide/sla-compliance.md), [Usage Metrics](portal-guide/usage-metrics.md) - Fleet-wide analytics surfaces.
* [Software Inventory & Vulnerabilities](portal-guide/software-inventory-and-vulnerabilities.md) - Installed software and CVE exposure per enrollment.
* [Audit Log & System Health](portal-guide/audit-log-and-system-health.md) - Auditing portal actions and monitoring service health.

# Rules

* [How Rules Work Together](rules/overview.md) - Analyze rules vs gather rules and how they interact.
* [Analyze Rules](rules/analyze-rules/README.md) - Rule engine on session timelines: [concepts](rules/analyze-rules/concepts.md), [built-in rules reference](rules/analyze-rules/built-in-rules.md), [template rules](rules/analyze-rules/template-rules.md), [cookbook](rules/analyze-rules/cookbook.md).
* [Gather Rules](rules/gather-rules.md) - Collecting additional on-device data during enrollment.
* [IME Log Patterns](rules/ime-log-patterns.md) - Pattern matching on Intune Management Extension logs.

# Integrations

* [Notifications](integrations/notifications.md) - Notification channels (Teams, Slack, Discord, generic webhooks, push to paired devices) and rule-driven notifications.
* [Push Notifications](integrations/push-notifications.md) - End-to-end encrypted alerts and Notify me when done on paired phones and browsers: setup, what a push contains, the history on the device, security and Conditional Access.
* [AI Integration (MCP)](integrations/ai-integration-mcp.md) - Connecting AI clients to the read-only MCP telemetry server.

# Reference

* [Settings Reference](reference/settings.md) - Every tenant/portal setting explained.
* [Network Endpoints](reference/network-endpoints.md) - The outbound HTTPS (443) hosts to allow on firewalls, proxies, and gateways.
* [Optional Graph Permissions](reference/optional-graph-permissions.md) - Opt-in tenant-side Graph permission grants for optional features via appRoleAssignment, without changing the published app manifest.
* [Agent Command-Line Parameters](reference/agent-command-line.md) - Agent CLI switches.
* [Bootstrap Script & Tokens](reference/bootstrap-script-and-tokens.md) - Bootstrap deployment script and enrollment tokens.

# Trust & Security

* [Data Control, Retention & Backups](trust/data-control-and-retention.md) - What is collected, what the customer controls, every retention period and the backup scope on one page, linking to the detail pages; the single source for the retention table.
* [Security & Privacy FAQ](trust/security-faq.md) - Required and optional permissions at a glance, data residency, tenant isolation, encryption, retention and deletion, delegated (MSP) access, GDPR and contracts, and what the service deliberately does not do.
* [Data Flows & External Services](trust/data-flows.md) - Every outbound connection the service makes, grouped by what actually happens to customer data; the DPA remains authoritative for the contractual side.

# Troubleshooting & Support

* [FAQ](troubleshooting/faq.md) - Frequently asked questions.
* [Common Problems](troubleshooting/common-problems.md) - Known issues and how to resolve them.
* [Signed in, but only the Progress Portal](troubleshooting/progress-portal-only.md) - No portal role yet: how to get one, and what to do when nobody looks after Autopilot Monitor anymore.
* [App Registration Migration](troubleshooting/app-registration-migration.md) - Moving a tenant from the previous Entra app registration to the new one, and when the previous app can be deleted.
* [Enrollment Monitoring Is Interrupted](troubleshooting/enrollment-monitoring-interrupted.md) - Microsoft Entra rejects Autopilot Monitor's access to your tenant: what it means, how to restore access, and what to check afterwards.
* [Device Validation: Permission Missing](troubleshooting/device-validation-permission-missing.md) - Cloud PC or Intune Enrollment Validation is on without its optional Graph permission: what it means, and how to grant it or turn the validation off.
* [Diagnostics & Log Collection](troubleshooting/diagnostics-and-log-collection.md) - Collecting agent/device diagnostics for support.
* [Service Announcements](troubleshooting/service-announcements.md) - How service announcements reach the portal.

# Changelog

* [Agent Changelog](changelog/agent-changelog.md) and [Platform Changelog](changelog/platform-changelog.md) - Release history.

# Conventions for this bundle

* Every content page is a markdown file with YAML frontmatter; `type` is mandatory, `description` and `tags` are carried on all pages. GitBook uses the same frontmatter (`description`) for rendering.
* Keep `description` at 200 characters or fewer: GitBook shows it as the page subtitle and cuts it off at 200 characters, mid-word.
* Use standard **relative** markdown links between documents. Do NOT use the spec's `/`-prefixed bundle-absolute form — GitBook and GitHub resolve those differently and navigation breaks.
* `README.md` + `SUMMARY.md` are GitBook structure files (site entry point and table of contents); `index.md` (this file) and `log.md` are OKF reserved files and are intentionally NOT listed in `SUMMARY.md`, so GitBook does not publish them as pages.
* Record notable additions and changes in [log.md](log.md).
* This bundle is also the corpus behind the MCP server's `search_docs` tool. The corpus is built into the MCP container image, so a change here reaches AI clients only after the MCP server is redeployed. `https://mcp.autopilotmonitor.com/health` reports the commit of the bundle the running server was built from — compare it against this repository's `main` to see whether a redeploy is outstanding.
* The Trust & Security pages state what the service commits to. Changes to hosting region or topology, storage redundancy, encryption, retention caps, the authorization or delegation model, external services and data flows, notification providers, agent build and signing, backup scope, or a default that governs what is collected (geolocation, diagnostics upload destination, trace events) update [trust/security-faq.md](trust/security-faq.md), [trust/data-flows.md](trust/data-flows.md) and [trust/data-control-and-retention.md](trust/data-control-and-retention.md) in the same change, including the `timestamp` frontmatter and the visible "Last reviewed" line. Customer-visible changes there are also announced in [troubleshooting/service-announcements.md](troubleshooting/service-announcements.md). Phrase these pages durably rather than exactly — "short-lived, measured in minutes" instead of a specific TTL — so routine tuning does not invalidate a published statement.
