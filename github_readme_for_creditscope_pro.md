# CreditScope Pro — SME Credit Underwriting & DSCR Stress-Test Suite

> Standalone, 100% offline browser-based credit underwriting toolkit featuring dual amortization schedules, CFADS-based DSCR calculation, binary-search break-even limits, an interactive 2D sensitivity heatmap, a dual-pillar risk scorecard, and print-ready Credit Committee Memorandums.

**Built by:** Abimanyu Putra Azhari — Banking Risk & Business Analysis Practitioner / Front-End Developer

---

## Why CreditScope Pro?

SME loan underwriting often gets buried inside fragile spreadsheets where one accidental edit breaks a DSCR formula or amortization link. **CreditScope Pro** consolidates the core workflow into a clean, single-file browser interface designed around privacy, speed, and readable committee outputs.

- **100% Offline & Local-First:** Borrower numbers never leave the browser. Zero backend, zero cloud uploads, and zero external CDN dependencies.
- **Zero-Dependency Interactive SVG Charts:** Built-in visualizations render crisply without needing an internet connection.
- **100% Synthetic Sample Data:** Safe for training, demos, and portfolio review.
- **Built for Clarity:** Translates quantitative stress tests directly into executive-ready credit memos.

---

## Feature Highlights

| Module | Capability |
| :--- | :--- |
| **Amortization Engine** | Annuity (constant payment) & Equal Principal schedules with exact period-by-period splits |
| **Cash Flow & DSCR** | Live CFADS calculation, EBITDA, EBIT, conservative unlevered cash taxes, and dynamic coverage ratios |
| **Break-Even Solver** | 100-iteration binary-search stress buffers for downside revenue & interest-rate (`bps`) tolerance |
| **2D Sensitivity Heatmap** | Clickable 42-scenario shock grid (6 rate shocks × 7 revenue shocks) to test pressure live |
| **Dual-Pillar Risk Scorecard** | Combines auto-scored quantitative ratios (60%) with interactive qualitative factors (40%) into Risk Grade R1–R5 |
| **Multi-Currency Formatting** | Switch seamlessly across `USD`, `EUR`, `GBP`, `SGD`, `AUD`, and `IDR` |
| **Committee Exports** | One-click CSV schedule download, Markdown summary copy, and print-ready A4/Letter PDF Credit Memo |

---

## Synthetic Business Presets

CreditScope Pro ships with **3 fictional SME presets** so you can immediately explore how margin profiles, loan tenors, and leverage impact coverage ratios and risk grades—without exposing any real company records:

1. **Nusantara Roastery Co.** — Specialty F&B Wholesale (Annuity, healthy base coverage)
2. **Pacific Precision Logistics** — Cold-Chain Freight (Equal Principal, tight margin stress case)
3. **Harborview Dental Group** — Healthcare Clinics (High defensive cash flow & rate resilience)

---

## Screenshots

*(Add your 5 screenshots into a `screenshots/` folder in this repository, then uncomment the lines below)*

<!--
![CreditScope Pro Overview](screenshots/01-cover-hero.png)
![2D DSCR Sensitivity Heatmap](screenshots/02-heatmap.png)
![Dual-Pillar Risk Scorecard](screenshots/03-scorecard.png)
-->

---

## Getting CreditScope Pro

- **Storefront / Full Commercial Release (Solo $29 / Advisory Team $79):** *(Insert your Gumroad or Lemon Squeezy URL here before publishing)*
- **What's Included:** The complete standalone `creditscope-pro.html` file, `QUICKSTART.md`, `LICENSE.txt`, `CHANGELOG.md`, and `sample-exports/`.

---

## Disclaimer & License

All preset data is **100% synthetic**. CreditScope Pro is an independent analytical calculation tool and does not represent the methodology, templates, or policies of any banking institution. Commercial source code is licensed per tier under `LICENSE.txt` and is not open for public redistribution.