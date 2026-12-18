# 🛡️ JobShield India — Fake Job & Scam Offer Detector for Freshers

> Paste a job post or recruiter message. Get an **explainable** risk score before you reply — or pay.

**Live demo:** _(add Netlify / GitHub Pages link here after deploying)_
**Author:** Sanyam Kaushik · [GitHub](https://github.com/sanyamkaushiik-stack) · [LinkedIn](https://www.linkedin.com/in/sanyam-kaushik-93a878269)

![Screenshot placeholder](docs/screenshot.png)
<!-- TODO: add a screenshot of the analyser + result gauge here -->

---

## The problem

Indian freshers are routinely targeted by fake job offers:

- "Pay a **registration / training fee / refundable security deposit** to confirm your seat"
- Recruiters who exist only on **WhatsApp/Telegram**, writing from **Gmail addresses** with company-like names
- **Unrealistic salaries** (₹80,000+/month for no-experience data-entry work)
- **"100% guaranteed job, direct joining, no interview"** claims
- Pressure tactics — *"only 3 seats left, offer expires today"*
- Requests for **Aadhaar, PAN, bank details or OTP** before any verified offer

First-time job seekers often cannot tell these apart from genuine postings, and many lose money they cannot afford. JobShield India turns the known red flags into a transparent checklist anyone can run in 10 seconds.

## What it does

1. **Paste-and-analyse** — job/message text plus optional company name, recruiter email, offered salary and contact channel.
2. **Explainable risk engine** — 15 weighted signals (11 risk, 4 trust). Every point of the 0–100 score is listed with *why it matters* and *what to verify*. No black box, no fake "AI" claims.
3. **Verdict bands** — Likely Safe · Verify Carefully · High Risk · Almost Certainly a Scam, shown on an animated SVG gauge.
4. **Three one-click samples** — an obvious scam, a borderline case, and a legit-looking posting, so anyone can demo it instantly.
5. **Verification checklist generator** — next steps adapt to the signals found (e.g. fee demand → "do not pay"; high risk → report + cybercrime.gov.in / 1930 guidance).
6. **Copyable report** — one click copies a shareable text report for WhatsApp/fresher groups.
7. **History** — past checks saved in `localStorage`, re-openable, clearable. Nothing leaves the browser.
8. **English / हिंदी toggle** — main UI, verdicts, signal explanations and checklist in both languages, because the freshers most at risk are often most comfortable in Hindi.

## How the scoring works

Honest framing: this is **rule-based, explainable heuristics** — not machine learning. Each signal is a transparent pattern with a fixed weight, starting from a neutral base of 12 (an unverified offer is never zero-risk by default), clamped to 0–100.

| Signal | Weight | Type |
|---|---:|---|
| Money demanded (registration/training fee, deposit, UPI) | +30 | Risk |
| Asks for bank / Aadhaar / PAN / OTP details | +25 | Risk |
| "Guaranteed job / 100% placement / no interview" | +18 | Risk |
| Salary unrealistic for a fresher role (≥ ₹80,000/month) | +15 | Risk |
| Selection claimed with no interview process mentioned | +14 | Risk |
| WhatsApp / Telegram-only contact | +12 | Risk |
| Recruiter on a free email domain (Gmail/Yahoo/…) | +12 | Risk |
| Urgency / pressure tactics | +10 | Risk |
| "Easy money / no skills needed" framing | +10 | Risk |
| Company identity missing or vague | +8 | Risk |
| Excessive caps / exclamation / sloppy formatting | +5 | Risk |
| Recruiter email on a company domain | −15 | Trust |
| Structured interview process described | −12 | Trust |
| Points to official careers page / LinkedIn company page | −10 | Trust |
| Specific role, location and requirements | −6 | Trust |

**Bands:** 0–24 Likely Safe · 25–49 Verify Carefully · 50–74 High Risk · 75–100 Almost Certainly a Scam

**Sample results** (built-in demos, covered by tests): obvious scam → **100**, borderline → **40**, legit-looking → **0**.

> A low score is not a guarantee of safety, and a high score is not legal proof of fraud. JobShield is a verification aid — always confirm on the company's official careers page.

## Tech stack

- **Vanilla HTML5, CSS3, JavaScript (ES6+)** — no frameworks, no build step, no external CDNs or images (inline SVG/CSS only), so it works offline and deploys anywhere static.
- Responsive, mobile-first layout; accessible labels, focus states and `aria-live` results.
- `localStorage` for history and language preference.
- The scoring engine is a pure function (`analyzeJob`) separated from the DOM code, so it is unit-testable in Node.

## Run it

```bash
# Option 1: just open the file
open index.html

# Option 2: any static server
npx serve .

# Run the scoring tests
node tests.js
```

## Deploy

- **Netlify:** drag-and-drop the folder, or connect the GitHub repo (no build command, publish directory = root).
- **GitHub Pages:** Settings → Pages → deploy from `main` branch, root folder.

## Project structure

```
jobshield-india/
├── index.html    # markup + sample buttons + form + result/history sections
├── styles.css    # responsive design system, gauge, signal cards
├── app.js        # signal definitions, analyzeJob() engine, UI, i18n, history
├── tests.js      # Node tests for the scoring logic (12 assertions)
└── README.md
```

## Future scope

- Company-domain look-alike detection (e.g. `nimbusretail-careers.in` vs the real domain)
- Screenshot/OCR input for WhatsApp offer images
- Community-reported scam number/domain database
- Regional languages beyond Hindi (Marathi, Bengali, Tamil, Telugu)
- Browser extension that flags risky listings on job portals inline

## Author

**Sanyam Kaushik** — final-year B.Tech Computer Engineering student, front-end developer (HTML, CSS, JavaScript).
[GitHub](https://github.com/sanyamkaushiik-stack) · [LinkedIn](https://www.linkedin.com/in/sanyam-kaushik-93a878269)

Built because freshers deserve a fighting chance against job scams. If this helped you, share it with a friend who is job-hunting. 🙏
