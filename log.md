# Log

## 2026-12-04

* **Update**: `integrations/ai-integration-mcp.md` — Microsoft 365 Copilot and Cursor / Grok Build join the supported clients (description, intro, *Ways to connect*, *Supported AI clients*), with a request form for an assistant that is not on the list; *Signing in*: the confirmation page and its cookie, and a box for it in the diagram; *If connecting fails*: two new cases (the AI client cannot sign in at all, the sign-in stops after the confirmation page); new section *Registered AI clients* with the Microsoft 365 Copilot guide, *Self-hosted AI clients* is now its subsection and keeps its anchor; *Protocol support*: a registered client covers Copilot, and a new table *Sign-in methods*.
* **Update**: `reference/settings.md` — AI Integration: the row *Registered AI clients* replaces *Self-hosted AI clients* and names both ways to register; the first row names Cursor / Grok Build.
* **Update**: `trust/security-faq.md` — *How does an AI assistant authenticate to the MCP server?*: the confirmation page, its cookie and the refused request for another server's token; Microsoft 365 Copilot signs in through a registration like a client the organization hosts itself. Last reviewed 4 December 2026.
* **Update**: `README.md`, `getting-started/how-it-works.md` — the lists of AI clients name Microsoft 365 Copilot, the README also Cursor / Grok Build.
* **Update**: `changelog/platform-changelog.md` — December 2026: Microsoft 365 Copilot, the confirmation before an AI assistant connects, Cursor / Grok Build.

## 2026-12-03

* **Update**: `integrations/ai-integration-mcp.md` — Prerequisites: an organization that uses Autopilot Monitor comes first, and every plan includes the AI integration within its usage limits; with MCP switched off, a connection attempt is refused with the recorded reason; new section *If connecting fails*: the sign-in works but the connection is refused (no role, wrong account, organization not set up yet, MCP blocked or switched off), and the AI client cannot reach the server after a quiet period.
* **Update**: `integrations/ai-integration-mcp.md` — Prerequisites: every account with a role can connect, and there is no separate MCP allow-list; a Tenant Admin ends access by disabling or removing the member entry, which ends portal access too; blocking MCP alone for single accounts and switching it off for the whole organization are on request. *Your own app on behalf of users* and *Protocol support* use the same wording.
* **Update**: `trust/security-faq.md`, `trust/data-flows.md`, `trust/data-control-and-retention.md` — who ends MCP access: disabling or removing a member ends portal and MCP access together; blocking MCP alone for single accounts and switching it off for a whole organization are on request. Last reviewed 3 December 2026.
* **Update**: `changelog/platform-changelog.md` — September 2026, *MCP access follows your tenant role*: blocking individual accounts is on request.
* **Update**: `trust/security-faq.md` — *What roles exist?*: a person's first platform or delegated role counts only for sign-ins after it was given; the portal picks it up by itself.
* **Update**: `concepts/roles-and-permissions.md` — a member entry belongs to the account that first signs in with it; a re-created account gets nothing from the old entry until it is added again; an account renamed in Entra keeps its roles under the new name, and the audit log shows the previous name; a role given to the old name after the account last signed in with it, or raised or re-enabled there, does not move; a rename alone never ends access.
* **Update**: `reference/settings.md` — Team Members & Roles: an entry belongs to the account; adding an existing member replaces the entry; a renamed member keeps it.
* **Update**: `trust/security-faq.md` — *How do portal users authenticate?*: roles are tied to the account's tenant ID and object ID, not just its name, and follow a rename; a role given to the old name after the account last signed in with it does not follow. Last reviewed 3 December 2026.
* **Update**: `changelog/platform-changelog.md` — December 2026: roles follow a renamed account; a member entry belongs to the account that first signs in with it.

## 2026-12-02

* **Update**: `concepts/roles-and-permissions.md` — new section *Roles from Entra app roles*: off by default and turned on by support; assigned to users or groups on the Autopilot Monitor enterprise application (groups need Entra ID P1 or P2, nested groups do not count); applies at the next sign-in; the highest role counts; an entry under Access Management takes precedence and a disabled entry blocks access; app-role members are not listed; bootstrap tokens for an Operator and delegated access still need an entry; roles do not limit who can sign in (Assignment required). The push section links the new section.
* **Update**: `reference/settings.md` — Access Management row *Entra app roles (on request)*.
* **Update**: `troubleshooting/progress-portal-only.md` — the Entra bullet links the new section and names nested groups.
* **Update**: `troubleshooting/app-registration-migration.md` — the app-role bullet links the new section.
* **Update**: `index.md` — the Roles & Permissions entry names Entra app roles.

## 2026-11-30

* **Add**: `trust/data-control-and-retention.md` — new page: what is collected, the settings that control it, where data goes, every retention period, deleting and offboarding, backups and community rules on one page, with links to the detail pages. The retention table moves here from the Security & Privacy FAQ.
* **Update**: `trust/security-faq.md` — retention, record lifetimes and backups shortened to an answer plus a link to the new page; backups are kept 90 days; custom rules are kept 90 days after offboarding and reach the community pool only when submitted; product feedback keeps the sender's name; the geolocation control is the tenant setting only, and the local network configuration stays part of the device context.
* **Update**: `trust/data-flows.md` — citation of the new page.
* **Update**: `reference/settings.md` — Geo-Location Detection without the ISP lookup; Data Retention Period names what is deleted and links the record lifetimes; Offboard Tenant names the 90-day rule archive.
* **Update**: `reference/agent-command-line.md` — `--disable-geolocation` removed; the tenant setting is the control.
* **Update**: `concepts/roles-and-permissions.md`, `portal-guide/dashboard-and-sessions.md` — a deleted session can be restored on request within 30 days; the 30-day retention grace after Pro links the new page.
* **Update**: `troubleshooting/faq.md` — offboarding links the new page.
* **Update**: `troubleshooting/service-announcements.md` — backups kept 90 days, custom rules reach the community pool only when submitted.
* **Update**: `SUMMARY.md`, `index.md` — the new page is listed first under Trust & Security and joins the trust-page maintenance rule.

## 2026-11-27 (2)

* **Update**: `reference/settings.md` — Local Admin Analyzer: the account the device's Windows LAPS policy manages (automatic account management or **Administrator Account Name**) is allowed as an administrator without an entry once Windows LAPS has set its password; an account a script creates for Windows LAPS is reported until then; `WLapsDefuncted…` and `WLapsPending…` accounts are still reported.
* **Update**: `rules/analyze-rules/built-in-rules.md` — ANALYZE-ID-002: the Windows LAPS account counts as allowed once Windows LAPS has set its password.
* **Update**: `changelog/agent-changelog.md` — November 2026: the account the Windows LAPS policy manages is no longer reported as an unexpected local administrator once Windows LAPS has set its password.
* **Update**: `changelog/platform-changelog.md` — November 2026: Settings → Agent Analyzers and the unexpected-local-admin finding explain the Windows LAPS account.

## 2026-11-27

* **Update**: `reference/network-endpoints.md` — the parent-domain hint says it does not cover the API host; the TLS inspection warning says why a `*.autopilotmonitor.com` rule and a trusted inspection CA are not enough.
* **Update**: `troubleshooting/common-problems.md` — *TLS inspection breaks agent authentication*: how it looks in the agent log, and the two hosts to exclude by name.
* **Update**: `changelog/agent-changelog.md` — November 2026: the agent log names the certificate issuer when TLS inspection blocks its connection, the cause of a failed update check and an undelivered error report.

## 2026-11-19

* **Update**: `troubleshooting/enrollment-monitoring-interrupted.md` — once the notice is shown, an agent ends monitoring at its next contact instead of retrying; an enrollment that ran during the interruption stays missing or incomplete; after a repair in the Entra admin center the notice goes away with **Detect existing access** or the next automatic check (up to about 2 hours), no longer with the next device; an agent installed after removing the app on purpose stops right after its first contact.
* **Update**: `concepts/agent-lifecycle-and-security.md` — the agent also ends monitoring when Microsoft Entra keeps refusing access to the tenant; cleanup follows the self-destruct setting.
* **Update**: `changelog/agent-changelog.md` — November 2026: the agent ends monitoring at its first contact while Entra refuses access to the tenant.
* **Update**: `changelog/platform-changelog.md` — November 2026: devices are turned away at once while access is interrupted and no longer listed as not registered.

## 2026-11-18

* **Update**: `concepts/protective-limits.md` — new row *Download progress*: every few seconds in almost every enrollment; once a session's downloads have run for a long time the agent reports their progress less often, so long downloads stay below the event limit; each download's first minute stays live, and the Download Progress panel and the event timeline say since when. The introduction no longer names a download as an example of a device that reaches the limit.
* **Update**: `portal-guide/session-details-and-diagnosis.md` — Downloads / Install Progress: the note in the Download Progress panel when progress is reported less often.
* **Update**: `index.md` — the Protective Limits entry names long downloads.
* **Update**: `changelog/agent-changelog.md` — November 2026: long downloads no longer pause monitoring; each download's first minute of progress stays live.
* **Update**: `changelog/platform-changelog.md` — November 2026: steadier download speed and a note when progress updates were reduced.

## 2026-11-16

* **Update**: `trust/security-faq.md` — new question *Which permissions does Autopilot Monitor need in my tenant?*: one table with every permission, its type, whether it is required or optional, what it is used for and who grants it (`User.Read` for sign-in and `DeviceManagementServiceConfig.Read.All` for device validation required, `CloudPC.Read.All`, `DeviceManagementManagedDevices.Read.All` and `DeviceManagementScripts.Read.All` optional add-on grants), where to check them in Entra, that the agent needs none, and the MCP permissions an app of your own holds; the device-validation answer links to it; reviewed 16 November 2026.
* **Update**: `getting-started/requirements-and-access.md` — requirements name the Entra role that approves the device-validation permission and link to the permissions table.
* **Update**: `index.md` — the Security & Privacy FAQ entry names the permissions table.

## 2026-11-12 (3)

* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — the report's headline counts software that has to be updated by hand; self-updating software is listed in a group of its own and left out of the Vulnerabilities tab by default (**Show** counts it in); shortened CVE lists per entry (*10 of 42*); **Not evaluated** with its reasons; what the tab's counts cover.
* **Update**: `portal-guide/dashboard-and-sessions.md` — the Vulnerabilities card counts software that has to be updated by hand and says when only self-updating software was found.
* **Update**: `rules/analyze-rules/built-in-rules.md` — ANALYZE-ID-003 fires on critical CVEs in software that has to be updated by hand; self-updating software does not trigger it.
* **Update**: `trust/data-flows.md` — program names are matched against a downloaded copy of the NVD product dictionary; the NVD and EPSS lookups carry public identifiers only; reviewed 12 November 2026.

## 2026-11-12 (2)

* **Update**: `portal-guide/dashboard-and-sessions.md` — a sixth stat card, **Vulnerabilities**: known exploited CVEs of the last 30 days, links to Software › Vulnerabilities, reads **Off** while the analyzer is off.
* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — the count on the Vulnerabilities tab; with the analyzer off both tabs say so and Tenant Admins can turn it on from there; the links from a session's Vulnerability Report and an app's detail page.
* **Update**: `reference/settings.md` — the analyzer also feeds the dashboard's Vulnerabilities card.

## 2026-11-12

