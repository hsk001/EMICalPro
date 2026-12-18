# EMI Calculator Pro

A fast, single-file, zero-dependency loan repayment planner and EMI calculator built with vanilla HTML, CSS, and JavaScript. Designed for Indian banking conventions (Lakhs/Crores formatting and April–March Financial Year summaries) while supporting multiple themes, prepayments, moratoriums, and print/CSV exports.

**Live Demo / Repository:** [github.com/hsk001/EMICalPro](https://github.com/hsk001/EMICalPro)  
**Author:** [hsk001](https://github.com/hsk001)

---

## Features

- **Dual Repayment Methods**
  - **EMI (Reducing Balance):** Fixed equal instalments over the loan tenure.
  - **Equal Principal:** Principal divided equally per period with decreasing interest and instalments.
- **Flexible Frequencies:** Monthly, Quarterly, and Half-yearly repayment schedules.
- **Moratorium Period Support:**
  - **Serviced:** Monthly interest is paid during the grace period while principal remains unchanged.
  - **Accrued:** Interest capitalises into the loan balance during the grace period and is repaid across the remaining tenure.
- **Prepayments / Lump-Sum Payments:** Add one or more prepayments at specific instalment numbers (aligned with the schedule table) to instantly see interest saved and instalments closed early.
- **Rate Comparison:** Side-by-side comparison against any alternative interest rate (including `0%`), respecting active moratorium and repayment method settings.
- **Processing Fee & GST:** Factor in one-time processing fees and applicable GST.
- **Interactive Visualizations:** Animated donut breakdown (Principal vs. Interest vs. Fees) and an outstanding balance area/line chart with dynamic scaling.
- **Multiple Schedule Views:**
  - Full Repayment Schedule (with per-row progress bars)
  - Calendar Year-wise Summary
  - Financial Year Summary (Apr–Mar)
- **Export & Print:**
  - One-click **CSV Export** containing all three schedules, loan metadata, and prepayments.
  - **Print-friendly layout** that expands all tables and renders crisp charts for PDF/paper output.
- **4 Built-in Themes:** Light, Dark, Material Amber, and Terminal.

---

## Quick Start

No build tools, package managers, or servers are required.

1. Download or clone this repository:
   ```bash
   git clone https://github.com/hsk001/EMICalPro.git
   ```
2. Open `index.html` (or `EMI_Calculator_Pro_v2_credits.html`) in any modern web browser.

---

## Roadmap

- [x] Single-file web application with charts, schedules, CSV export, and print support
- [x] Prepayments, moratorium handling (serviced & accrued), and rate comparison
- [ ] **Android App** (planned future release)

---

## Documentation

For detailed usage instructions and a step-by-step GitHub upload/Pages guide, see [MANUAL.md](MANUAL.md).

---

## License

This project is open source and available for personal and educational use. Attribution to **hsk001** is appreciated.