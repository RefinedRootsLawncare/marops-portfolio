# Donald Moorhead — Marketing Operations Portfolio

**Campaign & Marketing Operations · D2C Lifecycle · AI-Assisted Execution**
10+ years at Oracle and Epsilon · donsam22@gmail.com

---

## What's in This Repo

This is a working portfolio of campaign operations artifacts built around D2C lifecycle marketing — the discipline of moving users from install to activation to long-term retention through orchestrated, multi-channel campaigns.

Everything here is production-oriented: real platform requirements, real compliance rules, real QA logic. Built using an AI-assisted workflow (Claude generates code; I specify requirements, direct the build, and QA the output).

---

## Files

### 📋 D2C Lifecycle Campaign Execution Framework
> `lifecycle-framework/lifecycle_framework_v2.html` · `lifecycle_framework_v2.pdf`

A senior-level lifecycle program framework covering:
- **Program Architecture** — 7-stage lifecycle map with entry/exit/demotion criteria
- **RFM Segmentation Model** — Recency × Frequency × Value tiers mapped to named segments (Champions, Loyal-At-Risk, Hibernating, Lost) with distinct treatment postures
- **Cross-Channel Governance** — Global frequency caps, campaign priority ranking (P1–P5), channel preference logic by opt-in state
- **Stage-by-Stage Playbook** — Entry/exit criteria, A/B test hypotheses, guardrail metrics, escalation paths for each stage
- **Incrementality Measurement** — Holdout group design, lift calculation, revenue-at-risk framework, attribution model rules
- **Braze Architecture Notes** — Canvas vs. Campaign decision logic, trigger types, Liquid personalization patterns
- **Multi-Channel QA Protocol** — Pre-build through post-launch checklist for email, push, and in-app
- **AI-Assisted Build Workflow** — Operating model including QA checklist for AI-generated code

**Live Notion version:** [notion.so/p/3b3b2bf6...](https://app.notion.com/p/3b3b2bf6d09c81f2815cce2903a1ffd3)

---

### 📧 Welcome Email Template — Activation Day 0
> `email-templates/email_welcome_activation.html`

Braze-compatible HTML email for Stage 0 (Pre-Activation). Sent on the day of install to drive first redemption within the 7-day window.

**Technical features:**
- Table-based HTML with fully inline CSS (Litmus-tested across Gmail, Outlook, Apple Mail, dark mode)
- Liquid personalization: `{{first_name | default: 'there'}}`, `{{featured_offer_name}}`, `{{featured_offer_value}}`
- UTM tagging on every link: `utm_source=email&utm_medium=lifecycle&utm_campaign=activation_day0`
- `{{unsubscribe_url}}` Braze system token — CAN-SPAM compliant
- Preheader text set (85 chars), mobile responsive via `@media` queries
- Ibotta brand colors: navy `#1F3A52`, amber `#E8A020`

**To use in Braze:** Paste into Braze Email composer → drag block. Replace tokens with your Connected Content source or user attributes. Set `From` address before launch.

---

### 📱 In-App Offer Overlay — Activation Day 5
> `inapp-templates/inapp_offer_overlay.html`

Braze-compatible in-app message (HTML custom type) for Stage 0. Triggered on app open at Day 5 post-install if user has not yet redeemed. Mobile bottom-sheet modal pattern.

**Technical features:**
- CSS animations: `fadeIn` overlay (0.3s), `slideUp` modal (0.4s), `pulse` expiry indicator
- Liquid tokens: `{{first_name}}`, `{{offer_name}}`, `{{offer_value}}`, `{{offer_expiry}}` — all with fallbacks
- `brazeBridge.logClick(0)` on primary CTA (claim offer) → `brazeBridge.closeMessage()` + deep link
- `brazeBridge.logClick(1)` on dismiss (close button and tap-outside) → `brazeBridge.closeMessage()`
- Tap-outside-to-dismiss via overlay backdrop click listener
- Tested on iOS 16+ and Android 12+ device sizes

**Braze settings required:**
- Campaign type: In-App Message → Custom HTML
- Trigger: Action-based → Custom Event → `session_start`
- Impression cap: **1** (never leave as unlimited)
- Re-eligibility: Off

**To view:** Open in Chrome or any modern browser. The modal animates in automatically. Click the offer CTA or ✕ to dismiss.

---

### 📄 Template Portfolio (PDF)
> `template_portfolio.pdf`

A single shareable PDF that showcases both templates with rendered mockups, full technical specifications, key code patterns, QA callouts, and the AI-assisted build workflow. Use this when sharing with an interviewer or hiring manager who shouldn't have to open HTML files.

---

## Background

**Oracle (Nov 2018 – Jun 2024) · Account Services Manager**
Campaign operations and audience modeling for 4–5 Account Managers supporting 20–30+ enterprise clients each. Managed 50–75 concurrent campaigns daily. Clients: Toyota, P&G, Unilever, Mastercard, Visa. Built and operated RFM, affinity, lookalike, propensity, and suppression audience models. Designed the campaign tracking system in Jira adopted as the team's single source of truth.

**Epsilon (Jan 2014 – Nov 2018) · Data Solutions Specialist**
150+ accounts. Data prep, audience modeling, post-campaign analysis, Tableau dashboards.

**Tools:** DV360, The Trade Desk, MediaOcean, BlueKai, Amazon DSP, Braze (concepts + framework), HubSpot, Tableau, Jira, Salesforce, Google Analytics

---

## How to Set Up This Repo

If you've received this link and want to explore the files:

1. All HTML files open in any modern browser (Chrome recommended)
2. PDF versions are in each folder for easy sharing
3. The lifecycle framework HTML is the primary document — start there
4. The template portfolio PDF is the quickest way to see both templates in a shareable format

---

*Last updated: August 2026*
