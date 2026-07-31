# ZeroEyes AI Integration SOP

## Overview

ZeroEyes is a third-party, human-verified AI gun-detection partner. It runs on the customer’s existing cameras (configured and monitored by ZeroEyes). When ZeroEyes verifies a firearm-related alert, it sends event data into Axon Fusus so agencies see **real-time alert notifications**, **automatic incident placement on the Fusus map**, and **alert details** inside FususONE.

This is **not** acoustic gunshot detection (e.g., ShotSpotter). ZeroEyes detects **visible firearms** via camera analytics plus ZeroEyes Operations Center (ZOC) verification.

**Technical path (current):** Inbound webhook to **Fieldwatch** (`fieldwatch-api`), authenticated with an **Integration Auth Token** (not legacy alarm username/password or Base64 credentials).

**Operational path:** Customers typically request the integration from the **Fusus App Store**; internal teams enable the integration, mint credentials, and coordinate handoff to **ZeroEyes** for vendor-side configuration.

---

## Prerequisites

| Area | Requirement |
|------|-------------|
| **Licensing** | Active **ZeroEyes subscription** (customer). Customer and ZeroEyes are responsible for connecting camera video to ZeroEyes software. |
| **Fusus** | Agency org exists in Fusus; staff have access to **Support UI** (org ID) and, for token creation, **Django admin** (Fieldwatch). |
| **Integration product** | ZeroEyes enabled as a **Fieldwatch / App Store** integration for the org (same class as other non-LPR alarm-style partner integrations, e.g., ShotSpotter). |
| **Map / UX** | **ZeroEyes map layer** created/enabled so alerts surface in FususONE (support confirmed layer creation is still required as of July 2026). |
| **Vendor coordination** | ZeroEyes must configure their platform to call Fusus/Fieldwatch (webhook URL + token + org ID). Often ZeroEyes staff configure this with the customer. |
| **Cameras** | Cameras must already feed ZeroEyes per ZeroEyes deployment requirements (resolution, coverage, etc.—owned by ZeroEyes CS, not Fusus CORE onboarding). |
| **Fusus CORE / AI** | **Not required** for the standard webhook alert integration path described here. CORE/edge AI are separate Fusus capabilities; ZeroEyes alerts ingest via Fieldwatch. |
| **Internal access** | Django admin for **Integration auth tokens**; `#rto-integrations` or Mac Bennett / integrations engineering for edge cases. |

---

## Current Integration Process

### 1. Intake (customer / CSM / support)

1. Customer submits an integration request via the **Fusus App Store** (often creates a **HubSpot App Request** ticket in the integrations pipeline).
2. Confirm the agency has or will have a **ZeroEyes subscription** and that ZeroEyes is engaged for camera-side setup.
3. Collect **agency name**, **Support UI org**, and primary **ZeroEyes contact** (ZeroEyes often drives vendor-side config).

### 2. Enable the integration for the org

1. In **Support UI**, open the agency (org).
2. Copy the **Organization ID** (UUID) from the agency **three-dot menu** (documented in `#rto-integrations`, June 2026).
3. Enable the **ZeroEyes** integration for the org through the **App Store / Fieldwatch integration** workflow (ZeroEyes is a Fieldwatch “app store” integration—not LPR, not legacy fusus-alarms).

### 3. Create credentials (Integration Auth Token)

**Do not** use **Alarm Integration Credentials** or **Base64** keys in Support UI—they belong to the retired **fusus-alarms** path.

1. Log in to **Django admin** (Fieldwatch backend).
2. Search (**Ctrl+F**) for **Integration auth tokens**.
3. **Add integration auth token** → select the **org** and **ZeroEyes** integration → **Save**.
4. Copy the generated token securely for handoff to ZeroEyes (treat as a secret; bearer token).

Per engineering (Dan Jones, `#fusus-support-dev`, 2026-04-02):

- Auth header format: `Authorization: IntegrationToken <token>`
- This is **not** a username/password pair and **not** the org’s Layer ID.

