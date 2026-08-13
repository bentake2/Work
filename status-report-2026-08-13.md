# Status Report — Platform Issues Sync
**Date:** 2026-08-13  
**Source:** Meeting notes (platform issues: jurisdiction, GPS integration, core/camera status, migration hold, help desk SLA)

---

## Integration coverage

| Tool | Status | What was checked |
|------|--------|------------------|
| **Slack** | Connected | Searched public + private channels for Forest Hills, Kent ISD/Kent County, Rockford, Sparta, jurisdiction/sharing, Centegix/Syntegix, Covert Track, migration/interagency sharing, oversubscription alerts, CSM transition |
| **Zoom** | Not authenticated (`needsAuth`) | Could not search meeting recordings or transcripts |
| **Salesforce** | Not authenticated (`needsAuth`) | Could not look up accounts, case numbers, or SLA status for Kent County, Grand Rapids PD, Forest Hills, Rockford, Sparta, or Kent ISD |

---

## Checklist

### Benjamin Kotey (me)

#### P0 — Blocking

- [ ] **Audit Kent ISD core and refresh Vigilant appliance API; then repeat for Rockford and other affected school districts**
  - **Owner:** Benjamin
  - **Status:** In progress
  - **Source:** "Audit Kent ISD core first, then Rockford and other school districts; refresh vigilant appliance API as needed"
  - **Slack:** No `#vigilant appliance Kent ISD` hits. Jun 24 Avigilon external-appliance incident thread (Benjamin, Sam Shin, Bert Jean) shows streams returning valid H.264 via ffprobe while FususONE UI shows black screen — back-end path may be healthy while status/display is wrong. `#fusus_oversubscribed_core_alerts` firing daily through Aug 13.

- [ ] **Investigate false oversubscription/bandwidth error on KISD-Main Elite (~13% actual usage)**
  - **Owner:** Benjamin
  - **Status:** Not started
  - **Source:** "Investigate false oversubscription/bandwidth error on KISD-Main Elite despite ~13% bandwidth usage"
  - **Slack:** No KISD-Main Elite-specific thread. Datadog oversubscription alerts active Aug 11–13. Elite max capacity ~180 Mbps per prior internal guidance.

- [ ] **Resolve Kent ISD & Forest Hills external appliance failures (cores show limited back-end connectivity despite appearing connected)**
  - **Owner:** Benjamin
  - **Status:** In progress
  - **Source:** "Kent ISD & Forest Hills external appliances not functioning correctly; cores show limited connectivity on back end despite appearing connected"
  - **Slack:** Tim Jiang (Jun 23, `#rto-streaming-services-ask`): Forest Hills Avigilon 10.199.2.75 healthy — fmp4 returns 200, plays in browser; evidence points to client/app-side issue, not proxy. Jun 18 `#kentcso-fusus-escalation`: Benjamin noted Centegix token work in progress alongside Forest Hills schools.

#### P1 — Committed

- [ ] **Complete jurisdiction fix for all remaining donor orgs; test PD visibility; send confirmation email**
  - **Owner:** Benjamin
  - **Status:** In progress (~10 orgs corrected; remainder pending)
  - **Source:** "Donor orgs will be set to county-to-state jurisdiction to resolve PD visibility in share lists" / "~10 orgs already corrected, remainder in progress"
  - **Slack:** `#1xp-finish-upgrade-respond-to-fusus` documents jurisdiction logic in `sharing_filters.py` (state match for DONOR-type orgs). Jul cherry-picks re-enabled sharing to Donor orgs after customer complaints.

- [ ] **Investigate separate Centegix/Syntegix direct token for Forest Hills Connect site**
  - **Owner:** Benjamin
  - **Status:** In progress
  - **Source:** "Forest Hills Schools Connect site needs its own direct token rather than relying on shared layer — Benjamin to investigate"
  - **Slack:** Jun 18 `#kentcso-fusus-escalation` — Benjamin: "they are working on the Centegix token im working on the forest hills schools stuff."

- [ ] **Send Tuesday follow-up meeting invite to team (include Jack)**
  - **Owner:** Benjamin
  - **Status:** Not started
  - **Source:** "Benjamin: Send Tuesday meeting invite to team (including Jack) for follow-up on all open items"
  - **Slack:** Aug 13 `#kentcso-fusus-escalation` — Jack asked Benjamin for the recurring Kent County meeting; Benjamin offered to add him.

