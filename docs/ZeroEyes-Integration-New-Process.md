# ZeroEyes Integration — New Process (Quick Reference)

**Use this guide for all new integrations.** Do not create **Alarm Integration Credentials** or hand off **Base64** keys (retired with **fusus-alarms**).

For legacy comparison and full references, see [ZeroEyes-AI-Integration-SOP.md](./ZeroEyes-AI-Integration-SOP.md).

---

## What you are setting up

| Item | Detail |
|------|--------|
| **Product** | ZeroEyes AI gun detection → verified alerts into **FususONE** |
| **Backend** | **Fieldwatch** (`fieldwatch-api`) |
| **Auth** | **Integration Auth Token** (bearer), not username/password |
| **Webhook path** | `{fieldwatch-base-url}/api/integrations/zeroeyes/webhook/` |
| **Header** | `Authorization: IntegrationToken <token>` |

Confirm **Fieldwatch base URL** with **`#rto-integrations`** before sending to ZeroEyes or the customer.

---

## Prerequisites (check first)

- [ ] Customer has (or is getting) a **ZeroEyes subscription**
- [ ] Cameras are (or will be) on **ZeroEyes** (ZeroEyes + customer own this—not Fusus CORE)
- [ ] **Fusus org** exists; you can open it in **Support UI**
- [ ] You can access **Django admin** (Fieldwatch) to mint tokens
- [ ] **HubSpot / App Store** request tracked if customer came from App Store

---

## Step-by-step (internal)

### 1. Intake

1. Note agency name, org in Support UI, ticket/App Request ID.
2. Confirm **ZeroEyes** contact (vendor usually configures webhook).
3. Escalate questions to **`#rto-integrations`**.

### 2. Organization ID

1. Support UI → open agency.
2. **Three-dot menu** on the agency → copy **Organization ID** (UUID).

### 3. Enable ZeroEyes integration

1. Enable **ZeroEyes** via **App Store / Fieldwatch** integration for this org.
2. **Do not** use the **LPR token generator**.
3. **Do not** use **Alarm Integration Credentials** in Support UI (broken/retired — **FUSUSIN-562**).

### 4. Create Integration Auth Token

1. Log in to **Django admin** (Fieldwatch).
2. **Ctrl+F** → **Integration auth tokens**.
3. **Add integration auth token** → select **org** + **ZeroEyes** integration → **Save**.
4. Store token securely; share only with ZeroEyes via approved channels.

Optional: ping **`#rto-integrations`** or **Mac Bennett** after minting if you want a sanity check.

### 5. ZeroEyes map layer

1. **Create/enable the ZeroEyes layer** for the org in FususONE.
2. Old internal KB steps that say “create user/pass in Support UI” are **obsolete**—still do the **layer**.

### 6. Handoff package (send to ZeroEyes)

| Deliverable | Value |
|-------------|--------|
| Organization ID | UUID from Support UI |
| Integration Auth Token | From Django (secret) |
| Webhook URL | `{fieldwatch-base}/api/integrations/zeroeyes/webhook/` |
| HTTP header | `Authorization: IntegrationToken <token>` |

**ZeroEyes** configures their platform (often on-site or via ZeroEyes support). Fusus does not complete vendor-side config unless your team has a specific SOW.

### 7. Validate

- [ ] Token exists in Django for correct org + ZeroEyes
- [ ] Layer visible/enabled in FususONE
- [ ] ZeroEyes confirms webhook + header
- [ ] Test or live verified alert shows in **alert list** and on **map** with details

---

## Do / Don’t

| Do | Don’t |
|----|--------|
| Integration Auth Token in Django | Alarm Integration Credentials / Base64 in Support UI |
| Fieldwatch webhook + `IntegrationToken` header | Treat Layer ID as “username” for ZeroEyes |
| Enable App Store / Fieldwatch ZeroEyes integration | Use LPR token generator for ZeroEyes |
| Create ZeroEyes map layer | Follow 2023 KB “Support UI user/password” for credentials |

---

## Troubleshooting (new process)

| Symptom | Action |
|---------|--------|
| Support UI won’t show/create alarm creds | Expected — use Django token path |
| ZeroEyes asks for username/password | Send token + header format above |
| No alerts in FususONE | Check layer, org, token, webhook URL/env; **`#rto-integrations`** |
| Unsure of webhook hostname | **`#rto-integrations`** — do not guess production URL |

---

## Escalation

- **`#rto-integrations`** — credentials, webhook URL, vendor handoff
- **`#fusus-support-dev`** — Fieldwatch / integration bugs
- **Jira:** [FUSUSIN-562](https://taserintl.atlassian.net/browse/FUSUSIN-562) (alarm creds UI — use new process instead)

---

## Customer-facing (one paragraph)

Fusus enables the ZeroEyes integration on your organization and provides ZeroEyes with the technical details needed to send verified alerts into FususONE. Your agency and ZeroEyes remain responsible for camera coverage and ZeroEyes software configuration. Once ZeroEyes completes webhook setup, verified gun-detection alerts should appear in FususONE with map placement and alert details.

---

*Last updated: 2026-07-31. Sources: internal Slack (#rto-integrations, #fusus-support-dev), FUSUSIN-562, engineering guidance on Fieldwatch integrations.*
