# EMI Calculator Pro — User & GitHub Manual

This manual covers two things:
1. How to use every feature of **EMI Calculator Pro**.
2. How to upload the project to GitHub (`https://github.com/hsk001/EMICalPro`) and host it for free with GitHub Pages.

---

## Part 1: User Manual

### 1. Entering Loan Details
- **Principal Amount:** Type the loan amount or drag the slider. Formatted in Indian numbering (Lakhs/Crores).
- **Annual Interest Rate:** Enter the yearly interest rate (`0%` to `99.99%`).
- **Loan Tenure (Incl. Moratorium):** Enter the total tenure and choose **Years** (1–30) or **Months** (1–360). Switching units automatically clamps the value to the valid range.
- **Repayment Frequency:** Switch between **Monthly**, **Quarterly**, and **Half-yearly**.
- **Repayment Method:**
  - **EMI:** Standard fixed instalment throughout the loan.
  - **Equal Principal:** Constant principal repayment each period; total instalment decreases over time.
- **Loan Start Date:** Select the starting month and year used to generate schedule dates and Financial Years.

### 2. Using Advanced Options
Click **▶ Advanced Options** to expand:
- **Processing Fee (%) & GST (%):** Calculates the one-time processing cost and includes it in the summary and donut chart.
- **Moratorium Period (months):** Sets a grace period before regular repayments begin.
  - **Serviced:** You pay only the interest each month during the grace period; principal stays unchanged.
  - **Accrued:** Interest is added to the outstanding balance during the grace period, increasing the balance and subsequent EMIs.
  - *Note:* If the moratorium equals or exceeds the total tenure, a warning appears and the calculator shows 1 final repayment instalment.
- **Compare at Rate (%):** Enter a second interest rate (including `0%`) to view a side-by-side comparison of EMI, total interest, and total payment.

### 3. Adding Prepayments
1. Click **⚡ Prepayments** in the top header.
2. Enter the **Instalment #** matching the exact `#` column in the **Repayment Schedule** table (even when a moratorium is active).
3. Enter the lump-sum **Amount** and click **Add**.
4. Repeat for any additional prepayments, then click **✓ Done — Recalculate**.
5. A green savings banner will appear under the donut legend showing total interest saved and instalments closed early.

### 4. Viewing Schedules, Exporting & Printing
- Switch between **Repayment Schedule**, **Year-wise**, and **Financial Year (Apr–Mar)** tabs below the chart.
- **⬇ Export CSV:** Downloads a UTF-8 `.csv` file with loan parameters, all three schedule tables, and any prepayments. The filename includes the loan amount (in `L`/`Cr`) and timestamp.
- **🖨 Print:** Opens your browser's print dialog (use *Save as PDF* to export). All three tables expand automatically, controls are hidden, and charts redraw at a clean fixed width.

### 5. Switching Themes
Click any of the 4 circular swatches in the header to switch between **Dark**, **Light**, **Material Amber**, and **Terminal**.

---

## Part 2: Uploading to GitHub

> **Tip:** Rename your main HTML file to `index.html` before uploading. That way, GitHub Pages will load the calculator automatically at your root URL.

### Option A: Upload via GitHub Website (No Git Installed)
1. Go to [https://github.com/hsk001/EMICalPro](https://github.com/hsk001/EMICalPro) and sign in.
2. Click **Add file** → **Upload files**.
3. Drag and drop:
   - `index.html` (your renamed `EMI_Calculator_Pro_v2_credits.html`)
   - `README.md`
   - `MANUAL.md`
4. Scroll down to **Commit changes**, write a short message (e.g., `Initial release of EMI Calculator Pro`), and click **Commit changes**.

### Option B: Upload via Git Command Line
1. Open Terminal / Command Prompt inside the folder containing `index.html`, `README.md`, and `MANUAL.md`.
2. Run these commands:
   ```bash
   git init
   git add index.html README.md MANUAL.md
   git commit -m "Initial release of EMI Calculator Pro"
   git branch -M main
   git remote add origin https://github.com/hsk001/EMICalPro.git
   git push -u origin main
   ```
3. If your repository already has files on GitHub (like a default `README.md`), pull first:
   ```bash
   git pull origin main --allow-unrelated-histories
   git push -u origin main
   ```

---

## Part 3: Enable Free Live Hosting (GitHub Pages)

Once `index.html` is uploaded:
1. Open your repository on GitHub and click **Settings**.
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment** → **Source**, select **Deploy from a branch**.
4. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait 1–2 minutes and refresh the page. Your live app will be available at:
   ```text
   https://hsk001.github.io/EMICalPro/
   ```

---

## Future: Android App Notes
Because the entire calculator lives in a single self-contained `index.html` file with zero external build steps, it can later be packaged as an Android app cleanly using either:
- **Android Studio (`WebView`)** loading `index.html` from `app/src/main/assets/`, or
- **Capacitor / TWA (Trusted Web Activity)** pointing to the live GitHub Pages URL or bundled assets.