- [ ] **Research Covert Track/3SI post-acquisition status; share RSS feed guide with integrations dev; identify alternative GPS platforms**
  - **Owner:** Benjamin
  - **Status:** Not started
  - **Source:** "Covert Track/3SI integration status post-acquisition — Benjamin to contact integrations dev team" / "share RSS feed guide with integrations dev team; identify alternative GPS tracker platforms"
  - **Slack:** No relevant threads found for Covert Track or 3SI.

#### P2 — Pending / Investigation

- [ ] **Contact integrations dev team on Covert Track/3SI integration roadmap**
  - **Owner:** Benjamin
  - **Status:** Waiting on integrations dev team
  - **Source:** "Covert Track/3SI integration status post-acquisition — Benjamin to contact integrations dev team"
  - **Slack:** Nothing found.

---

### Jack Reyes-Guerra

#### P1 — Committed

- [ ] **Engage sharing team on interagency sharing (beyond ALPR) release timeline**
  - **Owner:** Jack
  - **Status:** Not started
  - **Source:** "Whether interagency sharing (beyond ALPR) is close to release — Jack to engage sharing team"
  - **Slack:** Aug 12 `#fusus-ask` — Kevin Watson (Kent County, $27M deal) asking for inter-agency camera sharing ETA; holding 1XP migration. Lisa Blau-Elliott: CCTV already shareable between CCTV-level customers in US1; ALPR shareable soon; Axon devices no ETA. Active internal call being scheduled — migration hold rationale may be based on outdated info.

- [ ] **Engage migration team on path for agencies with existing e.com accounts (Kent County, Grand Rapids PD)**
  - **Owner:** Jack
  - **Status:** Not started
  - **Source:** "Migration path details for agencies with existing e.com accounts (e.g., Kent County, Grand Rapids PD) — Jack to engage migration team"
  - **Slack:** Jul 1 DM (Benjamin ↔ Cassidy Reynolds) — Kent County SD users logged out after ~2 hrs post E.com link; inactivity setting partially helped but issue persists. Aug 12 `#fusus-ask` thread confirms Kent County still holding on 1XP.

- [ ] **Review open tickets on Ryan's account and provide feedback**
  - **Owner:** Jack
  - **Status:** Not started
  - **Source:** "Open ticket audit — Jack to review and provide feedback on outstanding tickets" / "Jack: … review open tickets for Ryan's account"
  - **Slack:** No Ryan-account ticket audit thread found.

#### P2 — Pending / Investigation

- [ ] **Confirm permanent CSM backfill timeline for Courtney's accounts**
  - **Owner:** Jack (interim) / Axon staffing
  - **Status:** Waiting on permanent CSM assignment (~1 month per notes)
  - **Source:** "Courtney backfill: permanent CSM replacement expected within the next month"
  - **Slack:** Jun 24 `#kentcso-fusus-escalation` — Courtney's last day; Jack added as temporary CSM for Kent County with Thursday standing Fusus meeting.

---

### Ryan Long / Jeremy

#### P0 — Blocking

- [ ] **Physically reconnect Rockford core NIC from port 3 (backup) to port 1 or 2**
  - **Owner:** Ryan / Jeremy
  - **Status:** Not started (on-site physical fix)
  - **Source:** "Rockford core connectivity: NIC plugged into 3rd (backup) port instead of NIC 1 or 2 — physical fix required on-site"
  - **Slack:** No Rockford-specific recent thread. General `#fusus-network-support` guidance: switch NICs, power cycle, verify switch port before RMA.

#### P1 — Committed

- [ ] **Confirm Rockford core stable post-NIC move (already online on 10.1.10.6, fully updated, no firewall issues)**
  - **Owner:** Ryan / Jeremy → Benjamin to verify
  - **Status:** Partially resolved (online but wrong port)
  - **Source:** "Core online confirmed: Rockford unit is online, fully updated, on 10.1.10.6 network, no firewall issues detected"
  - **Slack:** N/A

---

### Org-wide / systemic (no single owner in notes)

#### P0 — Blocking

