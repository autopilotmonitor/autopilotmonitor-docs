---
type: Concept
tags: [roles, permissions, rbac]
description: >-
  Who can see and do what in the portal: Tenant Admin, Operator and Viewer
  roles, roles from Entra app roles, members without a role, push
  notifications, Admin Mode and MSP fleet access.
---

# Roles & Permissions

Access to the portal is controlled by role-based permissions. Everyone signs in with their Microsoft Entra ID account; what they see is determined by the role assigned within Autopilot Monitor.

## Tenant roles

| Role | Permissions |
| --- | --- |
| **Tenant Admin** | Full access to all tenant configuration, sessions, diagnostics, and settings. Manages team members via **Settings → Access Management**, can enable **Admin Mode** for destructive operations. The **first member of the organization to sign in** is automatically granted this role; a guest account never is. |
| **Operator** | Day-to-day monitoring role: views sessions and analytics, sees the tenant's settings read-only (secrets are redacted, and there are no save controls), manages Bootstrap Tokens (if granted), executes device actions such as on-demand log collection, and can report sessions and submit diagnostic files to support. Configuration changes, member management, validation gates, and offboarding remain with Tenant Admins. Cannot enable Admin Mode and cannot perform destructive operations such as deleting sessions. |
| **Viewer** | Read-only role: sees everything in the portal — sessions, session details, rules, analytics, settings (secrets redacted), and reports — but cannot change anything or trigger actions. Ideal for auditors, security reviewers, or stakeholders who need full visibility without any write access. |
| **Member (no role)** | Only sees the **Progress Portal** — a simplified view for tracking a specific device by serial number. No access to session details, diagnostics, or configuration. Ideal for helpdesk staff or on-site technicians who just need to answer "how far along is this device?" |

Every member with a role can send feedback to the Autopilot Monitor team from the help menu (**? → Send feedback**).

Team members are added by UPN under **Settings → Access Management**. The list shows one line per member and filters by role; click a member to change the role or to disable or remove the entry.

