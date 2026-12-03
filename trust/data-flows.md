---
type: Reference
tags: [security, privacy, data-flows, architecture, trust]
timestamp: 2026-12-03
description: >-
  Where data actually travels when you use Autopilot Monitor — what the service
  stores, what it only reads from, and which connections exist because you
  configured them.
---

# Data Flows and External Services

**Last reviewed: 3 December 2026 · Next review: 2 March 2027.**

A technical map of every outbound connection Autopilot Monitor makes, grouped by what actually happens to your data. Read the groups carefully — they are not equivalent, and most of them carry no customer data at all.

{% hint style="info" %}
This page describes the architecture. The **data processing agreement** is the authoritative document for the contractual side — which parties are engaged, on what terms, and how changes are handled. It is [published](../legal/data-privacy-agreement-dpa/README.md) and applies to every tenant; its [list of sub-processors](../legal/data-privacy-agreement-dpa/list-of-sub-processors.md) names the parties engaged. See also the [Security & Privacy FAQ](security-faq.md#can-i-get-a-data-processing-agreement-dpa--avv).
{% endhint %}

## 1. Where your data is stored

| Service | Role | Data | Location |
| --- | --- | --- | --- |
| **Microsoft Azure** | The platform itself — compute, storage, real-time messaging, container hosting, operational telemetry | All customer data: sessions, events, configuration, audit logs, backups, and any hosted diagnostics | **Germany West Central** (portal front-end static assets: West Europe) |

That is the whole of it as far as the product is concerned: nothing in the platform is wired to copy telemetry to an analytics platform, a CRM, an error tracker, or an AI provider. Every other connection on this page is a message about the service, public reference data read inbound, a lookup in your own tenant, or a destination you configure. Access by the people operating the service — for support, incident handling, and platform analysis — takes place under the platform roles described in the [Security & Privacy FAQ](security-faq.md#identity-and-access) and the terms of the data processing agreement.

## 2. Messages the service sends

Used to deliver messages *about* the service. **None of them carries enrollment telemetry.**

| Service | When it is used | What it receives |
| --- | --- | --- |
| **Mailchimp Transactional (Mandrill)** | The welcome message sent when a tenant is activated, the farewell message sent after a tenant is offboarded, and operator alerts sent to the platform operators' own mailbox | The recipient administrator's email address and the tenant's domain name; for an operator alert, the operator's address, the event type, severity, a short message and, where one applies, the tenant. Open and click tracking is disabled |
| **Web push services** (Apple, Google, Microsoft, Mozilla) | Operator alerting on devices the platform operators paired themselves | An end-to-end encrypted alert — event type, severity and the tenant it concerns — that only the paired device can read, plus delivery metadata. No device data, no enrollment telemetry, no personal data |

E-mail alerts are reserved for the platform operators: tenant administrators cannot set up an e-mail channel. There is no other mail service in the product.

## 3. Data the service reads in — nothing goes out

Public reference data is pulled *from* these sources to enrich your view. **Nothing about your environment is sent to them.** Your software inventory is never uploaded for lookup; program names are matched inside the backend against a downloaded copy of the public data. Two lookups carry a query, and both carry public identifiers only.

| Source | Purpose |
| --- | --- |
| **National Vulnerability Database (NVD)**, NIST | CVE records and the CPE product dictionary for vulnerability correlation. The dictionary is downloaded as a whole; a CVE lookup names a public product identifier (for example `cpe:2.3:a:mozilla:firefox`) — never a device, a tenant, or an inventory entry. This product uses the NVD API but is not endorsed or certified by the NVD. |
| **CISA Known Exploited Vulnerabilities (KEV) Catalog** | Which vulnerabilities are actively exploited in the wild. |
| **Microsoft Security Response Center (MSRC)** | Microsoft-specific vulnerability details. |
| **Exploit Prediction Scoring System (EPSS)**, FIRST.org | The likelihood that a known vulnerability is exploited in the wild. The lookup sends public CVE identifiers held in the shared, tenant-agnostic reference cache — never a device, a tenant, or an inventory. |

## 4. Lookups inside your own tenant

The service queries **Microsoft Graph in your tenant** to verify that a device reporting telemetry really is one of yours, through the validation methods you enable (Autopilot registration, corporate identifiers, device association, and with an add-on permission the Windows 365 Cloud PC inventory or the device's Intune enrollment), and to resolve friendly names for scripts and applications. When the Autopilot registration admits a device, the session keeps what Intune records for it: group tag, purchase order identifier, Autopilot device name, object ID, and whether a user is assigned, never the user's name. This reads your own directory; it discloses nothing to anyone else. See [Optional Graph Permissions](../reference/optional-graph-permissions.md) for what is required and what is optional.

## 5. Destinations you choose

These connections exist **only because someone configured them**. They point at systems you nominate, and you can remove them at any time.

| Destination | When it applies | What is sent |
| --- | --- | --- |
| **Your own Azure storage account** | Diagnostics upload with the default `CustomerSas` destination | The diagnostics package — agent logs and state, IME logs, session info, RealmJoin logs when that watcher is enabled, plus the additional log paths your administrators configure. This is the default: the payload never reaches our infrastructure. |
| **Microsoft Teams, Slack, Discord, or a generic webhook endpoint** | Notification channels you configure | Alert payloads — session, device, and finding details. Webhook targets pass an SSRF guard before any request is made. |
| **Push notifications to paired devices** — through the push service of each device's platform (Apple, Google, Microsoft, Mozilla) | A Push channel your Tenant Admin adds; devices your Admins and Operators pair | Lock-screen details of an alert — event, result, device name, masked serial, a portal link — encrypted end to end; the push service relays ciphertext and sees only delivery metadata. See [Push Notifications](../integrations/push-notifications.md#security-and-conditional-access). |
| **Your AI assistant** | If a user connects an AI client through the [MCP integration](../integrations/ai-integration-mcp.md) | Whatever that assistant queries. The platform itself makes no AI calls; this transfer is initiated by your user, to your vendor, under your agreement with them. MCP access is limited to accounts that hold a role in your tenant — people, or a service principal your admin added as a read-only member and consented to in Entra. Disabling or removing a member ends its portal and MCP access together; on request, MCP can also be blocked for individual accounts that keep their portal access, or switched off for your whole organization. An app of your own that sends its users' tokens is accepted only after your admin has added it as a member, and people connecting through it can only read. |
| **IP geolocation service** (`ipinfo.io`, fallbacks `ifconfig.co` and Microsoft's Delivery Optimization geo endpoint) | Geolocation, a tenant setting that is **on by default** | The device's outbound connection reaches the service, which returns approximate location. The session stores country, region, city, and approximate coordinates (only the country when the Delivery Optimization fallback answers); the outbound IP is stored separately as a diagnostic event. Disable geolocation to stop this entirely — see the [Security & Privacy FAQ](security-faq.md#is-the-devices-ip-address-stored). |

{% hint style="info" %}
To eliminate group 5 entirely: leave diagnostics upload off or on `CustomerSas`, configure no notification channels, connect no AI assistant through MCP, and switch off geolocation. The service is fully functional with all of them disabled — only Geographic Performance goes dark, because it has nothing to plot.
{% endhint %}

# Citations

* [Security & Privacy FAQ](security-faq.md) — data residency, isolation, encryption, retention, and contracting.
* [Data Control, Retention & Backups](data-control-and-retention.md) — your controls, every retention period and the backup scope on one page.
* [Network Endpoints](../reference/network-endpoints.md) — the outbound hosts to allow on firewalls and proxies.
* [Notifications](../integrations/notifications.md) — configuring notification channels.
* [Push Notifications](../integrations/push-notifications.md) — pairing devices, what a push contains, and how it is encrypted.
* [Diagnostics & Log Collection](../troubleshooting/diagnostics-and-log-collection.md) — diagnostics upload modes.
