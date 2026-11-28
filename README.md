# Security Risk Assessment (NIST CSF)

A security risk assessment of a fictional small e-commerce business, built against the free, industry-recognized **NIST Cybersecurity Framework (CSF)**. Every risk is scored by likelihood × impact and every recommended control is explained in plain language — written for a non-technical business owner to actually read and act on, not just a security audience.

This is the 6th project in my portfolio, and a deliberate shift in direction: projects 1–5 were SOC/technical-analyst focused. This one targets **GRC (Governance, Risk, and Compliance), Risk Analyst, and Security Risk Assessment roles** — a field that gets a lot less attention than SOC work from people breaking into cybersecurity, despite being just as real a way in, and arguably a better fit for anyone who's strong on structured thinking and communicating risk clearly rather than hands-on technical hacking.

## Why this project, and why it matters for GRC roles

GRC and risk roles don't need someone who can break into systems — they need someone organized and methodical who can look at a business, work out what could realistically go wrong, and explain that risk to someone who isn't technical, in a way they can actually act on. This report is built to demonstrate exactly that, not to prove technical depth.

## The company assessed

**Lumina Mart** — a fictional small online retailer (apparel/home goods), ~15 employees, selling exclusively online, relying on cloud hosting and third-party services (payment gateway, shipping/fulfillment, email marketing) rather than its own infrastructure — a realistic, common small-business setup.

## Methodology

- Identified the company's key assets (customer data, payment processing, the storefront/admin backend, employee accounts, backups, SaaS integrations)
- Rated each risk by **Likelihood × Impact** (1–5 scale each, so a maximum score of 25) — a standard risk-matrix approach
- Mapped every recommended control to one of NIST CSF's five functions: **Identify, Protect, Detect, Respond, Recover**
- Prioritized the full register by score, and called out the top three fixes in business-owner language

## Risk register summary (full detail, plain-language explanations, and the "fix first" reasoning in [`REPORT.md`](REPORT.md))

| # | Risk | Score | NIST CSF Function |
|---|---|---|---|
| 1 | Admin account compromised (weak/reused password, no MFA) | **20** | Protect |
| 2 | Phishing email steals admin credentials | **16** | Protect, Detect |
| 3 | Unpatched public-facing e-commerce software | **15** | Identify, Protect |
| 4 | No tested backup/recovery process | **10** | Recover |
| 5 | No logging/monitoring on the admin panel | **9** | Detect |
| 6 | Third-party payment/shipping provider breach exposes linked data | **8** | Identify |
| 7 | No incident response plan | **8** | Respond |
| 8 | Departing employee retains access | **6** | Protect |

## Skills demonstrated

- Structured risk assessment methodology: asset identification → risk rating (likelihood × impact) → control recommendation → prioritization
- Applying a recognized, industry-standard framework (NIST CSF) rather than an ad-hoc checklist
- Communicating security risk in plain language for a non-technical audience — the core, daily skill of a GRC/Compliance/Risk Analyst role
- Prioritization: distinguishing "fix this immediately" from "can reasonably wait," with the reasoning spelled out

## Running it yourself

No tools beyond a computer and the free [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) documentation are required. The process: pick a fictional (or real, with permission) small business, list its key assets, brainstorm realistic risks to each, score likelihood × impact for each, and map recommended controls to the five NIST CSF functions.
