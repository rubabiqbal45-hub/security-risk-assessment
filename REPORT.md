# Security Risk Assessment — Lumina Mart (Fictional Company)

**Framework used:** NIST Cybersecurity Framework (CSF) — a free, widely-adopted framework for organizing security work into five plain-English functions: **Identify, Protect, Detect, Respond, Recover.**
**Date:** 2026-11-28

## 1. Purpose of this report

This report looks at a small, fictional e-commerce business and asks one question: *what could realistically go wrong, how likely and damaging would each thing be, and what's the most sensible order to fix it in?*

This is written the way a real risk assessment is written for a business owner or manager — not a technical audience. Every technical term is explained in plain language the first time it's used, because the actual skill a GRC (Governance, Risk, and Compliance) or Risk Analyst role needs isn't finding risks — it's being able to explain them to someone who isn't a security specialist, and get them to act on it.

## 2. The company: Lumina Mart

Lumina Mart is a fictional small online retailer (apparel and home goods), about 15 employees, selling exclusively through its own website. It doesn't run its own data center — like most small businesses today, it relies on cloud hosting and outside services (a payment processor, a shipping/fulfillment company, an email marketing tool).

**What it has that's worth protecting:**
- **Customer data** — names, addresses, order history, stored in the website's database
- **Payment processing** — handled by a third-party payment gateway (a company like Stripe or PayPal that processes card payments so Lumina Mart never has to store raw card numbers itself)
- **The storefront and admin backend** — the website itself, and the control panel staff use to manage products, orders, and settings
- **Employee accounts** — email, the admin panel, shared cloud storage
- **Backups** — copies of the product/order database kept in case the live one is lost or damaged
- **A few SaaS integrations** — outside software-as-a-service tools the business depends on (its email marketing platform, its shipping API)

## 3. Methodology: how risks were rated

Each risk is rated on two simple 1–5 scales:

- **Likelihood** — how probable is it that this actually happens? (1 = rare, 5 = very likely / already common industry-wide)
- **Impact** — how bad would it be if it did happen? (1 = minor inconvenience, 5 = severe — major financial loss, legal exposure, or loss of customer trust)

**Risk Score = Likelihood × Impact** (so the highest possible score is 25). The higher the score, the sooner it needs attention. This is a standard, simple risk-matrix approach — not unique to NIST CSF, but it's the companion step every real risk assessment does before recommending anything.

## 4. A plain-language guide to NIST CSF

NIST CSF (the National Institute of Standards and Technology Cybersecurity Framework) organizes all security work into five functions. In plain terms:

- **Identify** — know what you have and what could threaten it (your assets, your risks)
- **Protect** — put safeguards in place *before* something happens (passwords, training, patching)
- **Detect** — notice quickly *when* something is happening (logging, alerts, monitoring)
- **Respond** — have a plan for *what to do* once something's been detected
- **Recover** — be able to get back to normal afterward (backups, restoration)

Every recommended control below is tagged with which of these five functions it belongs to, so it's clear which part of the security lifecycle each fix addresses.

## 5. Risk register

| # | Risk (plain language) | Likelihood | Impact | Score | NIST CSF Function | Recommended Control (plain language) |
|---|---|---|---|---|---|---|
| 1 | An admin account gets broken into because the password is weak, reused, or guessed, and there's no second check in place | 4 | 5 | **20** | Protect | Turn on MFA (Multi-Factor Authentication) on every admin and employee account — this means logging in needs a password *and* a second proof, like a one-time code sent to your phone, so a stolen password alone isn't enough to get in. Also enforce a basic password policy (minimum length, no obvious reuse). |
| 2 | An employee is tricked by a phishing email (a fake email pretending to be legitimate, designed to steal login details) into handing over their admin login | 4 | 4 | **16** | Protect, Detect | Run regular security awareness training so staff can recognize fake emails; turn on email filtering to catch obvious phishing attempts before they're even seen; MFA (from Risk #1) acts as a backup even if credentials are stolen. |
| 3 | The software running the storefront (the e-commerce platform or a plugin it uses) has a known security flaw that hasn't been fixed yet, and it's exposed to the public internet | 3 | 5 | **15** | Identify, Protect | Keep a patch management schedule — a routine, written process for checking and installing security updates on a regular basis, rather than only when something breaks. Subscribe to the vendor's security advisories so new flaws are known about quickly. |
| 4 | The database is lost or destroyed (by ransomware, accidental deletion, or a hosting outage) and there's no reliable way to get it back | 2 | 5 | **10** | Recover | Set up automated backups that run on a schedule, and — critically — actually *test* restoring from them periodically, since an untested backup is not a guarantee. Keep at least one copy offsite or "immutable" (a copy that can't be altered or deleted, even by an attacker who gets into the main system). |
| 5 | A monitoring system doesn't exist for the admin panel, so a break-in could go unnoticed for weeks | 3 | 3 | **9** | Detect | Turn on access logging on the admin panel (a record of who logged in, when, and from where), and set up alerts for suspicious patterns — like several failed login attempts in a row, or a login at an unusual time. |
| 6 | The payment gateway or shipping provider (an outside company Lumina Mart depends on) suffers its own breach, and that exposes Lumina Mart's customer records through the connection between the two systems | 2 | 4 | **8** | Identify | Review a vendor's security practices before integrating with them (a basic "vendor risk review"), and share the minimum data necessary with any third party rather than everything available. |
| 7 | Nobody has a written plan for what to do during a security incident, so staff waste critical time improvising while the problem gets worse | 2 | 4 | **8** | Respond | Write a short incident response plan: who gets contacted first, how a compromised system gets isolated from the rest of the network, and what the business is legally required to tell affected customers if their data was exposed. |
| 8 | An employee who leaves the company still has working logins to the admin panel or shared files | 2 | 3 | **6** | Protect | Create a formal offboarding checklist that revokes every account and access right on the employee's last day, not "whenever someone remembers to." |

**Priority order for fixing:** #1 (20) → #2 (16) → #3 (15) → #4 (10) → #5 (9) → #6 (8) → #7 (8) → #8 (6)

## 6. The three things to fix first, and why

If Lumina Mart's owner could only act on three things this month, this is the order and the reasoning a non-technical manager needs to hear:

1. **Turn on MFA everywhere.** This single control cuts the risk of the two highest-scoring issues (#1 and #2) at once, because even a stolen or guessed password stops being enough to get in. It's cheap, fast to roll out, and addresses the business's single biggest weak point.
2. **Set up a patching schedule.** The storefront software is public-facing — anyone on the internet can probe it for known flaws. A routine update schedule closes that door before it's found.
3. **Test the backups.** Not just having backups — *proving* they actually restore. A business that "has backups" but has never tested them often discovers they don't work at the exact moment they're needed most.

## 7. What this demonstrates

- Converting a vague idea of "things that could go wrong" into a structured, scored risk register
- Using an industry-recognized framework (NIST CSF) to organize recommendations rather than inventing an ad-hoc structure
- Writing security findings in language a non-technical business owner can act on — the actual day-to-day skill of a GRC/Compliance/Risk Analyst role, not just technical knowledge
- Prioritizing a response based on likelihood and impact rather than listing every issue as equally urgent