A member entry belongs to the account that first signs in with it. If an account is deleted and re-created under the same name, the new account gets nothing from the old entry and is asked to have itself added again; add the member again, and the entry belongs to the new account. Renaming an account in Entra keeps its access: once it has signed in before, its roles move to the new name at its next sign-in, and the audit log shows the change with the previous name. A role given to the old name after the account last signed in with it, or raised or re-enabled there, does not move; it stays with that name until an administrator assigns it again. A rename alone therefore never ends access: disable or remove the member, or the account in Entra. The same page adds a **service principal** (an application in your tenant, by its application ID) for unattended automation over the [MCP integration](../integrations/ai-integration-mcp.md#service-principals-and-automation); a service principal is always a Viewer. The same entry admits an app of your own that signs users in and sends their tokens ([Your own app on behalf of users](../integrations/ai-integration-mcp.md#your-own-app-on-behalf-of-users)). Only an app added this way is accepted. Each person still needs their own role, and through the app they can only read, whatever that role is.

## Roles from Entra app roles

Instead of adding each member under Access Management, you can assign the roles in Microsoft Entra, to users or to whole groups. This is off by default: ask [support](../legal/support-and-service-level.md#how-to-reach-us) to turn it on for your tenant. Once it is on, **Settings → Access Management** says so above the member list.

To assign a role, open the **Autopilot Monitor** enterprise application in the Microsoft Entra admin center, go to **Users and groups → Add user/group**, and pick the users or groups and the role **Admin**, **Operator** or **Viewer**.

* **Groups need Microsoft Entra ID P1 or P2.** Only direct members of an assigned group get its role; members of a group nested inside it do not.
* **Changes apply at the next sign-in.** A role added or removed in Entra reaches the portal when the person signs in again.
* **The highest role counts** when someone holds several, for example through two groups.
* **An entry under Access Management takes precedence.** It sets the role whatever Entra assigns, and a disabled entry blocks access. Use it to give one person a different role than their group, or to shut them out.
* **People with an app role are not listed** under Access Management unless they also have an entry there.
* **Some things still need an entry:** letting an Operator manage bootstrap tokens, and delegated (MSP) access to managed tenants. An Admin from an app role manages bootstrap tokens without one.
* **Assigning roles does not limit who can sign in.** Members of your organization without a role still reach the Progress Portal. To admit only assigned users, set **Properties → Assignment required? = Yes** on the enterprise application; then members you added under Access Management need an assignment too.

## Push notifications

**Admins and Operators** can pair their own phones and browsers for [push notifications](../integrations/push-notifications.md) and use **Notify me when done** on a running session — whether their role comes from the member list under **Settings → Access Management** or from [Entra app roles](#roles-from-entra-app-roles).

* A **Tenant Admin** adds the Push channel that turns push on, sees every paired device of the tenant under **Push devices**, and can rename or remove any of them. Everyone else sees, renames and removes their own devices.
* **Viewers** and **members without a role** cannot pair devices.
* **Delegated (MSP) access** does not include push yet: the button does not appear on sessions of tenants you manage.
* Removing, disabling or demoting a member below Operator removes their paired devices at once. For a role assigned through Entra app roles, this happens when the member's next sign-in no longer carries the role.

## Admin Mode

Admin Mode is a safety toggle that gates destructive operations. It is only available to Tenant Admins and must be explicitly enabled before any destructive action — preventing accidental deletions during normal day-to-day use.

**How to enable:** click the **gear icon** in the top navigation bar and toggle **Admin Mode** under *Administration*. The toggle turns amber and shows **ON** while active.

| Action | Location | Description |
| --- | --- | --- |
| **Delete Session** | Dashboard → Actions column | Deletes a session and all its event data; the platform operators can restore a session deleted by mistake within 30 days, on request. The Actions column only appears while Admin Mode is on. Use the **Select** button above the list to pick several sessions and delete them (or block their devices) in one step — at most 100 per action; deleting more than 10 at once requires typing `DELETE`. |
| **Mark as Failed** | Session detail page | Manually fails a stuck *In Progress*/*Pending* session that will never complete on its own. |
| **Mark as Succeeded** | Session detail page | Manually completes a session; also signals a still-running agent to finish up and clean the device. |

{% hint style="info" %}
Admin Mode is **not persistent** — it lives in the browser's local storage and resets when browser data is cleared. Keep it off unless you are actively performing administrative actions.
{% endhint %}

## MSP / fleet access

For managed service providers, Autopilot Monitor supports **delegated administration**: a delegated admin manages a defined set of customer tenants and gets a **Fleet** view with the same analytics (Fleet Health, Software, Geographic Performance, SLA, Usage) scoped across exactly those tenants — never more.

Delegated administration is a **Pro-only** capability: the managing (MSP) tenant must be on the [Pro plan](../plans.md). The managed customer tenants can start on any plan, including Community — if the managing tenant is not on Pro, the delegated scope is empty and no customer data is accessible. Pro includes **two managed tenants**; additional managed tenants can be purchased as add-ons, and every additional slot also extends your organization's and your accounts' AI (MCP) budgets. A pending invitation and a recently removed tenant (24 hours) each keep their slot.

**Managed tenants are on Pro.** A tenant managed by an organization on the Pro plan gets the Pro capabilities for as long as the delegation lasts — its plan badge reads **Pro (MSP)**, also when the tenant has a Pro plan of its own. Conferred Pro does not include delegated administration itself: a managed tenant cannot invite or manage tenants unless it is on Pro in its own right. When the delegation ends, the tenant returns to its own plan; a tenant that had raised its data retention keeps the Pro limit for another 30 days before the Community limit applies (see [How long data is kept](../trust/data-control-and-retention.md#how-long-data-is-kept)). A trial of the managing organization does not upgrade its customers.

How the model protects the customer:

| Guarantee | What it means |
| --- | --- |
| **Read-only access** | Delegated principals can view sessions, events, and analytics across their assigned tenants. Write and destructive operations are structurally unavailable — there is no path for a delegated principal to change configuration, delete sessions, or run device actions in a customer tenant. |
| **Secrets redacted** | Configuration is visible in redacted form: secrets such as SAS URLs, tokens, and webhook credentials are never exposed to a delegated reader. |
| **Customer-visible audit trail** | Every grant and revoke of delegated access is written to the audit log of the **managed customer tenant**, not the MSP's own tenant — so the customer can always see who was given access to their data, and when. |
| **AI usage is the manager's own** | MCP requests a delegated admin makes into a managed tenant count against the **managing organization's** own MCP budgets — never against the customer's. A managed tenant is never slowed down or blocked by its manager's AI usage. See [AI Integration (MCP)](../integrations/ai-integration-mcp.md#rate-limits-and-usage-plans). |

### Setting it up yourself

A Pro tenant manages its delegations under **Settings → Tenant → Delegated Access**:

1. **Invite a customer.** Create an invitation link (valid 7 days, works once) and send it to an administrator of the customer tenant. Nothing is granted until they accept.
2. **The customer accepts.** Their tenant administrator opens the link, sees exactly what is granted (read-only, secrets redacted, AI usage on the manager's own budget) and confirms. The grant appears in their audit log immediately.
3. **Assign your team.** Pick which members of your own tenant (Access Management) may read the managed tenants — always read-only. Removing or disabling a member under Access Management ends their access; after re-enabling, assign them again.
4. **Remove a tenant.** Either side can end the delegation at any time; access stops immediately. The managing tenant's slot stays occupied for 24 hours after a removal, so a small allowance cannot be rotated through many customers.

Every tenant — including Community — sees under **Delegated Access** who can read it and can end a self-service delegation itself. Delegations provisioned by the platform operators are listed there too; contact support to change those.

{% hint style="info" %}
For the deeper explanation of tenant isolation and how delegated scopes are enforced, see [Trust & Security](../trust/security-faq.md).
{% endhint %}