* **Update**: `portal-guide/session-details-and-diagnosis.md` — **/** jumps to the event timeline search from anywhere on the session page, **Esc** clears it.
* **Update**: `changelog/platform-changelog.md` — November 2026: timeline search from the keyboard.

## 2026-11-11 (6)

* **Update**: `rules/analyze-rules/template-rules.md`, `rules/analyze-rules/built-in-rules.md` — the AutoLogon allow-list template ANALYZE-SEC-004 is removed.

## 2026-11-11 (5)

* **Update**: `changelog/agent-changelog.md` — November 2026: command prompts started by scripts are counted and reported as one script activity line per minute; script activity names the programs that started them; console warnings no longer show the command line of an unrelated program; a command prompt already open at agent start is reported with its owner.
* **Update**: `changelog/platform-changelog.md` — November 2026: fewer false Shift+F10 warnings.

## 2026-11-11 (4)

* **Update**: `changelog/agent-changelog.md` — November 2026: the agent removes itself at its next start when its session has been deleted; a pre-provisioned device starts a new session for its user phase.

## 2026-11-11 (3)

* **Update**: `concepts/agent-lifecycle-and-security.md` — the agent also removes itself when its session no longer exists (deleted, or removed by the retention period); a pre-provisioned device starting its user phase is monitored as a new session instead.
* **Update**: `concepts/sessions-and-statuses.md` — *Pending*: a session deleted before the user signs in means the user phase is monitored as a new session.

## 2026-11-11 (2)

* **Update**: `reference/optional-graph-permissions.md` — troubleshooting: script names are cached for about a week, so a renamed script can show its old name that long.

## 2026-11-11

* **Update**: `getting-started/portal-setup.md` — once the setup is complete, **Go through the steps again** in the setup guide starts it at step 1 with the tenant's current settings.

## 2026-11-10 (3)

* **Update**: `changelog/agent-changelog.md` — November 2026: fix for rare cases in which the agent stayed on the device until the next restart; a collector that hangs while the agent stops no longer blocks the diagnostics upload and the cleanup.
* **Update**: `changelog/platform-changelog.md` — November 2026: fix for the Teams workflow hint in the channel editor.

## 2026-11-10 (2)

* **Update**: `getting-started/portal-setup.md` — the setup guide's one-click manufacturers: Samsung instead of Getac.

## 2026-11-10

* **Update**: `getting-started/portal-setup.md` — the setup guide takes a few minutes, Intune included.
* **Fix**: `troubleshooting/faq.md` — *Is Autopilot Monitor free?*: the Pro plan is available, no longer announced.
* **Fix**: `integrations/notifications.md` — Teams Workflow webhook: the current path is **More options (…)** next to the channel → **Workflows** → *Send webhook alerts from anyone to Teams*; the variants for specific people or an org reject the alerts.

## 2026-11-09 (6)

* **Update**: `changelog/agent-changelog.md` — November 2026: local admin analysis allows `WsiAccount` as a standard user and reports built-in accounts and *Standard user only* accounts once they are members of the Administrators group.
* **Update**: `changelog/platform-changelog.md` — November 2026: setup guide for new tenants, allowed local accounts with a role, rename push devices, fix for devices refused by the hardware whitelist.

## 2026-11-09 (5)

* **Update**: `reference/settings.md` — Local Admin Analyzer: each allowed account is **Admin allowed** or **Standard user only**, and which built-in Windows accounts are allowed in which role (`WsiAccount` and `kioskUser0` only as standard users).
* **Update**: `rules/analyze-rules/built-in-rules.md` — ANALYZE-ID-002 also covers an account allowed only as a standard user in the Administrators group.

## 2026-11-09 (4)

* **Fix**: `getting-started/portal-setup.md` — section headings without numbers, so the anchor `#the-setup-guide` that `portal-guide/dashboard-and-sessions.md` links to exists.

## 2026-11-09 (3)

* **Update**: `getting-started/portal-setup.md` — the setup guide: the **Get started** checklist on the dashboard, its four steps (recommended settings, hardware, device validation with plan B for admins without consent rights, agent deployment with the list of turned-away devices), hiding and restoring it; the same steps without the guide under *Setting up without the guide*; device validation now under **Settings → Autopilot Validation**.
* **Update**: `portal-guide/dashboard-and-sessions.md` — the checklist replaces the empty dashboard until the first enrollment; the red validation banner shows only without it.
* **Update**: `troubleshooting/common-problems.md` — *No sessions appear*: the checklist shows open validation and turned-away devices.
* **Update**: `reference/settings.md` — Hardware Whitelist: virtual machines, the guide's one-click additions, and that a reported name with a wildcard is never offered as an addition.
* **Update**: `trust/security-faq.md` — hosted diagnostics upload: an explicit administrator action, in the portal always with the disclosure, wording no longer lists the places. Review date advanced to 9 November 2026.
* **Update**: `troubleshooting/progress-portal-only.md` — link to the device-validation step of the new setup page.

## 2026-11-09 (2)

* **Update**: `changelog/platform-changelog.md` — November 2026: unsaved changes in Settings are marked on the card and in the sidebar, Save stays in view, and leaving Settings asks first.

## 2026-11-09

* **Update**: `integrations/push-notifications.md` — rename a device in the confirm dialog or later under **Push devices**; on a computer the browser may ask only through an address-bar icon.
* **Update**: `concepts/roles-and-permissions.md` — Tenant Admins rename any paired device, everyone else their own.

## 2026-11-05 (3)

* **Update**: `changelog/agent-changelog.md` — Keep Awake During User-ESP lasts until RealmJoin starts its deployment and no longer switches on again after a restart; the RealmJoin Watcher reports the current deployment phase after a restart.
* **Update**: `changelog/platform-changelog.md` — regex time limit for custom analyze rules.

## 2026-11-05 (2)

* **Update**: `reference/settings.md` — with the RealmJoin Watcher on, Keep Awake During User-ESP lasts until RealmJoin starts its deployment, at most 30 minutes after the User-ESP page closes.

## 2026-11-05

* **Update**: `rules/analyze-rules/concepts.md` — a regex match over 2 seconds stops the rule for that session; an invalid regex is rejected on save and test.

## 2026-11-04 (4)

* **Update**: `changelog/platform-changelog.md` — Autopilot group tag in Fleet Health and on the session; Collect Logs survives a restart.

## 2026-11-04 (3)

* **Fix**: `portal-guide/fleet-health.md` — the paragraph on app install times is back under *What you see*; *Hiding a group tag* follows it.

## 2026-11-04 (2)

* **Update**: `portal-guide/fleet-health.md` — Health by Group Tag; hiding a group tag from the view, what it changes and what it leaves alone.
* **Update**: `portal-guide/session-details-and-diagnosis.md`, `portal-guide/dashboard-and-sessions.md`, `integrations/ai-integration-mcp.md` — the Autopilot registration on the session, the Group Tag column, `grouptag=` in the search, the `search_sessions` filter.
* **Update**: `trust/data-flows.md`, `trust/security-faq.md`, `reference/settings.md`, `reference/optional-graph-permissions.md` — what the Autopilot validation keeps with a session; data flows name every validation method.
* **Update**: `troubleshooting/faq.md` — group tag and test devices; the authentication answer names Intune enrollment.

## 2026-11-04

* **Add**: `troubleshooting/device-validation-permission-missing.md` — what the "Permission missing" notice means when Cloud PC or Intune Enrollment Validation is on without its optional Graph permission, when the Dashboard notice appears, how to grant the permission or turn the validation off, how long the notice stays.
* **Update**: `reference/settings.md`, `reference/optional-graph-permissions.md`, `getting-started/autopilot-device-preparation.md`, `getting-started/windows-365-cloud-pcs.md`, `troubleshooting/enrollment-monitoring-interrupted.md` — point to the new article. `troubleshooting/common-problems.md` — the first checks name every validation method, not only Autopilot.
* **Update**: `changelog/platform-changelog.md` — November 2026: missing validation permission shown; notice when Microsoft Entra rejects access.

## 2026-11-02 (6)

* **Add**: `troubleshooting/enrollment-monitoring-interrupted.md` — what the red notice means when Microsoft Entra rejects Autopilot Monitor's access, when it appears, how to restore access per error code, what to check afterwards, how long the notice stays.
* **Update**: `reference/settings.md`, `troubleshooting/app-registration-migration.md` — point to the new article.

## 2026-11-02 (5)

* **Update**: `trust/data-flows.md` — operator alerting paths current; e-mail wording corrected.

## 2026-11-02 (4)

* **Update**: `changelog/agent-changelog.md` — November 2026: proxy settings and route in the agent log; automatic proxy detection and proxy changes reported.
* **Update**: `changelog/platform-changelog.md` — November 2026: proxy settings in Device Details, session page on phones.

## 2026-11-02 (3)

* **Update**: `troubleshooting/common-problems.md` — new section **Events stop during an app installation**: a package that changes the proxy settings of the SYSTEM account, how to check it, and how to fix it.

## 2026-11-02 (2)

* **Update**: `changelog/agent-changelog.md` — November 2026: a rolled-over IME log is no longer read a second time; a failed upload names its cause and endpoint.
* **Update**: `changelog/platform-changelog.md` — November 2026: *No data* on app and script rows. Late October 2026: one Save per settings card, Install Progress on phones.

## 2026-11-02

* **Update**: `portal-guide/session-details-and-diagnosis.md`, `troubleshooting/microsoft-365-apps-shown-twice.md` — an app or script row reads **No data** while the session has not ended and nothing has arrived from the agent for 20 minutes.

## 2026-10-30

* **Update**: `changelog/agent-changelog.md` — Late October 2026: the agent log is easier to read at every level; internal faults are logged and the tenant ID diagnostics appear once.
* **Update**: `changelog/platform-changelog.md` — Late October 2026: failure codes for more failed installs; log levels explained.
* **Update**: `reference/settings.md` — the Log Level setting says what each level adds; the IME pattern match log is named `ime-pattern-matches.log`.

## 2026-10-29 (7)

* **Update**: `changelog/agent-changelog.md` — Late October 2026: the agent reports Intune's detection check after each app install; failed installs carry Intune's error code.
* **Update**: `changelog/platform-changelog.md` — Late October 2026: detection after install in Install Progress, the timeline and Diagnosis; Fixed: app detection warning.

## 2026-10-29 (6)

* **Update**: `portal-guide/session-details-and-diagnosis.md` — Install Progress and the timeline show Intune's detection check right after the installer (after the restart when one was requested) and the check before the install; the diagnosis tile shows that check.

## 2026-10-29 (5)

* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — the app page warns about installs that failed because Intune did not detect the app after its installer finished (0x87D1041C), with separate advice for Store apps.
* **Update**: `portal-guide/session-details-and-diagnosis.md` — the app tile shows *Not detected after install* for that failure.
* **Update**: `rules/analyze-rules/built-in-rules.md` — ANALYZE-APP-001 now reports apps Intune did not detect after the install (0x87D1041C); ANALYZE-APP-010 retired, APP-001 covers it.
* **Update**: `troubleshooting/common-problems.md` — detection rule mismatch described as Intune's check after the installer.

## 2026-10-29 (4)

* **Update**: `changelog/platform-changelog.md` — Late October 2026: the security hardening bullet adds request size limits and report uploads.

## 2026-10-29 (3)

* **Update**: `changelog/platform-changelog.md` — Late October 2026: the Usage Metrics hardware lists show the devices behind their sessions; Fleet Health counts enrollments.

## 2026-10-29 (2)

* **Update**: `portal-guide/usage-metrics.md` — the hardware lists rank by enrollment sessions and show the distinct devices behind them; a device reset and enrolled again stays one device.
* **Fix**: `portal-guide/fleet-health.md` — *Health by Device Model* shows the number of enrollments, not a device count.

## 2026-10-29

* **Update**: `trust/security-faq.md` — portal front-end telemetry also carries the type of browser and device; reviewed 29 October 2026.
* **Update**: `reference/network-endpoints.md` — the portal web app and its sign-in run on `portal.`, so administrators need `portal.` rather than `www.`; portal telemetry needs only `*.in.applicationinsights.azure.com`.

## 2026-10-23 (3)

* **Update**: `changelog/agent-changelog.md` — Late October 2026: with the ConfigMgr Watcher setting the agent detects the Configuration Manager client and reports its service state, version and site code; fewer false policy-provider stall warnings.
* **Update**: `changelog/platform-changelog.md` — Late October 2026: ConfigMgr Watcher; Fixed: Diagnosis names the right policy provider; Fixed: Admin role right after activation; security hardening.

## 2026-10-23 (2)

* **Update**: `changelog/platform-changelog.md` — Late October 2026: bootstrap MSI 1.4 (action recommended) keeps its loader copy under ProgramData and runs it only after checking our signature; the bootstrapper removes the copy and the file MSI 1.3 left under Program Files.
* **Update**: `getting-started/autopilot-device-preparation.md`, `troubleshooting/service-announcements.md` — where the MSI puts its loader copy and that the device keeps nothing of it; the 2026-10-22 announcement updated for MSI 1.4.

## 2026-10-23

* **Update**: `reference/settings.md` — new agent setting ConfigMgr Watcher (off by default): Session Info shows whether the Configuration Manager client is installed, with service state, version and site code.
* **Update**: `trust/security-faq.md` (*What data does the agent collect from an enrolling device?*), `concepts/agent-lifecycle-and-security.md` — with the ConfigMgr Watcher enabled, the agent reports whether the Configuration Manager client is installed (service state, version, site code); Security FAQ reviewed.
* **Update**: `portal-guide/session-details-and-diagnosis.md` — the ConfigMgr detection in Session Info needs the ConfigMgr Watcher.

## 2026-10-22 (3)

* **Update**: `changelog/agent-changelog.md` — Late October 2026: the agent folder is owned by Administrators; another owner or a link is refused at install and re-checked at every start.
* **Update**: `changelog/platform-changelog.md` — Late October 2026: bootstrap MSI installs the agent again (installer 2.8; a stranded agent folder is deleted by hand); loader 1.4 and bootstrap MSI 1.3 (action recommended) after a security review.
* **Update**: `troubleshooting/service-announcements.md` — 2026-10-22, update later the same day: installer 2.8 fixes the MSI channel, loader 1.4 and MSI 1.3 replace today's 1.3 / 1.2.

## 2026-10-22 (2)

* **Update**: `changelog/platform-changelog.md` — Late October 2026: bootstrap MSI 1.0 to replace (action required); new loader and bootstrap MSI (action recommended); skipped devices keep nothing; guards also apply in the 32-bit host.
* **Update**: `reference/bootstrap-script-and-tokens.md`, `getting-started/deploy-the-agent.md`, `getting-started/autopilot-device-preparation.md`, `concepts/agent-lifecycle-and-security.md`, `trust/security-faq.md` — the loader checks that the bootstrapper is current and works in a protected folder of its own; a skipped device keeps nothing; guard *No agent present* (program, task or marker); without SYSTEM or administrator rights the scripts report an error and change nothing; loader and MSI stay valid when the bootstrapper changes, the Platform Changelog says when an upload is worth it; Security FAQ reviewed.
* **New**: `troubleshooting/service-announcements.md` — 2026-10-22: The Bootstrap Leaves Nothing Behind (new loader recommended, bootstrap MSI 1.0 to replace).

## 2026-10-22

* **Update**: `changelog/agent-changelog.md` — Late October 2026: a running agent stops and cleans up when its session is marked Succeeded in the portal; fixed the admin mark appearing many times in the session timeline.

## 2026-10-21

* **Update**: `changelog/agent-changelog.md` — Mid October 2026: after a failed start on a device with an incompatible TPM the agent makes one test connection and reports TLS version, whether the device certificate was sent and who answered; emergency reports name the Autopilot setup phase and the last device start; the start event records a restart or certificate change after failed starts; incompatible-TPM reports state the Windows TLS log finding. The 2026-10-20 entry names the OOBE flag as whether Windows setup had finished.

## 2026-10-20 (2)

* **Update**: `changelog/agent-changelog.md` — Mid October 2026: incompatible-TPM reports name the TPM firmware; emergency reports include the Windows build and the setup phase; an incompatible-TPM report is no longer lost when the agent exits right after a failed start; the start event also recognizes installations by older bootstrapper versions.
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: Fixed: sign-in passing through the start page.

## 2026-10-20

* **Update**: `reference/settings.md` (*Devices with Incompatible TPM*) — the agent could not connect from such a device, instead of never; no Windows version named; the Status column shows devices that connected after setup and a restart, the TPM column the reported manufacturer and firmware.
* **Update**: `integrations/notifications.md` — the incompatible-TPM alert: could not connect, may connect after setup and a restart, the Hardware Whitelist panel shows which ones did.
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: Incompatible-TPM devices that connect later.
* **Update**: `trust/security-faq.md` (*Are push notifications encrypted?*), `integrations/push-notifications.md` (*Encrypted end to end*) — the service writes each alert and knows its content; the encryption keeps out everyone in between; once sent, only the paired device can read a push.
* **Update**: `integrations/push-notifications.md`, `integrations/notifications.md`, `trust/security-faq.md`, `concepts/protective-limits.md`, `getting-started/autopilot-device-preparation.md` — descriptions shortened to GitBook's 200-character subtitle limit; `index.md` states the limit.
* **New**: `integrations/push-notifications.md` — Push Notifications: how it works, setup (Push channel, pairing a device, test), Notify me when done, what a push contains, the history on the device, security and Conditional Access, supported platforms, limits, troubleshooting.
* **Update**: `SUMMARY.md`, `index.md` — Push Notifications under Integrations; the Notifications entry names push to paired devices.
* **Update**: `integrations/notifications.md` — provider *Push to paired devices*; a Push channel uses the same triggers and shows no status dot; payload reference: in `sla_breach`, `sla_resolved` and `consecutive_failures` the `Tenant` fact carries the tenant's name and the `Tenant ID` fact the ID; the intro says "sends"; description.
* **Update**: `reference/settings.md` — Notifications describes the channel list: up to 10 named channels, the providers including Push to paired devices, custom headers, the triggers, Push devices. Contact: the company name also names the tenant in its own alerts.
* **Update**: `concepts/roles-and-permissions.md` — Push notifications: Admins and Operators pair devices and use Notify me when done, also with a role from Entra app roles; not Viewers, members without a role or delegated access; losing the role removes the devices.
* **Update**: `portal-guide/session-details-and-diagnosis.md` — header action Notify me when done.
* **Update**: `reference/network-endpoints.md` — the push receiver app at `portal.autopilotmonitor.com/push/`; notifications arrive through the push service of the device's platform.
* **Update**: `troubleshooting/faq.md` — the alerting answer includes push; new question: a notification on my phone when an enrollment finishes.
* **Update**: `README.md`, `getting-started/how-it-works.md` (alt text), `.gitbook/assets/architecture-overview.svg` — notifications include push.
* **Update**: `trust/data-flows.md` — group 2: web push services for operator alerting, "None of them carries enrollment telemetry"; group 5: push notifications to paired devices; citation. Last reviewed 20 October 2026.
* **Update**: `trust/security-faq.md` — new: *Are push notifications encrypted?*, *Does Conditional Access apply to paired devices?*, *What is stored about a paired device?*; portal authentication, rate limits, retention, SSRF and external services cover push; description completed. Last reviewed 20 October 2026.
* **New**: `troubleshooting/service-announcements.md` — 2026-10-20 change: push notifications to paired devices.
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: Push notifications to your phone; Alerts name your tenant. Fixed a dead anchor to the ESP section of the built-in rules.
* **Update**: `troubleshooting/faq.md` — fixed a dead anchor to *1. Download the loader script*.

## 2026-10-19

* **Update**: `concepts/roles-and-permissions.md` — Assign your team: removing or disabling a member under Access Management ends their delegated access; re-enabling does not restore it.
* **Update**: `reference/settings.md` — Tenants you manage: the same rule.
* **Update**: `integrations/ai-integration-mcp.md` — Service principals: disabling or removing the member also ends its reads of managed tenants; assign it again after re-enabling.
* **Update**: `trust/security-faq.md` — Delegated access: *Ends with membership*; review date.
* **Update**: `trust/data-flows.md` — reviewed for the delegation change, no statement affected; review date.
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: Delegated access ends with membership.

## 2026-10-14

* **Update**: `portal-guide/usage-metrics.md` — Deployment Types: enrollment type (Autopilot or Device Preparation), join type (Entra or hybrid) and Autopilot deployment mode (user-driven, self-deploying, pre-provisioned).
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: Deployment types in Usage Metrics.
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: Blocked sessions explain themselves.
* **New**: `concepts/protective-limits.md` — Protective Limits: the upload rate limit, the event limit that pauses a session's uploads or ends monitoring on the device, the agent lifetime; what the session page, the session list, the timeline, the analysis, notifications and the audit log show; what to do.
* **Update**: `SUMMARY.md`, `index.md` — Protective Limits under Concepts.
* **Update**: `concepts/sessions-and-statuses.md` — a paused session goes silent and is classified like any silent session; its status reason names the pause.
* **Update**: `portal-guide/dashboard-and-sessions.md` — the Blocked pill explained.
* **Update**: `portal-guide/session-details-and-diagnosis.md` — Session Info: the card for a paused or ended session.
* **Update**: `troubleshooting/common-problems.md` — Sessions stuck In Progress: the Monitoring paused / Monitoring ended card.
* **Update**: `rules/analyze-rules/built-in-rules.md` — ANALYZE-ENRL-006 Monitoring Paused by a Protective Limit; ANALYZE-ENRL-002 stays silent for a paused session.
* **Update**: `trust/security-faq.md` — device blocking includes the automatic event limit; the kill-switch answer points to Protective Limits.
* **Update**: `portal-guide/session-details-and-diagnosis.md` — *Guided diagnosis* rewritten for the new page: the verdict from the enrollment itself (status, failed ESP step, the app to blame, ESP phases, what a waiting enrollment still needs), *Around the failure* with the app in the tenant's other enrollments of the last 7 days, *What to do*, *Where the time went*, *Findings* grouped by what they mean for the outcome, *Notes from your team*, *Errors and warnings*; the page exists for every session with something to explain. *Analysis*: a value the enrollment did not record is left out. Header actions: Diagnosis for every such session; Succeed/Fail also on a Stalled session.
* **Update**: `concepts/sessions-and-statuses.md` — the **Stalled** status: table row and diagram edges (no progress for 60 minutes, or nothing received for 2 hours; heals with the next real event; classified like any silent session at the Session Timeout); manual overrides include Stalled.
* **Update**: `rules/analyze-rules/concepts.md` — `presentation` in the rule anatomy; *Evidence and interpolation*: `{{signal.key}}` placeholders, and readers never see a placeholder for an unrecorded value.
* **Update**: `rules/analyze-rules/cookbook.md` — Recipe 2 carries a presentation block.
* **Update**: `rules/contribute-a-rule.md` — the review looks at how the finding shows on the diagnosis page.
* **Update**: `README.md`, `troubleshooting/faq.md` — Guided diagnosis states what happened instead of naming a primary suspect.
* **Update**: `trust/security-faq.md` — automated decisions: enrollment classification decides the status, analyze rules flag what went wrong and can mark an enrollment as failed. Last reviewed 14 October 2026.
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: Diagnosis says what happened; the failing app in your other enrollments; no placeholders in findings; rules describe their findings.

## 2026-10-13 (2)

* **Update**: `trust/security-faq.md` — *Is the agent binary verifiable?*: every package carries a catalog signed by glueckkanja AG that the bootstrapper, the bootstrap-token script and the self-updater check; third-party libraries only with their vendor's signature. Last reviewed 13 October 2026.
* **Update**: `trust/data-flows.md` — reviewed for the package catalog, no change to the data flows. Last reviewed 13 October 2026.
* **Update**: `concepts/agent-lifecycle-and-security.md` — *Binary integrity*: steps 1 and 5 for the signed package catalog; new step 8, the protected install folder.
* **Update**: `reference/bootstrap-script-and-tokens.md` — bootstrapper step 3 verifies the package against its signed catalog; the bootstrap-token script does the same.
* **Update**: `getting-started/deploy-the-agent.md` — *Everything you deploy is signed*: every binary in the package is signed, ours and the vendors'; the catalog check.
* **New**: `troubleshooting/service-announcements.md` — 2026-10-13 change: every file of the agent package is verified before it runs.
* **Update**: `changelog/agent-changelog.md` — Mid October 2026: the self-updater checks every update against the signed catalog; every binary signed, third-party libraries by their vendor; protected install folder; less than half the download size; the start event records the bootstrapper and loader version.
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: the agent package is verified before it runs (action recommended for a directly assigned bootstrapper); guest accounts can't activate a tenant.

## 2026-10-13

* **Update**: `getting-started/portal-setup.md`, `concepts/roles-and-permissions.md`, `reference/settings.md` — the first *member* of the organization to sign in becomes Tenant Admin; a guest account never does.
* **Update**: `getting-started/requirements-and-access.md` — How it works, step 1: guest accounts and personal Microsoft accounts can't activate a tenant.

## 2026-10-12 (4)

* **Update**: `integrations/notifications.md` — Triggers table: *Notify on Success* also fires when pre-provisioning finishes; rows for the *Hardware rejection* and *SLA* toggles replace the sentence that called them part of every webhook.

## 2026-10-12 (3)

* **Update**: `changelog/agent-changelog.md` — October 2026 split into *Mid October 2026* and *Early October 2026*; Mid October: the agent pauses uploads and keeps running when TLS inspection or a proxy intercepts its connection; an intercepted registration is retried at the next boot, then the agent removes itself.
* **Update**: `changelog/platform-changelog.md` — Mid October 2026: intercepted uploads in the session summary.

## 2026-10-12 (2)

* **Update**: `changelog/platform-changelog.md` — October 2026 split into *Mid October 2026* and *Early October 2026*; Mid October adds rule tests in AI assistants for the Admin role and the fixed Geographic Performance sign-in.

## 2026-10-12

* **Update**: `integrations/ai-integration-mcp.md` — new section *Built-in prompts* (investigate-failed-session, debug-session, cve-exposure-audit, author-rule); tools table row *Rule Authoring*, the two test tools for the Admin role; `get_session_diagnostics` searches the IME and agent logs.
* **Update**: `rules/ai-assisted-rule-authoring.md` — portal path Rules → Analyze Rules, Test against a session in the editor, Admin role for the test tools, community pool step; new section *From an investigation to a rule*.
* **Update**: `portal-guide/session-details-and-diagnosis.md` — new section *When no rule explains a failure*; Session Info diagnostics note; Guided diagnosis offers the same investigation.
* **Update**: `rules/analyze-rules/README.md`, `rules/analyze-rules/concepts.md` — Test against a session in the custom-rule editor.
* **Update**: `getting-started/portal-setup.md` — Diagnostics Package: On Failure Only keeps the logs of every failed enrollment.
* **Update**: `changelog/platform-changelog.md` — October 2026: investigate failures no rule explains; test analyze rules against a session.

## 2026-10-11 (2)

* **Update**: the remaining 29 pages whose description was shorter than 150 characters (getting started, concepts, portal guide, rules, integrations, reference, troubleshooting, agent changelog) — page descriptions (search-result snippets) lengthened to 150–160 characters. Every page now has 150–160.

## 2026-10-11

* **Update**: `README.md`, `plans.md`, `getting-started/requirements-and-access.md`, `portal-guide/dashboard-and-sessions.md`, `portal-guide/audit-log-and-system-health.md`, `rules/analyze-rules/built-in-rules.md`, `troubleshooting/faq.md`, `troubleshooting/common-problems.md`, `troubleshooting-and-support/how-to-purchase/README.md`, `troubleshooting-and-support/how-to-purchase/microsoft-marketplace.md`, `troubleshooting-and-support/how-to-purchase/cleverbridge.md`, `changelog/platform-changelog.md` — page descriptions (search-result snippets) lengthened to 150–160 characters.

## 2026-10-10

* **Update**: `integrations/notifications.md` — new section *Channel status* (four states, recovery after a fix, visible to Tenant Admins); in-portal alert *Notification channel failing*.
* **Update**: `changelog/platform-changelog.md` — October 2026: status of each notification channel.

## 2026-10-09 (3)

* **Update**: `changelog/agent-changelog.md` — October 2026: the agent stops and cleans up when the backend no longer knows its session.
* **Update**: `changelog/platform-changelog.md` — October 2026: fixed data from deleted sessions reaching the software inventory and app statistics; fixed empty pages from the MCP session search by event.

## 2026-10-09 (2)

* **Update**: `changelog/platform-changelog.md` — October 2026: fixed software with padded registry entries missing from the software inventory.
* **Update**: `changelog/agent-changelog.md` — October 2026: the software inventory no longer picks up invisible padding from program names and publishers.

## 2026-10-09

* **Update**: `portal-guide/fleet-health.md`, `portal-guide/geographic-performance.md`, `portal-guide/software-inventory-and-vulnerabilities.md`, `portal-guide/usage-metrics.md`, `rules/analyze-rules/README.md` — a different range via `?days=` in the page address (up to 90 days on Community, 365 on Pro).
* **Update**: `trust/security-faq.md` — statistics computed from sessions follow the retention setting; the audit log keeps 180 days, on Pro up to a longer retention setting (365 days). Reviewed 9 October 2026.
* **Update**: `troubleshooting/progress-portal-only.md` — a link to a session shows *You don't have access yet* to a member without a role.
* **Update**: `changelog/platform-changelog.md` — October 2026: session links for members without a role; fixed app details for names with a slash; fixed outdated live views after returning to a tab.

## 2026-10-05 (7)

* **Update**: `concepts/sessions-and-statuses.md` — new section *Windows quality update at the end of OOBE*: the session waits up to 3 hours while the update installs and up to 1 hour for the sign-in afterwards; without a sign-in a pre-provisioned device shows Awaiting User, any other device Incomplete.
* **Update**: `troubleshooting/faq.md` — new entry: the Enrollment Status Page closed, but the session is still waiting.
* **Update**: `troubleshooting/common-problems.md` — Sessions stuck "In Progress": the Windows quality update at the end of OOBE.
* **Update**: `changelog/platform-changelog.md` — October 2026: sessions wait for the Windows update at the end of OOBE.

## 2026-10-05 (6)

* **Update**: `integrations/notifications.md` — the Teams Legacy Connector section is gone; one sentence under Teams Workflow says Microsoft switched off Office 365 connectors in May 2026 and such a channel needs a Workflow webhook.
* **Update**: `reference/settings.md` — Notification Provider no longer lists the Teams Legacy Connector.
* **Update**: `changelog/platform-changelog.md` — October 2026: Teams Legacy Connector removed.

## 2026-10-05 (5)

* **Update**: `portal-guide/session-details-and-diagnosis.md` — Enrollment Progress: while the enrollment runs, a line below the timeline follows the Windows quality update — running, restarting, waiting for the user after its restart, failed or skipped — and says when the device last reported after 15 minutes of silence.
* **Update**: `portal-guide/progress-portal.md` — the status says when Windows installs its quality update and asks the user to sign in after the update's restart.
* **Update**: `changelog/platform-changelog.md` — October 2026: Windows Update while the enrollment runs.

## 2026-10-05 (4)

* **Update**: `changelog/platform-changelog.md` — October 2026: send feedback from the portal; more room for logs and screenshots; Operators can report sessions. The intro names Help (?) → Send feedback next to GitHub issues.
* **Update**: `troubleshooting/diagnostics-and-log-collection.md` — Reporting a session: open to Tenant Admins and Operators; logs are compressed; one size budget for the attachments; the timeline exports go along when they fit.
* **Update**: `concepts/roles-and-permissions.md` — Operators can report sessions; every member with a role can send feedback from the help menu.

## 2026-10-05 (3)

* **Update**: `changelog/agent-changelog.md` — October 2026: an agent that starts while the Windows update page at the end of OOBE is already running records the page's earlier steps, up to an hour back.

## 2026-10-05 (2)

* **Update**: `rules/analyze-rules/built-in-rules.md` — 54 maintained rules; new ANALYZE-DEV-013 (OOBE quality update failed), ANALYZE-DEV-014 (OOBE quality update not offered after an earlier failure) and ANALYZE-DEV-015 (OOBE update check ended without a result).
* **Update**: `portal-guide/session-details-and-diagnosis.md` — Time attribution: the Windows Update segment begins at the update's first recorded step when the agent started after the update page; the legend and tooltip name how the update ended and the KBs it worked on without installing them.
* **Update**: `changelog/platform-changelog.md` — October 2026: OOBE quality updates that did not install; how the Windows update ended, in the time attribution.

## 2026-10-05

* **Update**: `changelog/agent-changelog.md` — October 2026: platform script run times no longer show as n/a when the Intune Management Extension overwrote the script's result line in its log.

## 2026-10-04 (3)

* **Update**: `changelog/agent-changelog.md` — October 2026: each run of a platform script the Intune Management Extension retried shows its own result, exit code and output; a platform script whose result was not logged in time is judged by its error output, not its exit code; platform script error output is no longer lost when the script wrote nothing else.

## 2026-10-04 (2)

* **Update**: `troubleshooting/diagnostics-and-log-collection.md` — New subsection "Size limits": 100 MB per file, 500 MB uncompressed and 5,000 files per package, shared by the built-in collection and Additional Log Paths; skipped files are listed in `_TRUNCATED.txt` and counted in the session timeline.
* **Update**: `reference/settings.md` — Additional Log Paths links to the package size limits.

## 2026-10-04

* **Update**: `portal-guide/session-details-and-diagnosis.md` — Script Executions: a platform script whose output the agent corrected from the result the Intune Management Extension saved carries the note *from IME's saved result*; when the log had given the run another script's output, the exit code shows as **exit n/a** and the event timeline marks the original entry as corrected.
* **Update**: `changelog/platform-changelog.md` — October 2026: platform scripts no longer show another script's output; Windows update activity from before the agent started no longer moves the session start.
* **Update**: `changelog/agent-changelog.md` — October 2026: a platform script no longer shows the output and exit code of another script that started at the same moment; platform script output is checked against the result the Intune Management Extension saved and corrected when they differ.

## 2026-10-02 (4)

* **Update**: `portal-guide/session-details-and-diagnosis.md` — Time attribution: the segments *Windows Update* (the quality update at the end of OOBE, page start to the last sign of the update, KBs and restarts in the legend and tooltip; no segment when the page found nothing or was turned off) and *Waiting for sign-in* (after the update's restart until the user is back); the standby badge; the maintenance pass recomputes the last 30 days when the split changes; the update segments need agent 2.0.1473 or later.
* **Update**: `portal-guide/fleet-health.md` — Time attribution: the two new segments in the stack, shown once a class median is above zero; *How to use it* explains a large Windows Update or Waiting for sign-in segment.
* **Update**: `changelog/platform-changelog.md` — October 2026: Windows Update and the wait for sign-in are segments of the time attribution; Access Management shows one line per member with search and role filters, role changes apply on save, Viewer can be an Entra app role.
* **Update**: `changelog/agent-changelog.md` — October 2026: the Windows update page at the end of OOBE is recorded completely in every display language without duplicates after a restart; the start of the Windows Hello setup is recognized in every display language.

## 2026-10-02 (3)

* **Update**: `concepts/roles-and-permissions.md` — Access Management lists one line per member and filters by role; a click on a member opens the role, disable and remove actions.
* **Update**: `reference/settings.md` — Team Members & Roles: the member actions sit behind a click on the member.
* **Update**: `troubleshooting/app-registration-migration.md` — App role assignments on the enterprise application include `Viewer`.

## 2026-10-02 (2)

* **New**: `troubleshooting/progress-portal-only.md` — Signed in, but only the Progress Portal: why members without a role see only the Progress Portal, how to get a role and find the admin, what to do when no device has been monitored recently, and why a new role may not show yet. Listed in `SUMMARY.md` and `index.md`, linked from `portal-guide/progress-portal.md` and `getting-started/portal-setup.md`.
* **Update**: `portal-guide/progress-portal.md` — New section "Members without a role": the note below the search names the admin as the way to a role, and the support address for an organization without recent monitoring.
* **Update**: `trust/security-faq.md` — Tenant Isolation: about their organization, a Progress Portal user without a role sees only the signup date and whether a device was monitored recently. Last-reviewed date bumped.
* **Update**: `changelog/platform-changelog.md` — October 2026: the Progress Portal points members without a role to their admins.

## 2026-10-02

* **Update**: `changelog/agent-changelog.md` — October 2026: Windows and .NET updates that install during the enrollment appear in the session timeline, from the download to the required restart, including failures; the agent records the Windows update page at the end of OOBE and the related update policy settings.
* **Update**: `changelog/platform-changelog.md` — October 2026: the enrollment analysis flags a Windows or .NET update that failed to download or install and notes one that installed.
* **Update**: `rules/analyze-rules/built-in-rules.md` — ANALYZE-DEV-004 counts download and install failures (EventID 20 or 31), not a failed update search; DEV-004 and DEV-005 name Windows or .NET updates.

## 2026-10-01 (5)

* **Update**: `changelog/agent-changelog.md` — October 2026: Log Parser gather rules remember where they stopped reading, even after a reboot, report no line twice or skip it, and read UTF-16 logs; On change rules stay silent after a reboot; user-profile rules find the profile after sign-in without an agent restart.
* **Update**: `changelog/platform-changelog.md` — October 2026: the AI integration filters by gather rules' own event types.

## 2026-10-01 (4)

* **Update**: `rules/gather-rules.md` — Log Parser: each rule remembers per log how far it has read, also across reboots and agent restarts; a replaced log is read from the beginning, an unfinished line waits for the next run of an interval rule, UTF-16 logs are supported. Emit mode On change: the comparison holds across reboots and agent restarts; `suppressedPolls` counts from the last agent start.

## 2026-10-01 (3)

* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — Vulnerabilities: selecting a band also lists that band's own entries on the most devices, so a band with CVEs never shows an empty list.

## 2026-10-01 (2)

* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — Vulnerabilities: KPI tiles with known-exploited devices and exposed software, a severity donut and the remediation priority as list filters, and a Most exposed list with Software and CVEs views; known-exploited entries stay listed; in the lists the KEV badge marks Act and a label marks Attend.
* **Update**: `changelog/platform-changelog.md` — October 2026: a clearer Vulnerabilities view.

## 2026-10-01

* **Update**: `integrations/ai-integration-mcp.md` — Intro and description name the supported AI clients instead of "any MCP client". Claude is set up as a custom connector, on Team and Enterprise by an organization owner. The VS Code entries no longer say "Claude extension" and show the user configuration. `search_knowledge` searches the built-in rule catalog, `get_session_diagnostics` is listed, and access is described as what the portal role allows.
* **Update**: `README.md` — FAQ "Can I ask an AI assistant about my enrollments?": the documented clients, self-hosted clients registered by a Tenant Admin, usage limits per plan; no longer "scoped to your tenant".
* **Update**: `getting-started/how-it-works.md` — The MCP server row names the supported AI clients instead of "any MCP client".

## 2026-09-30 (2)

* **Update**: `changelog/platform-changelog.md` — September 2026: Hello Wait Timeout accepts 30 to 3600 seconds.
* **Update**: `changelog/agent-changelog.md` — September 2026: the agent waits up to one hour for Windows Hello under a raised Hello Wait Timeout; such an enrollment is not reported as stalled during the wait.

## 2026-09-30

* **Update**: `reference/settings.md` — Hello Wait Timeout row: default 300 s, range 30–3600 s; values up to 300 s use the built-in 5-minute wait, larger values extend it up to one hour.

## 2026-09-28 (3)

* **Update**: `changelog/agent-changelog.md` — September 2026: the 48-hour emergency brake entry on the session timeline shows the session's age.

## 2026-09-28 (2)

* **Update**: `changelog/platform-changelog.md` — September 2026: enrollment sessions are bound to the device that started them.
* **Update**: `changelog/agent-changelog.md` — September 2026: a device moved to another organization without a wipe starts a new session.

## 2026-09-28

* **Update**: `trust/security-faq.md` — device authentication: each enrollment session is bound to the device that started it (Intune certificate identity, or bootstrap code and serial number until the certificate takes over); no other device of the tenant can write into it; a device re-enrolled without a wipe with a new Intune identity starts a new session. Last reviewed 28 September 2026.

* **Update**: `reference/optional-graph-permissions.md` — the grant script needs Global Administrator or Privileged Role Administrator; Application Administrator and Cloud Application Administrator cannot grant Microsoft Graph application permissions. Troubleshooting row for a grant or revoke refused with 403 (`Authorization_RequestDenied`).
* **Update**: `troubleshooting/app-registration-migration.md` — Optional Graph add-on permissions and the "One more step" FAQ: the same two roles.

* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — Installs: RealmJoin packages appear next to Intune apps with a RealmJoin pill and an All / Intune / RealmJoin filter (RealmJoin Watcher on); their version is the package version; RealmJoin packages deployed as Intune apps appear as those Intune apps; they count in app details, Fleet Health, SLA and the duration regression banner; the Inventory tab is unchanged.
* **Update**: `portal-guide/sla-compliance.md` — the app install success rate counts Intune apps and, with the RealmJoin Watcher on, RealmJoin packages.
* **Update**: `reference/settings.md` — RealmJoin Watcher row: its packages also appear in the Software view.
* **Update**: `changelog/platform-changelog.md` — September 2026: RealmJoin packages in the Software view.

## 2026-09-25

* **Update**: `trust/data-flows.md` — IP geolocation row: Microsoft's Delivery Optimization geo endpoint as last-resort fallback, country only.
* **Update**: `changelog/agent-changelog.md` — September 2026: the device's country is recorded through Delivery Optimization when public geolocation services are blocked.

* **New**: `integrations/ai-integration-mcp.md` — section **Your own app on behalf of users** and a fourth row in **Ways to connect**: a client that signs users in through its own app registration (on-behalf-of, in-house tools) needs the delegated permission `access_as_user` with admin consent and is added as a member (Service principal form); users keep their own identity, role and budget but are read-only through it; removing the member entry ends access within about two minutes; two refusal causes. Prerequisites name it; the self-hosted troubleshooting bullet on on-behalf-of points to it.
* **Update**: `concepts/roles-and-permissions.md`, `reference/settings.md` — the service-principal member entry also admits an app of your own whose users connect through it, read-only for them.
* **Update**: `trust/security-faq.md` — token validation checks the requesting application (own portal and MCP sign-in, or a member application; read-only through it); MCP authentication and the AI-provider answer describe apps of your own.
* **Update**: `trust/data-flows.md` — AI assistant row: apps of your own only as members, read-only; Last reviewed 25 September 2026.
* **Update**: `changelog/platform-changelog.md` — September 2026: apps that send a user's token must be members.

* **New**: `getting-started/autopilot-device-preparation.md` — section **Without pre-registration**: grant the `IntuneDeviceBinding` add-on, enable **Intune Enrollment Validation**; the device is identified by the Intune device id in its MDM certificate and must be enrolled in the tenant; warning that personal devices are accepted when enrollment restrictions allow them; sessions show **Intune Enrollment**.
* **Update**: `reference/settings.md`, `reference/optional-graph-permissions.md` — Intune Enrollment Validation row; `IntuneDeviceBinding` feature (`DeviceManagementManagedDevices.Read.All`) in the add-on table.
* **Update**: `trust/security-faq.md` — the Graph device check lists every validation method, including the Intune enrollment of the certificate's device; Last reviewed 25 September 2026.
* **Update**: `changelog/platform-changelog.md` — September 2026: device preparation without pre-registration; the validation banner warns only when no method is enabled.
* **Update**: `changelog/agent-changelog.md` — September 2026: devices accepted by Intune Enrollment Validation register correctly.

* **Update**: `integrations/ai-integration-mcp.md` — self-hosted AI clients: refresh tokens are handed out only encrypted and bound to the registration, so deleting the registration also ends copies taken from the client's storage; Protocol support gains a paragraph on token lifetimes (Entra's) and how to end a person's access (role, block, Entra session revocation; a user's password change alone does not).
* **Update**: `trust/security-faq.md` — MCP authentication: sealed refresh tokens of self-hosted clients, Entra token lifetimes, how blocking and session revocation end access.
* **Update**: `changelog/platform-changelog.md` — September 2026, self-hosted AI client entry: deleting the registration also ends copied refresh tokens.

* **Update**: `integrations/ai-integration-mcp.md`, `reference/settings.md`, `changelog/platform-changelog.md` — self-hosted AI clients are described as clients "your organization hosts itself" instead of "runs on its own servers": on premises or in the cloud makes no difference, the client's own domain does; one term with the prerequisites and the security FAQ.

## 2026-09-24

* **New**: `portal-guide/progress-portal.md` — section **Link straight to a device**: `/progress?serial=<serial number>` opens the page with the device already looked up (sign-in and serial check unchanged; exact device name works too); after a lookup the address bar holds the link for the device shown. Rollout tip points to it.
* **Update**: `changelog/platform-changelog.md` — September 2026: Progress Portal deep link by serial number.
* **Update**: `integrations/ai-integration-mcp.md` — new **Ways to connect** table (hosted AI assistant, self-hosted AI client, service principal); **Supported AI clients** under Client setup (Claude, ChatGPT, VS Code, local-sign-in clients such as Claude Code, Codex, Gemini CLI; another hosted service on request after review); sections reordered: common path first (setup, sign-in, tools, examples), then self-hosted clients and service principals, then limits and protocol details.
* **New**: `integrations/ai-integration-mcp.md` — section **Self-hosted AI clients** (only for clients the organization runs on its own servers): a Tenant Admin registers the exact callback URL under Settings → Tenant → AI Integration (one per tenant, more on request), the client uses the `amc_…` client ID with OAuth and no secret; sign-in limited to the tenant's directory; deletion takes effect within about a minute; three causes of "Failed to initialize MCP server". Client setup names the portal page; prerequisites and protocol paragraph point to the section.
* **Update**: `reference/settings.md` — tenant settings page **AI Integration** (server URL for hosted assistants; self-hosted registration).
* **Update**: `trust/security-faq.md` — MCP authentication: tenant-bound registrations for self-hosted clients (directory-bound sign-in, tokens of other organizations discarded); Last reviewed 24 September 2026.
* **Update**: `changelog/platform-changelog.md` — September 2026: AI Integration page in the tenant settings; self-hosted AI clients; MCP sign-in for clients that expect a client secret.

## 2026-09-23

* **Fix**: `getting-started/deploy-the-agent.md` — **Enforce script signature check** must stay **No**: with Yes, PowerShell trusts only publishers in the device's Trusted Publishers store, which an enrolling device does not have, so the script would never start; the “or Yes, the file is signed” option is removed from the platform-script table and the signing section explains why.
* **Update**: `changelog/agent-changelog.md` — September 2026: the timeline shows install-deadline waits and in-use deferrals of apps; script run times are no longer inflated by time-zone disagreement between log lines and an unmeasurable run time is left out.
* **Update**: `changelog/platform-changelog.md` — September 2026: faster portal loading; MCP tool descriptions reach AI clients in full; Script Executions shows n/a instead of a run time off by hours; farewell feedback after offboarding is delivered again and a suspended organization sees an explanatory page.

## 2026-09-22

* **Update**: `changelog/agent-changelog.md` — September 2026: scheduled remediation scripts appear once with a summary of the repeats and again on a changed result; an unstable network connection no longer keeps performance monitoring running or hides a stalled enrollment.
* **Update**: `concepts/sessions-and-statuses.md`, `concepts/agent-lifecycle-and-security.md`, `troubleshooting/faq.md` — agent lifetime limits: 6 hours of active time; the 48-hour emergency brake is checked at every agent start and applies per enrollment phase with pre-provisioning.

## 2026-09-21 (2)

* **Update**: `changelog/agent-changelog.md` — September 2026: a folder under Additional Log Paths collects exactly that folder; Security, PowerShell and Sysmon event logs never enter a diagnostics package; agent start no longer blocked by a same-named process in a user session; a platform script no longer takes a remediation script's exit code (agent v2.0.1462).
* **Update**: `changelog/platform-changelog.md` — September 2026: SLA page and alerts judge the same rolling 30 days, empty period shows No data; Additional Log Paths accept a folder and flag blocked event logs; profile photo in the navigation bar; dashboard and navigation polish.

## 2026-09-21

* **Update**: `reference/settings.md`, `troubleshooting/diagnostics-and-log-collection.md` — **Additional Log Paths** accept a folder path, which collects every file in that folder; a single file entry is never collected recursively.
* **Update**: `portal-guide/sla-compliance.md`, `integrations/notifications.md` — new section **Which period each number covers**: banner and the success-rate/duration gauges cover the last 30 days (rolling), the same period the SLA breach alerts judge; app installs the current ISO week; a period without finished enrollments shows **No data**. A lasting breach is reported again only after new enrollments have finished.

## 2026-09-12

* **Fix**: `getting-started/autopilot-device-preparation.md` — the Device Preparation order is three phases (policies, line-of-business apps and Microsoft 365 Apps → PowerShell scripts → Win32, Store and Enterprise App Catalog apps), not "apps first, then scripts"; the MSI is motivated by installing before Microsoft 365 Apps; new section **Alternative: the platform script** (works with less coverage, must be selected in the Device Preparation policy to run during setup, both channels can stay assigned).
* **Fix**: `getting-started/deploy-the-agent.md`, `troubleshooting/faq.md`, `getting-started/how-it-works.md`, `index.md` — same correction: the platform script runs after Microsoft 365 Apps, the MSI is the recommended channel rather than the only one.

## 2026-09-11 (6)

* **Update**: `trust/security-faq.md` — "Is there a service level agreement?": the Pro bullet links the published `legal/support-and-service-level.md` page (support hours and response target, monthly availability target, time credits; no service level for trials) instead of "figures are being finalized alongside pricing".

## 2026-09-11 (5)

* **Update**: `trust/security-faq.md`, `trust/data-flows.md`, `plans.md` — the DPA is published and applies to every tenant (was: "available on request"): the FAQ answer names Community, Pro and trials, acceptance at sign-up with the version recorded, the TOMs and sub-processor annexes, and that an individually signed DPA prevails; "Which external services" and Data Flows point to the sub-processor list; the Plans table row reads "Published DPA, accepted at sign-up" for both plans. Both trust pages reviewed 11 September 2026.

## 2026-09-11 (4)

* **Update**: `plans.md`, `concepts/roles-and-permissions.md` — additional managed tenants beyond the two included in Pro are purchased as add-ons (was: "larger packages on request").

## 2026-09-11 (3)

* **Update**: `plans.md` — Pro is available: "coming soon" removed from description, heading, hint and table; new sections **Buy Pro** (Microsoft Marketplace listing, Cleverbridge checkout, pointer to How to Purchase and to the list price on autopilotmonitor.com/plans) and **Try Pro first** (one-time 30-day trial by a tenant administrator, contact profile required).
* **Update**: `troubleshooting-and-support/how-to-purchase/README.md` — the empty page now names both channels with direct links; `microsoft-marketplace.md` links the listing and names Autopilot Monitor instead of another product in the technical-contact hint; `cleverbridge.md` gets a "Buy online" checkout link and the self-service trial under Trials; typos fixed.
* **Update**: `changelog/platform-changelog.md` — September 2026: Pro available (purchase channels, self-service trial), Terms + DPA acceptance on the Get started page.

## 2026-09-11 (2)

* **Update**: `portal-guide/session-details-and-diagnosis.md` — Downloads / Install Progress and Script Executions: the **Device phase** / **User phase** divider at the first row that started after the device entered Account Setup; no divider without a user phase.
* **Update**: `changelog/platform-changelog.md` — September 2026: device/user phase divider in the app and script panels; optional Graph features picked in the table build the grant command.

## 2026-09-11

* **Update**: `reference/optional-graph-permissions.md` — admin-UI hint: tick the features in the capability table to build the grant command (every feature ticked ⇒ `-Features All`), Copy permissions follows the same selection, paste into Azure Cloud Shell or a PS prompt; new example granting several features as a comma-separated `-Features` list.
* **Update**: `concepts/roles-and-permissions.md`, `integrations/ai-integration-mcp.md`, `reference/settings.md`, `plans.md` — delegated (MSP) AI usage is charged to the managing organization's own budgets, never the customer's; purchased managed-tenant slots beyond the two included extend both budgets; the fleet overview no longer skips exhausted tenants.
* **Update**: `changelog/platform-changelog.md` — September 2026: delegated AI usage charged to the manager, slot purchases extend the budgets.
* **New**: `troubleshooting/microsoft-365-apps-shown-twice.md` — why Install Progress can list Microsoft 365 Apps twice (deployment package row vs. the Click-to-Run row), which rows each delivery method produces (built-in app type, Win32 package, RealmJoin, preinstalled Office), and how to read the two rows together; linked from `SUMMARY.md` and the Install Progress bullet in `portal-guide/session-details-and-diagnosis.md`.
* **Update**: `rules/analyze-rules/built-in-rules.md` — ANALYZE-OFFICE-001 row: fires on a Click-to-Run error code; Intune (not IME) marks the built-in app done early.

## 2026-09-10

* **Update**: `getting-started/how-it-works.md` — architecture overview picture (new asset `.gitbook/assets/architecture-overview.svg`) above the component table; the MCP server listed as the fifth component.
* **Update**: `changelog/platform-changelog.md` — September 2026: timeout verdicts (Hello wait, device-only detection) drawn as a hollow *(timeout)* marker in the Network Timeline; standby time in Session Info shown with seconds and clipped to the enrollment window; MCP results that are too large answer with the fitting page size, cancelled calls stop on the server (agent release the same day carries only internal changes).

## 2026-09-09

* **Update**: `changelog/agent-changelog.md` — September 2026: ESP failures keep error code and failed step when the status page closes first (agent v2.0.1456).
* **Update**: `changelog/platform-changelog.md` — September 2026: ANALYZE-ESP-004 fires only on the agent's ESP timeout verdict; Entra device-registration (`0x801C…`) error codes in the catalog; published agent version visible within minutes; `not_exists` on a field matches a missing field.
* **Update**: `rules/analyze-rules/built-in-rules.md` — ANALYZE-ESP-004 row: new title and scope (fires on the agent's timeout verdict, silent on failures with an error code).

## 2026-09-08 (2)

* **Update**: `integrations/notifications.md`, `changelog/platform-changelog.md` — new **What's new** notification trigger: per-channel opt-in, one digest per batch of newly published changelog entries, off by default; Triggers table row plus the paragraph that separates it from the session triggers.
* **Update**: `changelog/platform-changelog.md` — September 2026 polish bullet: layout fixes, two-row rule cards, *Identification Confidence* badge naming.
* **Update**: `changelog/agent-changelog.md` — September 2026: Authenticode signing across agent, scripts and MSI; the one-time `Start-AutopilotMonitor.ps1` loader; captured script output up to 8,000 characters (agent v2.0.1454).

## 2026-09-08

* **Update**: `changelog/platform-changelog.md`, `changelog/agent-changelog.md` — intro sentence on the portal's What's new panel (Help → What's new, website bell, unread counter); September 2026 platform bullet for the panel itself.
* **Update**: `portal-guide/session-details-and-diagnosis.md`, `portal-guide/dashboard-and-sessions.md` — the timeline search now covers the event details: quoted phrases, `type=` / `message=` / `source=` / `data=` field qualifiers, and the two rules of the details search (values only, what you see is what you search); the dashboard search cross-reference names the shared grammar with its own field set.
* **Update**: `rules/gather-rules.md`, `changelog/*` — new section **Explaining error codes**: the per-rule opt-in that resolves `exitCode` / `errorCode` / `hresult` against the Windows/MSI/Intune catalog, why it is off by default, and that it needs an updated agent.
* **Update**: `portal-guide/audit-log-and-system-health.md`, `changelog/platform-changelog.md` — System Health: the MCP Server card reports *Starting instance…* with the attempt count while the endpoint wakes from zero instead of warning.

## 2026-09-07

* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — Inventory: the session Vulnerability Report's **Identification Confidence** badge (high/medium/low = how reliably publisher and version were read, not a vulnerability verdict) and the CVE Mapping column next to it.

## 2026-09-06 (2)

* **Update**: `changelog/platform-changelog.md` — September 2026 block: managed tenants on Pro (MSP), annotation note search, `X-MCP-Pretty` readable results, error reference in failure messages, Progress Portal lookup fix, security hardening and polish bullets.

## 2026-09-06

* **Update**: `rules/analyze-rules/concepts.md` — new section "Absence is not evidence": positive signals over `not_exists`, absence as suppression, the `ime_tracker_degraded` / `collector_degraded` coverage preconditions, and the `coverage` block of `get_session_summary`.
* **Update**: `integrations/ai-integration-mcp.md` — Session Analysis row: `get_session_summary` returns observation coverage with a `gaps` list.
* **Update**: `changelog/platform-changelog.md` — September 2026 block: observation coverage in the AI session summary; diagnostics upload event reports packaging counters.

## 2026-09-02

* **Update**: `concepts/roles-and-permissions.md` — MSP section: 2 managed tenants included, self-service setup (invite, accept, assign, remove with 24-hour slot hold), every tenant sees and can end its delegations.
* **Update**: `trust/security-faq.md` — Consent-aware bullet rewritten to the invitation-accept model; new "Bounded and paced" bullet (slots, 24-hour hold, customer revoke).
* **Update**: `plans.md` — Delegated administration row: 2 managed tenants, larger packages on request.
* **Update**: `reference/settings.md` — new "Delegated Access" section.
* **Update**: `changelog/platform-changelog.md` — September 2026 block: self-service delegated administration.
* **Update**: `integrations/ai-integration-mcp.md` — Rate limits: organization budget by account on the MCP Usage page; delegated (MSP) reads are charged to the managed tenant's own budget; `get_fleet_overview`.
* **Update**: `concepts/roles-and-permissions.md` — MSP guarantee row: AI usage follows the customer's plan and is visible to the customer.
* **Update**: `reference/settings.md` — MCP Usage row: organization budget by account incl. delegated administrators.
* **Update**: `changelog/platform-changelog.md` — September 2026 block: MCP quota for delegated reads follows the managed tenant.
* **Update**: `reference/settings.md` — Contact section: Company field, both fields optional on Community and required before a Pro trial.
* **Update**: `plans.md` — Pro trial hint names the contact-profile prerequisite.
* **Update**: `changelog/platform-changelog.md` — September 2026 block: Company field in Contact settings.
* **Update**: `changelog/platform-changelog.md` — September 2026 block: multi-select on the dashboard (Select button) for bulk delete / block.
* **Update**: `concepts/roles-and-permissions.md` — Delete Session row mentions the Select button for bulk delete / block.
* **Update**: `trust/security-faq.md` — Delete session wording covers deleting several sessions at once.
* **Update**: `changelog/platform-changelog.md`, `concepts/roles-and-permissions.md` — bulk actions are capped at 100 sessions; bulk deletes above 10 require typing `DELETE`.

## 2026-08-30

* **Update**: `reference/settings.md` — Local Admin Analyzer row: disabled accounts are checked as well, and Administrators-group membership is reported per account (unexpected admin members raise the finding's confidence).

## 2026-08-29

* **Update**: `rules/gather-rules.md` — On Event trigger: events produced by gather rules never act as a trigger; a rule cannot use its own output event type as its trigger.

## 2026-08-27 (2)

* **Update**: `getting-started/autopilot-device-preparation.md` — new "Device association" section (Microsoft's device association is GA; Device Association Validation matches by serial number, same Graph permission); Corporate Identifiers demoted to the alternative path.
* **Update**: `reference/settings.md` — Device Association Validation row under Enrollment Device Validation.
* **Update**: `getting-started/how-it-works.md`, `troubleshooting/faq.md` — Device Preparation scenario row and FAQ answers mention device association; the authentication FAQ lists all four validation methods.
* **Update**: `changelog/platform-changelog.md` — August 2026 entry for device association support.

## 2026-08-27

* **Update**: `concepts/sessions-and-statuses.md` — Timeouts: an expired grace window with a real user desktop observed and no failed app installs reconciles to Succeeded ("completed (assumed)"); a session whose agent hit its max lifetime is decided immediately instead of parking in Awaiting User. Awaiting User row in the status table updated to match.
* **Update**: `changelog/platform-changelog.md` — August 2026 entries for the new failure insights (blocked installers, blocked diagnostics uploads) and the completed-(assumed) reconcile.

## 2026-08-25 (2)

* **New**: `portal-guide/session-details-and-diagnosis.md` — "Filtering the event timeline": the search box matches event type, message and source, combines several terms with AND, and hides matches of a term written with a leading minus; quoting takes a term literally.
* **Update**: `changelog/platform-changelog.md` — August 2026 entry for excluding events from the session timeline.

## 2026-08-25

* **Update**: `concepts/agent-lifecycle-and-security.md` — Authentication: the device certificate is bound to your Microsoft Entra tenant; a certificate issued to a different tenant is refused.
* **Update**: `trust/security-faq.md` — "How does a device prove it is allowed to send data?": tenant binding added to the strict-validation list (the pinned Intune root CAs are shared by every Intune tenant, so chain validation alone only proves the certificate came from Intune). Last reviewed bumped to 25 August 2026.
* **Update**: `changelog/platform-changelog.md` — August 2026 entry for tenant-bound device certificates.

## 2026-08-23 (2)

* **Update**: `concepts/sessions-and-statuses.md` — verdict table: a self-deploying (kiosk / shared device) profile with Device Setup finished reconciles to Succeeded (no user phase to await); the agent's max-lifetime shutdown is classified from the evidence table, not listed as an explicit failure.
* **Update**: `changelog/platform-changelog.md` (self-deploying enrollments no longer parked as Awaiting User / Incomplete), `changelog/agent-changelog.md` (session registration after a reboot waits for the network link and retries longer).

## 2026-08-23

* **Update**: `plans.md` — Pro section and "At a glance" table now list the concrete Pro capabilities shown in the portal (everything in Community plus extended retention, higher rate limits, larger MCP quota, delegated MSP administration, bootstrap sessions, Unrestricted Mode, priority support); notes where the plan is shown in the portal (Settings → Tenant → Plan), the planned purchase channels and the one-time 30-day Pro trial (all "coming soon").
* **Update**: `reference/settings.md` — **RealmJoin Watcher** is listed under Agent Collectors and **Keep Awake During User-ESP** under Agent Parameters (both live under Settings → Agent → Agent Settings in the portal); **Integrity Bypass Analyzer** and **Detect OOBE Console Access (Shift+F10)** are documented under Agent Analyzers.
* **Update**: `changelog/platform-changelog.md` — August 2026 entry for the relocated RealmJoin Watcher and Keep Awake settings.
* **Update**: `troubleshooting/diagnostics-and-log-collection.md` — the default package description now matches what the agent collects: agent logs/state/spool/markers, IME logs, the Device Preparation bootstrapper event log on Device Preparation enrollments, RealmJoin logs when the RealmJoin Watcher is enabled; Windows Setup/Panther, SetupDiag and other event logs are Additional Log Paths. The built-in list and the platform-wide paths are shown read-only under Settings → Agent → Diagnostics Package.
* **Update**: `reference/settings.md` — Additional Log Paths row describes the read-only built-in and platform-wide lists and their collection conditions.
* **Update**: `changelog/agent-changelog.md` (RealmJoin logs and Device Preparation event log in diagnostics packages), `changelog/platform-changelog.md` (diagnostics package contents visible in the portal).
* **Update**: `trust/security-faq.md`, `trust/data-flows.md` — diagnostics package contents: agent logs and state, IME logs, session information, RealmJoin logs when enabled, and administrator-configured additional paths; packaging manifest mentioned. Review date advanced.

## 2026-08-22

* **Update**: `trust/data-flows.md` — transactional email provider is Mailchimp Transactional (Mandrill), used for the activation welcome message and the post-offboarding farewell message; it receives only the administrator's email address and the tenant domain, open/click tracking disabled. Review date advanced.

## 2026-08-21 (3)

* **Update**: `reference/settings.md`, `reference/bootstrap-script-and-tokens.md`, `plans.md` — Bootstrap Sessions is now a Pro-plan capability activated on request (like Unrestricted Mode); the Community "unlock on request" option is removed.

## 2026-08-21 (2)

* **Update**: `changelog/platform-changelog.md`, `changelog/agent-changelog.md` — recent entries (June–August 2026) condensed to the short reference style: one bold title plus 1–2 sentences (platform) / one short sentence per bullet (agent); no content added or removed, links unchanged.

## 2026-08-21

* **Update**: `reference/settings.md` — new Agent Parameter "Set Delivery Optimization Group ID" (default Disabled): sets the `DOGroupId` policy to a GUID fingerprinted from the local network (default gateway IP + MAC) so devices behind the same gateway form one DO peering group; requires DO Download Mode Group (2) via Intune, never overwrites an existing `DOGroupId`/`DOGroupIdSource` policy.

* **New**: `troubleshooting/app-registration-migration.md` — migration from the previous Entra multi-tenant app registration (`1a400946-…`) to the new one (`886ab5e2-…`): what the two applications are, the one-time admin consent in **Settings → Autopilot Validation** (or **Detect existing access**), what does not carry over (optional Graph add-on grants, direct enterprise-app role assignments), and how to safely delete the previous app after migrating. FAQ entry added in `troubleshooting/faq.md`; registered in `SUMMARY.md` and `index.md`.
* **Update**: `reference/optional-graph-permissions.md` — the `Grant-AutopilotMonitorAddOn.ps1` script now signs in via the ambient identity when run in Azure Cloud Shell (no device-code flow, which Conditional Access commonly blocks) and falls back to interactive sign-in elsewhere; Cloud Shell recommended as the run environment, troubleshooting rows adjusted. New `All` meta-feature: `-Features All` grants every optional capability in one run, `-Features All -Revoke` removes them all.
* **Update**: `rules/analyze-rules/built-in-rules.md` — new device rules ANALYZE-DEV-009 (Battery Critically Low During Enrollment, high) and ANALYZE-DEV-010 (Enrollment Switched From AC to Battery Power, warning), fed by the agent's live power watcher (`power_state_change` events with 50/30/15 % battery thresholds).
* **Update**: `rules/analyze-rules/built-in-rules.md` — new device rule ANALYZE-DEV-012 (Device Entered Standby During Enrollment, info): the agent now records completed sleep/hibernate/Modern-Standby episodes and system clock changes from the Windows event log; the session timeline shows both, and long quiet gaps caused by a sleeping device are explained instead of looking like hangs.
* **Update**: `portal-guide/fleet-health.md` — app install times measure the final install attempt (multi-pass IME processing; no queue wait or inter-pass idle time); Slowest Apps wording aligned.
* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — apps table and per-app charts renamed to install time (final attempt), ×N multi-pass marker in Affected Sessions, regression-banner example numbers updated.
* **Update**: `integrations/notifications.md` — "App version installs slower" row: median install time is the final install attempt.
* **Update**: `changelog/platform-changelog.md`, `changelog/agent-changelog.md` — August 2026 entries for the attempt-based install-time measurement (platform metrics + time attribution; agent event payloads).

## 2026-08-18

* **New**: `getting-started/autopilot-device-preparation.md` — Device Preparation (Autopilot v2) monitoring guide: why the flow differs (apps before scripts, no ESP, never Autopilot-registered), agent delivery as an MSI line-of-business app assigned to the Device Preparation policy's enrollment-time device group, Corporate Identifier validation via manufacturer/model/serial CSV, portal behavior, limitations, and the early-support feedback channel (GitHub issues).
* **Update**: `getting-started/how-it-works.md` — new **Supported enrollment scenarios** section: the canonical scenario table (user-driven, pre-provisioning, self-deploying, Device Preparation, Windows 365; Entra join and Hybrid join).
* **Update**: `troubleshooting/faq.md` — scenario answer now covers Entra/Hybrid join and links the Device Preparation page; deploy answer mentions the MSI line-of-business channel for Device Preparation.
* **Update**: `getting-started/requirements-and-access.md`, `getting-started/deploy-the-agent.md`, `reference/bootstrap-script-and-tokens.md`, `index.md`, `SUMMARY.md` — aligned to the scenario overview and the new Device Preparation page.

## 2026-08-17

* **New**: `troubleshooting/hybrid-join-stuck-in-account-setup.md` — the second hybrid failure mode: device hybrid join succeeds but the signed-in user never establishes Entra user affinity (no PRT), so Account Setup re-runs on every logon and the Windows Hello wizard never appears. Recognition (AzureAdPrt : NO, overdue sign-in warnings across reboots, ESP 0/x), causes (no DC line of sight at the logon screen / user-context-only VPN, sync scope, UPN suffix, blocked endpoints), ordered checks, Hello-on-hybrid guidance (cloud Kerberos trust, explicit disable), and structural mitigations (pre-provisioning, wired first sign-in, update deferral). Cross-linked with the late-device-registration article.

## 2026-08-15

* **Update**: `portal-guide/progress-portal.md` — the serial number is the access key for roleless users: the full, exact serial (or exact device name) is required and ties every view of a device, including live updates, to it; users with a portal role keep partial search. Rollout tip notes the serial doubles as the access key.
* **Update**: `trust/security-faq.md` — Tenant Isolation: roleless Progress Portal users present the device serial for every session view (search, reads, live stream); no device list reaches the browser and a session identifier alone grants nothing. Last-reviewed date bumped.

## 2026-08-14

* **Update**: `rules/analyze-rules/concepts.md` — new section **Evaluation triggers — when a rule runs**: the enrollment-end default, the `whiteglove_sealed` and `on_event:<eventType>` interim triggers, how Preliminary/Resolved findings behave (single notification, no mid-run session failure, enrollment-end-only statistics), interim-safe rule guidance, and the blocked high-frequency trigger types.
* **Update**: `rules/analyze-rules/built-in-rules.md` — catalog caught up to the shipped set (32 → 43 rules): added ANALYZE-APP-014/015, ESP-005/006, ENRL-003/004/005, DEV-006/007, ID-004, SEC-008; ENRL-002 entry now points at the user-phase reading and ID-004.
* **Update**: `rules/analyze-rules/README.md` — portal section: **Evaluation triggers** bullet (editor section, Preliminary findings).
* **Update**: `changelog/platform-changelog.md` — August 2026 entry for interim rule evaluation (evaluation triggers, Preliminary/Resolved findings, ANALYZE-ID-004 and ANALYZE-APP-015).

## 2026-08-13

* **Update**: `portal-guide/session-details-and-diagnosis.md` — the Analysis stack bullet now covers both fleet-context notes on a finding card ("fires on X %" over 30 days, "fired in N enrollments in the last 14 days") and the **View sessions** link that opens the dashboard filtered to the enrollments where the rule fired.
* **Update**: `portal-guide/software-inventory-and-vulnerabilities.md` — per-app deep dive: **median install duration by app version** chart (measured installs only) and the **duration regression banner** (median vs. previous version, sample counts, one-time admin notification, self-clearing).
* **Update**: `integrations/notifications.md` — In-portal alerts table: new **App version installs slower** row (Tenant Admins, once per app/version, links to the app detail page).
* **Update**: `changelog/platform-changelog.md` — August 2026 entries for app-version duration regression alerts and fleet context on analysis findings.

## 2026-08-12

* **Update**: `portal-guide/session-details-and-diagnosis.md` — the Annotations section documents the new sidebar **Annotations** overview page (under *Monitoring*): every annotation in the tenant, filterable by verdict and role, each row deep-linking to its session's annotation section.

## 2026-08-11

* **Update**: `portal-guide/session-details-and-diagnosis.md` — new **Annotations** section: per-role human verdicts on a session's analysis (verdict vocabulary, who can write which annotation, Viewers read-only, collapsed-by-default behavior, rule-quality feedback loop, inclusion in session-report packages) plus the stack bullet linking to it. `integrations/ai-integration-mcp.md` — `get_session_summary` now lists annotations among its returned data.

## 2026-08-10 (3)

* **Update**: `changelog/platform-changelog.md` — the Early March 2026 email-notifications entry is phase-neutral: the welcome email is sent "when a tenant joins the service".

## 2026-08-10 (2)

* **Update**: `rules/gather-rules.md` — WMI collector documents property-list queries (`SELECT BatteryStatus FROM Win32_Battery`) alongside `SELECT *`, with a hint pairing them with emit mode On change; the guardrails section describes the class-based WMI rule (projections and `WHERE` allowed), the portal's enable-gating for not-allow-listed targets ("Blocked on devices" badge, GitHub-issue path for allow-list requests), and that a custom rule's Author is set from the creating account. `changelog/agent-changelog.md` + `changelog/platform-changelog.md` — August 2026 entries for the above.

## 2026-08-10

* **Update**: `reference/optional-graph-permissions.md` — new **Downloading the script** section: `Grant-AutopilotMonitorAddOn.ps1` is published on the download host next to the agent artifacts, with a direct link and an `irm … -OutFile` one-liner; the how-it-works step and the admin-UI hint now reflect that the copied command downloads the script before running it.

## 2026-08-08 (2)

* **New page**: `getting-started/windows-365-cloud-pcs.md` — Windows 365 Cloud PC support as an opt-in per tenant: why Cloud PCs differ (headless provisioning, never Autopilot-registered), enabling Cloud PC validation (`W365CloudPcValidation` add-on with `CloudPC.Read.All` plus the settings toggle), the additional dynamic Cloud PC device group for the bootstrapper assignment, the Cloud PC flag in sessions and the "Not registered" badge, and the limitations (headless phase not monitored, Frontline shared-mode one-time install). Registered in `SUMMARY.md` after Deploy the Agent.
* **Update**: `reference/settings.md` — third Enrollment Device Validation row for **Windows 365 Cloud PC Validation**; the at-least-one-method hint now covers all methods. `reference/optional-graph-permissions.md` — feature table row for `W365CloudPcValidation` / `CloudPC.Read.All`. `getting-started/deploy-the-agent.md` — the guard exemption paragraph now names both triggers (Windows Backup for Organizations, Cloud PC first connect with the waived uptime guard), and the assignment section points Windows 365 tenants at the Cloud PC group. `troubleshooting/faq.md` — new question "Does Autopilot Monitor support Windows 365 Cloud PCs?"; the supported-scenarios answer mentions Cloud PCs.

## 2026-08-08

* **Update**: `changelog/platform-changelog.md` — new **August 2026** block: Windows 365 Cloud PC support (opt-in Cloud PC validation via Graph add-on, Cloud PC badge in Devices Not Registered), AI-assisted rule authoring via MCP, log-pattern testing with the agent's exact engine, the time-zone-skew duration fix, the duplicate Pre-Provisioning webhook fix with traffic-light notification titles, the device-validation toggle persistence fix, and a mobile & UX polish bullet.

## 2026-08-03

* **Update**: `troubleshooting/faq.md` — new Setup & Agent question **"Do I need to update the bootstrap script in Intune?"**: the Intune copy is static while the script evolves, an outdated copy can silently skip enrollments (Windows Backup for Organizations restore as the example), how to compare versions, and that actionable updates are flagged in the Platform Changelog. `getting-started/deploy-the-agent.md`: matching hint under step 1 that the script does not update itself, linking to the changelog and the FAQ.

## 2026-08-01

* **Update**: `troubleshooting/service-announcements.md` — the three cleanup-incident entries (2026-04-16 Breaking, 2026-04-16 Transparency Note, 2026-05-19 Resolution) are consolidated into a single **Resolved** entry dated 2026-05-19: safe deletion procedures in place — both deletion paths create a backup first and offer a way back, with a brief note on the preview-phase cleanup that prompted them.

## 2026-07-31

* **Update**: Public availability — the invite-only framing is removed across the bundle. `getting-started/requirements-and-access.md`: the access section is now **Getting access — tenant activation**: sign-in queues the tenant for activation automatically (usually done within a couple of minutes, screen advances on its own, optional email notification); the instability warning is reworded to continuous active development on the Community plan. `plans.md`: Community is *available now*, access is self-service with an activation step, the invite-only and preview-caveat wording is gone. `README.md` hint, `troubleshooting/faq.md` (free question), and `reference/settings.md` (contact-seed sentence) updated to match. `changelog/platform-changelog.md`: intro no longer scoped to a preview phase; new Late-July entry for public availability with tenant activation. `trust/security-faq.md`: SLA answer describes Community as free and publicly available without availability guarantee (frontmatter timestamp synced to the visible review date). `trust/data-flows.md`: Resend row now says "welcome message sent when a tenant is activated"; review date advanced to 31 July 2026.

## 2026-07-27 (2)

* **Update**: `changelog/platform-changelog.md` — the July 2026 section is split into **Late July** and **Early July**; entry descriptions were shortened to match the June style. New Late-July entries: on-demand log collection, finished-only success/app-failure rates, the portal navigation-freeze fix, automatic recovery from portal deployments, and mobile & dark-mode polish.

## 2026-07-27

* **Update**: `portal-guide/fleet-health.md` — two new sections. **Time attribution**: the six-segment split (device preparation, apps/ESP, identity & Hello, user ESP, desktop handoff, unattributed) as stacked medians per enrollment class, never mixed across classes, fixed to the last 30 days independent of the range selector, shown only from 20 clean sessions per class with flagged/missing sessions disclosed; plus the top ESP-blocking apps whose *"Removing it saves"* column is stated as an *"up to"* upper bound. **First-time-right**: the rate over completed device journeys with its 20-journey gate and placeholder-serial exclusion, weekly trend, attempts-until-success histogram, and the repeat-devices list (empty in the aggregated cross-tenant view). The page intro now names the time-attribution exception to the 7/30/90 selector, *Slowest Apps* states that durations and the ranking cover measured installs only (skipped installs excluded, counted separately), and *How to use it* answers "enrollment takes too long" and "how much rework is my fleet causing".

* **Update**: `portal-guide/session-details-and-diagnosis.md` — **Device history**: the *"Attempt N for this device"* banner, the expandable list of the device's last 20 finished enrollments with status, duration and pre-provisioning/Device Preparation/admin-marked badges, matched by serial number. **Time attribution**: the breakdown below the phase timeline for enrollments with a final verdict — the bar always sums to the recorded enrollment duration with an explicit unattributed remainder, reboot time reported beside the bar rather than as a slice, ESP-blocking apps with the critical-path total and an *unknown, not zero* state, and the data-quality chips. Install Progress rows now describe the Click-to-Run / RealmJoin source pills.

* **Update**: `concepts/sessions-and-statuses.md` — new **Device journeys & attempts** section as the shared definition behind the banner and the first-time-right rate: matching by serial number with placeholder serials excluded, only finished sessions count as attempts, a pre-provisioning enrollment is one attempt, the journey ends at the first success (open journeys never count), and a gap of more than 30 days starts a new journey.

* **Update**: `rules/analyze-rules/README.md` — the rule card lists the 30-day fire sparkline and the **↑ Regression** badge, and a new **Regression detection** section states the conditions (7-day rate at least twice the preceding 28-day baseline, statistically separated, at least 5 hit sessions and 20 evaluated sessions), the skipped cases (rules younger than about a month, edited inside the window, without a baseline), the bell notification with its numbers and dimension correlation, one alert per episode, and that gather rules are not covered.

* **Update**: `integrations/notifications.md` — new **In-portal alerts** table for the bell notifications that deliberately do not use the webhook: rule-frequency regression, devices with an incompatible TPM, hardware rejection (which also goes to the webhook), and the SLA alerts, each with its audience.

* **Update**: `integrations/ai-integration-mcp.md` — `get_time_attribution` and `get_device_history` added to the tool table, `get_rule_stats` noted as carrying active rule regressions, and two matching example prompts.

* **Update**: `reference/settings.md` — Hardware Whitelist documents the **Devices with Incompatible TPM** panel: the last 14 days of devices whose TPM cannot sign with RSA-PSS, why the agent can never authenticate from them, the firmware-update-or-replace remediation, and why the reported values are labelled unverified.

* **Update**: `changelog/platform-changelog.md` — July 2026 entries for time attribution, first-time-right, device history, rule regression detection, measured-installs-only app durations, install-row source pills, and the incompatible-TPM surface.

## 2026-07-25

* **Update**: `trust/security-faq.md` — *How do diagnostics uploads work?* covers both opt-in paths into hosted upload (the settings UI and the one-step dialog offered on a session), each behind the *"data leaves your tenant"* disclosure, and describes **on-demand collection**: an administrator or operator of the tenant can request a package from a running enrollment, it collects the configured paths and nothing wider, it is delivered with the agent's next check-in, and request and outcome appear as events on the session timeline. Review date advanced to 25 July 2026.

## 2026-07-24

* **Update**: `concepts/roles-and-permissions.md` — the **Operator** role now sees the tenant's settings read-only: all values are visible with secrets redacted, and the pages carry no save controls. Bootstrap Token management (if granted) is unchanged, and Operators can submit diagnostic files to support. Configuration changes, member management, validation gates, and offboarding remain with Tenant Admins. The `reference/settings.md` introduction states the same split.

* **Update**: `portal-guide/session-details-and-diagnosis.md` — documented **On-demand log collection**: the **Collect Logs** header action on a running session asks the agent to build and upload a diagnostics package immediately (delivered with the agent's next check-in, tracked live on the button, `-server-requested` file-name suffix). Available to Admins and Operators once diagnostics upload is configured; for unconfigured tenants the button is visible but disabled, and a Tenant Admin gets a one-step dialog that enables hosted storage with mode *On Failure Only* and collects right away. `reference/settings.md` (Diagnostics Package → Upload Mode) cross-references the feature and states that on-demand collection works in every enabled mode, including *On Failure Only*.

## 2026-07-23

* **Update**: `rules/gather-rules.md` — the approved registry prefixes now include the Autopilot/OOBE enrollment tracking state (`SOFTWARE\Microsoft\Windows\Autopilot`, covering the ESP's `EnrollmentStatusTracking` policy-provider registrations), so custom rules can target e.g. the presence or absence of a specific ESP policy provider. Enforcement is on the agent; the addition takes effect with the next agent release.

* **Update**: `reference/settings.md` — **Allowed Local Accounts** (Local Admin Analyzer) entries support wildcards: `*` matches any sequence of characters, `?` exactly one (e.g. `adm-*` for generated admin accounts). Matching is case-insensitive and covers account names and profile folders.

## 2026-07-22

* **Update**: Rewrote **Security guardrails** in `rules/gather-rules.md`. A gather rule is stated as a declarative collector definition rather than a script, with a per-collector table of what is enforced, the standing output/count/time limits, and a `danger` hint listing the hard blocks that hold under every configuration — `C:\Users`, the SAM/SECURITY/SYSTEM hives, the Security and PowerShell event logs, downloads, user creation, boot configuration, persistence, and destructive operations. Event Log targets are now allow-listed and documented as such. Points at `rules/guardrails.json` in the public repository as the definitive list. Removed the claim that the allow-lists are displayed inline in the portal; the duplicate Unrestricted Mode hint is gone, and the remaining one states that a tenant administrator cannot enable the mode alone.

* **Update**: `trust/security-faq.md` — expanded *Can administrators make the agent collect more?* along the same lines, added *How do you know the isolation actually holds?* under Tenant Isolation (the endpoint-enumerating catalog test, the tenant-scoping test, and the fail-closed assertions), and rewrote *How is the code tested and reviewed?* into four layers: the suite gating every pull request and merge, CodeQL on both languages, automated dependency updates, and the recurring per-component architecture and security reviews. Review date advanced to 22 July 2026.

* **Update**: `troubleshooting/faq.md` — the data-location answer now leads with Germany West Central as the answer and explains the West Europe front-end as a static-asset host that stores no customer data, rather than presenting the two regions side by side.

## 2026-07-21

* **Update**: This bundle is now the corpus behind the MCP server's `search_docs` tool, which answers product questions from the documentation and cites the page it used. Documented the tool in `integrations/ai-integration-mcp.md` (tool table, how it differs from `search_knowledge`, example prompt). Added a convention to `index.md`: the corpus is built into the MCP container image, so changes here reach AI clients only after an MCP redeploy, and `/health` on the MCP server reports the bundle commit it was built from.

* **Update**: Documented the new **Tenant → Contact** setting — the address used to reach a tenant about the service itself (technical problem, security matter, change needing attention), purpose-limited to service communication and never used for marketing or shared. Added to `reference/settings.md` under Tenant, and to the recommended-configuration list in `getting-started/portal-setup.md`.

* **Creation**: Added a **Trust & Security** section — `trust/security-faq.md` and `trust/data-flows.md` — written to be forwarded as-is to a customer's security or data protection reviewer. The FAQ covers what the agent collects, identity and access, tenant isolation including the delegated (MSP) boundary, data residency and encryption, retention and deletion, contracting, and an explicit "What we do not do (yet)" section. The data-flows page maps every outbound connection by what actually happens to customer data; the contractual side stays with the data processing agreement, which these pages point to rather than restate. Both pages carry a `timestamp` and a visible "Last reviewed" date, and state that they describe the service as of that date rather than forming a contractual commitment. Records that glueckkanja AG operates the service and is the counterparty on both plans, with Oliver Kieselbach as the named creator and maintainer of the open-source project and the Community edition. Wired into `SUMMARY.md` and `index.md`.

## 2026-07-20

* **Creation**: Added `reference/network-endpoints.md` — customer-facing firewall/proxy allow-list of the outbound HTTPS (443, TLS 1.2+) hosts Autopilot Monitor uses: the four AM-operated endpoints (`download.`, `autopilotmonitor-api-eu.azurewebsites.net`, `www.`, `mcp.`), the feature-dependent diagnostics blob host, and a note on the Microsoft/Azure platform dependencies (Entra sign-in, SignalR, App Insights) already covered by standard M365/Intune baselines. Reused the mTLS TLS-inspection-exclusion warning. Wired into `SUMMARY.md` and `index.md` under Reference; added a cross-link from `getting-started/requirements-and-access.md`.

## 2026-07-18

* **Update**: Added a **Resolved** entry to `troubleshooting/service-announcements.md` — the scheduled infrastructure maintenance completed successfully ahead of the announced window on 18 Jul; platform fully operational, no data lost, irregularities → GitHub issue. Removed the temporary maintenance `warning` hint from the `README.md` Welcome page.

## 2026-07-14

* **Update**: Added a **Scheduled** entry to `troubleshooting/service-announcements.md` announcing planned infrastructure maintenance (Sat 18 Jul – Mon 20 Jul 2026, 00:00 CEST) during which the platform is unavailable; agents buffer locally and re-sync afterwards. Linked from the portal dashboard and landing-page maintenance banners. Also added a temporary `warning` hint at the top of the `README.md` Welcome page pointing to the announcement.

## 2026-07-13

* **Creation**: Added `reference/optional-graph-permissions.md` — customer-facing how-to for opt-in tenant-side Microsoft Graph add-on permissions (`appRoleAssignment` grants via `Grant-AutopilotMonitorAddOn.ps1`), migrated from the contributor tech-docs bundle where it did not belong. Wired into `SUMMARY.md` and `index.md` under Reference; added a pointer from `reference/settings.md`.

* **Creation**: Converted the customer documentation repository into an OKF v0.1 knowledge bundle — added `type` and `tags` YAML frontmatter fields to all 38 content pages (existing GitBook `description` fields kept as the OKF `description`), created `index.md` (bundle entry point) and this log. GitBook structure files (`README.md`, `SUMMARY.md`, `.gitbook.yaml`) are unchanged.