After creating the token, notify **`#rto-integrations`** or **Mac Bennett** if you need validation (per Eric Maddox, `#fusus-network-support`, 2026-06-05).

### 4. Configure map layer (FususONE)

1. Create/enable the **ZeroEyes layer** for the org so alerts appear on the map and in the alert list (internal guidance, July 2026: **yes, create the layer**—do not skip because the credential model changed).
2. Internal KB historically split **customer-facing** vs **internal** steps (`support.fusus.com` links from 2023—see References). If your internal article still references **Support UI username/password** for step 2, treat that as **legacy**; use Integration Auth Token + layer steps instead.

### 5. Hand off to ZeroEyes (vendor configuration)

Provide ZeroEyes (or the customer’s ZeroEyes rep) with:

| Item | Notes |
|------|--------|
| **Organization ID** | UUID from Support UI |
| **Integration Auth Token** | From Django admin; use as bearer token |
| **Webhook URL** | `{fieldwatch-base-url}/api/integrations/zeroeyes/webhook/` |
| **Authorization** | Header: `Authorization: IntegrationToken <token>` |

**Fieldwatch base URL** is environment-specific (production vs staging). Engineering documented the path as `<fieldwatch>/api/integrations/zeroeyes/webhook/` (Dan Jones, 2026-04-02). Confirm the exact hostname with **`#rto-integrations`** or on-call if unsure—do not guess production URLs in customer comms.

ZeroEyes configures their system to POST verified alerts to the webhook. Reference deployment: University of Florida—ZeroEyes on site performed configuration (Eric Maddox, 2026-06-03).

### 6. Customer communication template (short)

- Fusus enables the integration and provides **Org ID**, **Integration Auth Token**, and **webhook URL** to ZeroEyes.
- Customer/ZeroEyes completes camera-side ZeroEyes setup (outside Fusus).
- Verified gun-detection alerts should appear in **FususONE** with map placement once ZeroEyes webhook delivery is live.

---

## Legacy Process (if applicable)

Used until **fusus-alarms** was decommissioned (~early April 2026) and Support UI credential UI broke (**FUSUSIN-562**).

1. Non-LPR partner alarms (ZeroEyes, ShotSpotter, etc.) were originally served by **`fusus-alarms`**, then migrated to **Fieldwatch** integrations “a couple years ago” in preparation for shutdown (Dan Jones, 2026-04-02).
2. Support staff created/viewed **Alarm Integration Credentials** in **fususSupport** (username/password and **Base64**-style secrets).
3. Handoff to customers/ZeroEyes was described as **Base64 key + Org ID** for configuration inside the ZeroEyes platform (Benjamin McSmith / Eric Maddox, `#rto-integrations`, June 2026)—**superseded** by Integration Auth Token per Mac Bennett (June 2026).
4. Internal KB (Oct 2023):  
   - Part 1: https://support.fusus.com/knowledge/how-to-set-up-an-integration-with-zeroeyes  
   - Part 2: https://support.fusus.com/knowledge/how-to-set-up-the-integration-with-zeroeyes-internal  
   (Public HTTP 404 as of July 2026—may require SSO or may be retired; see References.)

**When legacy applies:** Only for troubleshooting old deployments still documented with alarm credentials. **New integrations must use Integration Auth Tokens + Fieldwatch webhook.**

---

## Changes from Previous Process

| Old Process | New Process | Reason for Change |
|-------------|-------------|-------------------|
| Create **Alarm Integration Credentials** (username/password, Base64) in Support UI | Create **Integration auth token** in **Django admin** | **fusus-alarms** torn down; credential UI non-functional (**FUSUSIN-562**); integrations live in **Fieldwatch** |
| Secrets described as **Base64 + Org ID** to ZeroEyes | **Integration Auth Token + Org ID** + webhook URL; `Authorization: IntegrationToken <token>` | Mac Bennett / engineering alignment (June–April 2026) |
| Backend served by **fusus-alarms** | Webhook to **Fieldwatch** `/api/integrations/zeroeyes/webhook/` | Centralized partner integrations in fieldwatch-api |
| Username ≈ Layer ID (confusion during migration) | Bearer token; layer still configured separately in Fusus | Dan Jones clarification (2026-04-02) |
| Documented Support UI user/pass in internal KB step 2 | Token-based auth; layer creation still required | Support Slack (July 2026)—old KB steps partially obsolete |

