---
type: Concept
tags: [architecture, agent, telemetry]
description: >-
  The architecture of Autopilot Monitor — five components, one enrollment
  session, how telemetry flows from device to dashboard, and the supported
  scenarios.
---

# How Autopilot Monitor Works

Autopilot Monitor turns a Windows Autopilot enrollment from a black box into a live, analyzable timeline. The overview shows what talks to what: the device reports during enrollment, admins and AI assistants read the results, and every device and user is validated against your own tenant.

<figure><img src="../.gitbook/assets/architecture-overview.svg" alt="Autopilot Monitor architecture: Microsoft Intune in the customer tenant deploys the agent to the Autopilot device; the device sends enrollment telemetry to the Autopilot Monitor service in Microsoft Azure (telemetry ingest, analysis, storage, portal and AI access); the service validates devices and users against the customer's Entra ID; admins use the portal at www.autopilotmonitor.com and AI assistants connect through the MCP server; the service pulls public CVE data and sends alerts to Teams, Slack, Discord, a webhook, or as push notifications to paired phones and browsers"><figcaption><p>Devices report during enrollment, admins and AI assistants read the results, and the service validates devices and users against your own tenant — there are no servers to run on your side.</p></figcaption></figure>

Five components work together:

| Component | Where it runs | What it does |
| --- | --- | --- |
| **Bootstrap script** | On the device, via Intune | A PowerShell platform script that safely installs the agent — only on devices that are actually enrolling right now |
| **Monitoring agent** | On the device, during enrollment | A lightweight .NET application that collects enrollment telemetry in real time and removes itself when enrollment completes |
| **Backend** | Cloud (Azure) | Receives, validates, and stores telemetry; runs the analyze-rule engine against every session |
| **Web portal** | Browser | Live dashboard, session timelines, rule findings, fleet analytics, and all configuration |
| **MCP server** | Cloud (Azure), optional | Lets AI assistants such as Claude, ChatGPT, Microsoft 365 Copilot or GitHub Copilot in VS Code query your enrollment data read-only, with access following your portal role; see [AI Integration (MCP)](../integrations/ai-integration-mcp.md) |

## The flow of an enrollment

```mermaid
sequenceDiagram
    participant Intune
    participant Device as Device (OOBE)
    participant Agent
    participant Backend
    participant Portal

    Intune->>Device: Autopilot enrollment starts,<br/>platform script delivered
    Device->>Device: Bootstrap script runs guards,<br/>installs agent
    Agent->>Agent: Backfill: read IME logs from T=0
    Agent->>Backend: Register session<br/>(authenticated with MDM device certificate)
    Backend->>Portal: Session appears live on the dashboard
    loop During enrollment
        Agent->>Backend: Stream events: ESP phases, app installs,<br/>scripts, policies, performance, security posture
        Backend->>Backend: Analyze rules evaluate the session
        Backend->>Portal: Live timeline + rule findings
    end
    Agent->>Backend: Enrollment complete — final upload
    Agent->>Device: Self-destruct (agent removes itself)
```

1. **Intune delivers the bootstrap script** as a platform script early in the enrollment. The script runs a series of safety guards and only installs the agent on a device that is genuinely mid-enrollment — already-provisioned devices are skipped silently, so the script is safe to assign broadly. See [Deploy the Agent](deploy-the-agent.md).
2. **The agent starts and backfills the timeline.** The Intune Management Extension (IME) has been logging since the first second of enrollment — before the agent existed on the device. The agent reads those logs from byte zero, so nothing that happened before its installation is lost. From then on it streams new activity in real time. See [Agent Lifecycle & Security](../concepts/agent-lifecycle-and-security.md).
3. **The backend validates and analyzes.** Every upload is authenticated with the device's MDM client certificate, and data is only accepted for devices registered in your Autopilot tenant (the consent gate you enable during [Portal Setup](portal-setup.md)). Analyze rules evaluate each session automatically and produce findings with explanations and remediation steps.
4. **You watch it live in the portal.** The session appears on the dashboard seconds after the agent starts. The timeline shows ESP phases, every app install with its outcome, scripts, policies, and any rule findings — while the device is still sitting at the Enrollment Status Page.
5. **The agent removes itself.** Once enrollment completes, the agent performs a final upload, optionally collects a diagnostics package, and self-destructs. Only a small registry marker remains, which prevents the agent from ever being installed on that device again.

## Supported enrollment scenarios

Autopilot Monitor covers the full breadth of Intune Windows enrollment — for **Microsoft Entra joined** and **Hybrid joined** devices alike:

| Scenario | Notes |
| --- | --- |
| **Autopilot user-driven** | Fully supported, Entra join and Hybrid join. Hybrid specifics (late device registration, Account Setup waits) have dedicated detection rules and [troubleshooting guides](../troubleshooting/hybrid-join-late-device-registration.md). |
| **Autopilot pre-provisioning** (White Glove) | Fully supported, including the technician flow before resealing. |
| **Autopilot self-deploying / kiosk** | Fully supported. |
| **Autopilot Device Preparation** | Supported, including [device association](autopilot-device-preparation.md#device-association) as a validation method. The recommended agent delivery is the MSI line-of-business app; the platform script works too but starts later. See [Autopilot Device Preparation](autopilot-device-preparation.md). |
| **Windows 365 Cloud PCs** | Supported as an opt-in per tenant; see [Windows 365 Cloud PCs](windows-365-cloud-pcs.md). |

## Design principles

* **Temporary by design.** The agent exists only for the duration of the enrollment. It is not a permanent management agent, does not persist across the device's life, and leaves the device the way Autopilot intended it.
* **Consent-gated.** No data is accepted by the backend until a Tenant Admin explicitly enables Autopilot Device Validation — and even then, only for devices registered in your own Intune tenant.
* **Authenticated end to end.** The agent authenticates with the device's MDM client certificate over TLS; agent binaries are SHA-256-verified at download and at runtime.
* **Analysis built in.** You don't just get raw logs — every session is evaluated by [analyze rules](../rules/overview.md) that turn signals into findings with concrete remediation guidance.

## Where to go next

Continue with [Requirements & Access](requirements-and-access.md) to get your tenant set up.
