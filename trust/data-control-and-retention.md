---
type: Reference
timestamp: 2026-12-03T00:00:00.000Z
description: >-
  What is collected, what you control, how long each kind of record is kept and
  what is backed up — on one page, with links to the details.
tags:
  - privacy
  - retention
  - deletion
  - backups
  - data-control
  - trust
---

# Data Control, Retention & Backups

**Last reviewed: 3 December 2026 · Next review: 1 March 2027.**

This page answers four questions in one place: what Autopilot Monitor collects, what you control, how long it is kept, and what is backed up. Each section links to the page with the details.

It is a technical description, not a contractual commitment. The binding documents are the [Terms of Use](https://www.autopilotmonitor.com/terms), the [Privacy Policy](https://www.autopilotmonitor.com/privacy) and the [Data Processing Agreement](../legal/data-privacy-agreement-dpa/README.md).

## At a glance

| Data | Collected | Your control | Kept for | Backed up |
| --- | --- | --- | --- | --- |
| **Enrollment telemetry** — technical enrollment signals, findings and the statistics computed from them | While the agent monitors an enrollment | Retention period, deleting sessions, offboarding | Your retention period, 90 days by default | No |
| **Optional collection** — location, analyzers, watchers, your own gather rules | Per setting | One setting each | Your retention period | No |
| **Diagnostics packages** | Off by default | Upload mode and destination | Your own storage: your storage's rules. Hosted storage: deleted with their session | No |
| **Configuration, roles and your custom rules** | When you change them | Settings, offboarding | Until you offboard | Daily, each backup kept 90 days |
| **Audit log** | For every administrative action | — | 180 days, or your retention period if longer | No |
| **What you send us** — support reports, feedback, rule submissions | Only when you send it | You choose the content | See [How long data is kept](#how-long-data-is-kept) | Feedback only |

## What is collected, and what you switch

The agent always records technical enrollment signals: how the enrollment progresses, and the device context needed to diagnose it. It does not record what the user does on the device. The full answer is in [What data does the agent collect?](security-faq.md#what-data-does-the-agent-collect-from-an-enrolling-device)

Everything beyond that has its own setting, under **Configuration → Agent** in the portal:

* **Agent Settings** — **Geo-Location Detection**, which is on by default, and the optional collectors. Switching geolocation off stops the location lookup and the record of the device's public IP address. See [Is the device's IP address stored?](security-faq.md#is-the-devices-ip-address-stored)
* **Agent Analyzers** — optional checks, each with its own switch.
* **Diagnostics Package** — whether log packages are collected, and whether they go to your own Azure storage or to hosted storage.
* **Your own [gather rules](../rules/gather-rules.md)** — collect more, within guardrails built into the agent.

Every setting with its default: [Settings Reference](../reference/settings.md#agent).

## Where it goes

Your data is stored in Azure **Germany West Central** and is not replicated to another region. It leaves the service only through destinations you set up: your own diagnostics storage, notification channels, push notifications, and AI assistants your users connect through MCP. The geolocation lookup is the one outbound request that is on by default. [Data Flows & External Services](data-flows.md) lists every connection.

Who else may read your data is also your decision:

* **Delegated (MSP) access** is read-only and appears in your audit log. You can end it at any time. See [Delegated (MSP) access](security-faq.md#delegated-msp-access).
* **AI assistants (MCP)** reach only accounts that hold a role in your tenant. Disabling or removing a member under Access Management ends its portal and MCP access together; on request, MCP can also be blocked for single accounts that keep their portal access, or switched off for your whole organization. See [AI Integration (MCP)](../integrations/ai-integration-mcp.md#prerequisites).

## How long data is kept

You set the retention period under **Configuration → Maintenance → Data Management**: 90 days by default, 7 to 90 days on Community, 7 to 365 days on Pro and during a Pro trial. It counts from the start of each session. A recurring cleanup deletes expired sessions together with their events, findings, statistics and hosted diagnostics packages.

When Pro or a Pro trial ends, the Pro limit keeps applying for 30 days. After that, data older than 90 days is deleted.

The records around your enrollment data have their own lifetimes:

| Record | Kept for |
| --- | --- |
| Deletion manifests (they make a deleted session restorable) | **30 days** |
| Audit log of administrative actions | **180 days**, or your retention period if longer (up to 365 days) |
| Operational events (platform health, security signals) | **90 days** |
| Portal sign-in activity and usage counters | **90 days** |
| Aggregated statistics | **180 days** |
| Distress reports (agent emergency channel) | **14 days** |
| Backups of platform configuration | **90 days** |
| Your custom rules after offboarding | **90 days**, then deleted |
| Rule submissions | Withdrawn: **30 days**. Declined: **90 days** after the decision. Accepted: kept as the record of where a community rule came from |
| Bootstrap codes | Deleted **7 days** after they expire |
| Pairing codes for push notifications | Short-lived, **measured in minutes**, and usable once |
| Devices paired for push notifications | Until removed — paused after **about a month** without the owner's portal sign-in, deleted when the owner stays away for **a few months**, and removed when the owner loses the Admin or Operator role |
| *Notify me when done* watches | Until they fire — **a couple of days** at most, **about a month** on a sealed pre-provisioned session |
| History of received pushes | **On the paired device only**, for the period set there |
| Support reports | No time limit; removed when you offboard |
| Product feedback | No time limit; kept after offboarding until you ask for its removal |

## Deleting data

**Sessions.** A Tenant Admin with [Admin Mode](../concepts/roles-and-permissions.md#admin-mode) on deletes sessions from the dashboard, one at a time or up to 100 at once. If a session was deleted by mistake, the platform operators can restore it on request within 30 days. A hosted diagnostics package cannot be restored.

**Offboarding.** A Tenant Admin can [offboard](../reference/settings.md#danger-zone) the tenant at any time. That deletes your sessions, configuration, roles, audit log and everything else stored for your tenant. A few platform records outlive it and age out within 90 days, among them backups, operational events and the archive of your custom rules. A record that the offboarding took place is kept. Product feedback you sent, with the name of the person who sent it, is kept until you ask us to remove it.

How deletion works step by step: [What actually happens when data is deleted?](security-faq.md#what-actually-happens-when-data-is-deleted)

## Backups

* **Important platform configuration** — settings, roles and rules, including your custom rules — is backed up daily. Each backup is kept for 90 days, in the same region.
* **Deleted files** — backups, deletion manifests, diagnostics packages — stay recoverable by the platform operators for a short time afterwards, as a safeguard against mistakes.
* **Session and event telemetry is not backed up.** Autopilot Monitor is a monitoring system, not a system of record; the next enrollment produces fresh data.
* **A deleted session** can be restored for 30 days from its deletion manifest, as described above.
* **Restores** are an operator action, not a portal feature.
* **Storage is locally redundant** within Germany West Central. There is no failover to another region; see [What we do not do (yet)](security-faq.md#what-we-do-not-do-yet).

## Community rules

Your custom rules stay in your tenant. A rule reaches the community rule pool only when a Tenant Admin submits it from the portal and grants the licence for it. Submissions are reviewed, credited anonymously unless you choose otherwise, and can be withdrawn while they are pending. See [Contribute a Rule](../rules/contribute-a-rule.md).

After offboarding, your custom rules are kept for 90 days so they can be restored if you return, then deleted. They never enter the pool from there. Ask us and they are removed earlier.

## Citations

* [Security & Privacy FAQ](security-faq.md) — how deletion works, tenant isolation, encryption and contracts.
* [Data Flows & External Services](data-flows.md) — every outbound connection and what it carries.
* [Settings Reference](../reference/settings.md) — every setting with its default.
* [Contribute a Rule](../rules/contribute-a-rule.md) — submitting rules to the community pool.
* [Data Processing Agreement](../legal/data-privacy-agreement-dpa/README.md) — the binding terms for processing on your behalf.