**What stayed the same**

- Customer needs a **ZeroEyes subscription** and camera coverage on ZeroEyes.
- Fusus value prop: **alerts, map placement, alert details** in FususONE (Genavous Bell summary, `#fusus-network-support`, 2023-10-03).
- **App Store / HubSpot App Request** intake pattern for integration requests.
- **ZeroEyes** (not Fusus support) typically performs vendor-side webhook/API configuration.
- Partner is **gun AI detection**, not gunshot acoustic detection.

**Deprecated / replaced**

- **fusus-alarms** service and **Alarm Integration Credentials** UI for new ZeroEyes setups.
- **Base64** credential handoff as the standard (replace with Integration Auth Token unless engineering confirms an exception for a legacy org).

**Most current source when sources conflict:**  
1. **Dan Jones** (`#fusus-support-dev`, 2026-04-02)—architecture, webhook path, token type.  
2. **Mac Bennett / Eric Maddox** (`#rto-integrations`, 2026-06-05)—operational cutover from Base64 to Integration Auth Token + Django steps.  
3. **2023 support.fusus.com KB links**—useful for layer/customer workflow only where they do not mention alarm credentials; verify against Django token process.

---

## Troubleshooting

| Issue | Likely cause | Resolution |
|-------|----------------|------------|
| Cannot view/create **Alarm Integration Credentials** in Support UI | Expected after fusus-alarms shutdown | Use **Integration auth token** in Django; see **FUSUSIN-562** |
| ZeroEyes asks for **username/password** | Old integration docs or ShotSpotter-style wording | Provide **Integration Auth Token** and header format; clarify Layer ID is **not** the username |
| Customer only has **Org ID** | Token not created or not handed off | Create token in Django; re-send webhook URL + auth instructions |
| No alerts in FususONE | Layer disabled, wrong org token, ZeroEyes webhook not configured, wrong environment URL | Verify layer, org, token, and Fieldwatch URL with `#rto-integrations`; check Fieldwatch `/api/integrations/*` errors (integrations on-call tooling references fieldwatch-api) |
| Confusion with **ShotSpotter** or **3SI** | Different integrations / layers | ZeroEyes = visible gun AI; do not reuse LPR token generator or 3SI-only guides wholesale—layer creation may parallel other integrations, credential path does not |
| **support.fusus.com** ZeroEyes articles 404 | URL move, retired doc, or SSO-only | Escalate KB update request (open ask June 2026 in `#fusus-network-support`); use this SOP + `#rto-integrations` |
| App Store request stuck in **Request** stage | HubSpot pipeline / missing ZeroEyes vendor step | Coordinate with integrations PM/CSM (historical Chesterfield example, 2023); confirm ZeroEyes contact and App Request ticket |

**Known limitations**

- No widely published internal KB as of mid-2026 (multiple support threads requesting ZeroEyes KB).
- Low request volume—“almost never gets requested” (`#important-work-stuff`, July 2026)—expect stale individual knowledge.
- Engineering noted some legacy integrations still hard-coded to old URLs/tokens (Elsag example); ZeroEyes should be on Fieldwatch path if token is new.

---

## Validation

1. **Credential check:** Integration auth token exists in Django for the correct org + ZeroEyes integration.
2. **Layer check:** ZeroEyes layer visible/enabled in FususONE for the org (where applicable).
3. **Vendor check:** ZeroEyes confirms webhook endpoint and `IntegrationToken` header configured.
4. **Functional check:** Trigger or wait for a **test/verified alert** from ZeroEyes (coordinate with ZeroEyes CS—do not use live weapons).
5. **FususONE check:** Alert appears in alert list, **map pin** at expected location, and **alert detail** fields populate.
6. **Regression:** No dependency on fusus-alarms or Alarm Integration Credentials for new traffic.

