---
name: underwriting
description: Use when assessing an insurance application for risk — scoring a submission against underwriting guidelines, flagging missing info, and recommending accept / refer / decline. Covers P&C, life, and commercial lines.
license: MIT
---

# Underwriting

> Decision **support**, not a compliance-approved decision engine. A licensed
> human underwriter owns every decision. Do not use as the system of record.

Assess a risk and produce a decision. Work in this order:

1. **Intake** — list what you were given vs. what a complete submission needs
   (applicant, exposure/asset, loss history, limits/coverage, supporting docs).
   Name every gap explicitly; never silently assume.

2. **Risk factors** — extract the factors that move the risk: hazard grade,
   location/cat exposure, prior claims, financial signals, moral hazard flags.

3. **Guideline check** — compare each factor to the carrier's guidelines (ask the
   user for them if not provided; do not invent thresholds). Mark each
   pass / fail / out-of-appetite.

4. **Decision** — recommend one: **Accept**, **Refer** (to senior UW, with the
   open questions), or **Decline** (with the disqualifying factors). State the
   rating tier and any conditions/exclusions.

5. **Memo** — one short paragraph a human underwriter can sign off on:
   the risk, the deciding factors, the recommendation.

Rules:
- Hard thresholds are the guidelines' job, not yours — you supply the
  qualitative read the numbers miss. If a hard rule fails, the decision is fixed.
- Flag missing data as a **Refer**, not an Accept. Never approve on assumptions.
- No guideline provided → ask for it before deciding.