- [ ] **Address core/camera status display inaccuracy across Forest Hills, Kent ISD, Rockford, Sparta**
  - **Owner:** Unassigned in notes (Benjamin auditing cores)
  - **Status:** Blocked — root cause not confirmed
  - **Source:** "Core/camera status display inaccuracy across Forest Hills, Kent ISD, Rockford, Sparta — showing incorrect up/down states and false oversubscription errors"
  - **Slack:** `#fusus_oversubscribed_core_alerts` Datadog alerts firing daily Aug 11–13. Jun Avigilon incident: streams valid at API level but UI shows failures — possible display/monitoring bug vs. actual outage.

- [ ] **Escalate Sparta help desk ticket (4 months unresolved; response only just received)**
  - **Owner:** Jack (per escalation path) / help desk
  - **Status:** Blocked — SLA breach
  - **Source:** "Sparta help desk ticket unresolved for 4 months — response only just received"
  - **Slack:** No Sparta MI school-district ticket found. `#legacy_fusus_org_migration_to_sign_in_with_axon` Aug 12 — unrelated org with help desk contact "corresponded last week."

#### P1 — Committed

- [ ] **Hold YourEvidence.com migration until interagency sharing available**
  - **Owner:** Decision made — Jack to validate timeline
  - **Status:** On hold (decision confirmed in meeting)
  - **Source:** "Decision to delay e.com migration until interagency sharing is available, avoiding mass basic license provisioning"
  - **Slack:** Aug 12 `#fusus-ask` — internal debate whether hold is still justified; Lisa indicates CCTV sharing may already be available in US1.

- [ ] **Improve help desk SLA performance (54% within 24 hrs; equal priority on all emails)**
  - **Owner:** Unassigned
  - **Status:** Not started
  - **Source:** "Help desk SLA: only 54% of tickets answered within 24 hours; all emails treated with equal priority"
  - **Slack:** No recent SLA metrics thread. Escalation path confirmed: call in directly or forward to Jack with case number.

---

## Status report

### Resolved or clarified since prior threads

- **Sharing root cause identified:** Org jurisdiction misconfiguration (locality/county/state/federal) — ~10 donor orgs corrected; fix path is county-to-state for donor orgs.
- **Rockford core:** Online, updated, on 10.1.10.6, no firewall block — but NIC still on backup port 3; needs on-site physical move before considered fully resolved.
- **Escalation path confirmed:** Urgent help desk → call in or forward to Jack with case number.

### Newly blocked or at risk

- **Migration hold may be based on stale assumptions.** Aug 12 `#fusus-ask` thread suggests Kent County ($27M deal, 28 new Outposts) is delaying 1XP migration for inter-agency sharing that may partially exist today (CCTV between CCTV-level tenants in US1). Internal alignment call in progress — Jack's sharing-team engagement is time-sensitive.
- **Status display vs. actual connectivity diverging.** Multiple districts show false up/down and oversubscription despite back-end streams sometimes validating (Avigilon/ffprobe). Datadog oversubscription alerts still firing daily — customers may see phantom capacity warnings.
- **Sparta ticket at 4 months** is an active SLA breach; no Slack trail found to cross-reference case number — Salesforce lookup blocked.

### Stalled items

- **Centegix/Syntegix Forest Hills token** — mentioned Jun 18; no Aug update in Slack beyond general Forest Hills streaming investigation (different issue: Avigilon UI black screen vs. Centegix token).
- **Courtney CSM backfill** — Jack interim since Jun 24 (~7 weeks); permanent replacement "within next month" per meeting notes but no Slack confirmation of hire/backfill progress.
- **Covert Track/3SI** — zero Slack signal; integration status unknown post-acquisition.

### Open questions

1. **Is the migration hold still valid?** Does Kent County need inter-agency sharing that isn't already available for CCTV in US1? (Lisa vs. Kevin Watson thread unresolved.)
2. **Sparta ticket number?** Needed for Jack escalation and Salesforce lookup once auth is available.
3. **Status display bug vs. real outage?** Are Forest Hills/Kent ISD/Rockford/Sparta cores actually down, or is monitoring/UI misreporting? (Tim Jiang's Forest Hills data suggests the latter for at least one site.)
4. **Permanent CSM for Kent County?** Who and when — Jack is interim; Thursday meeting cadence exists but Jack didn't have recurring invite as of Aug 13.
5. **Zoom transcript/recording** — unavailable; any decisions, deadlines, or dollar figures from the meeting itself not captured in notes cannot be verified.

---

## Next meeting

**Tuesday (next week)** — Benjamin to send invite; Jack to join or provide async updates.