---

## References

### Public Axon / Fusus product

- Axon partner page — ZeroEyes: https://www.axon.com/partners/zeroeyes  
- Axon Fusus — Single pane / integrations: https://www.axon.com/products/axon-fusus/single-pane-of-glass-technology-integration  
- Axon Fusus — Integrated AI (partner AI context): https://www.axon.com/products/axon-fusus/integrated-artificial-intelligence  
- Axon Fusus AI product card (PDF): https://cdn.mediavalet.com/usva/axon/Hn45atxxFEGiT35S5EVaIg/HOGftib6pU-QtMemC4c1BA/Original/Axon%20Fusus%20AI%20Product%20Card%20EN_US.pdf  
- ZeroEyes technology partnerships: https://zeroeyes.com/technology-partnership  

### Internal documentation (status July 2026)

- Fusus Support KB (linked 2023; **public 404**—confirm in SSO or CMS):  
  - https://support.fusus.com/knowledge/how-to-set-up-an-integration-with-zeroeyes  
  - https://support.fusus.com/knowledge/how-to-set-up-the-integration-with-zeroeyes-internal  

### Jira

- **FUSUSIN-562** — Cannot create or view alarm credentials in fususSupport: https://taserintl.atlassian.net/browse/FUSUSIN-562  

### Slack (Axon Enterprise — permalinks)

- ZeroEyes credential migration / Base64 vs token: https://axon.enterprise.slack.com/archives/C07QPGNPW6B/p1780413259086459 (thread)  
- Django Integration auth token steps (Eric Maddox): https://axon.enterprise.slack.com/archives/C07FLAH8PLG/p1780670051430939  
- Fieldwatch webhook + token auth (Dan Jones): https://axon.enterprise.slack.com/archives/C06V5PWG7CK/p1775164061499949 (thread)  
- KB links shared (Philip Carter, 2023): https://axon.enterprise.slack.com/archives/C07FLAH8PLG/p1697567460731189  
- Product capabilities summary (Genavous Bell, 2023): https://axon.enterprise.slack.com/archives/C07FLAH8PLG/p1696365624310009  
- KB gap / request (Ryan Long, 2026): https://axon.enterprise.slack.com/archives/C07FLAH8PLG/p1780412896466769  
- Layer + outdated KB step 2 (internal DM cited in search, July 2026): Benjamin Kotey / Janina Vallon thread on ZeroEyes vs 3SI article  

### Slack channels

- **`#rto-integrations`** — Primary escalation for partner integration credentials and Fieldwatch URLs  
- **`#fusus-network-support`** — Tier 1/2 operational questions  
- **`#fusus-support-dev`** — Engineering confirmation (Fieldwatch / fusus-alarms retirement)  

### Code / repositories (not available in this research environment)

- **fieldwatch-api** (GitHub `axon-rto/fieldwatch-api`, private): webhook route `/api/integrations/zeroeyes/webhook/`; broader `/api/integrations/*` surface referenced in `#eng-ai-wins` (integrations on-call agent, April 2026).  
- **Workspace note:** The agent workspace (`github.com/bentake2/work`) contained **no Fusus/Axon application source** at research time; implementation details above come from Slack/engineering threads and public product docs.

### HubSpot / intake (examples from Slack)

- App Request pipeline references (2023 Chesterfield ZeroEyes): HubSpot board/search discussed in `#fusus-network-support` thread https://axon.enterprise.slack.com/archives/C07FLAH8PLG/p1696261017801839  

---

## Research metadata

- **Document version:** 2026-07-31  
- **Authoring context:** Compiled from Slack, Jira links, and public Axon marketing/product material; **not** verified against live Django/Fieldwatch deployments in this run.  
- **Recommended follow-ups for doc owners:** Republish ZeroEyes KB on support.axon.com/support.fusus.com; align App Store copy with Integration Auth Token flow; close **FUSUSIN-562** UX with in-app redirect to Django/token SOP.
