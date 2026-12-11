# MATRIX 001 — Live Event Platform

Static `github.io` frontend connected to a private **Google Sheets + Google Apps Script** backend.

## Architecture & Security

- **[index.html](index.html)** *(Public GitHub Pages)*: Contains **zero** attendee PII, **zero** roster arrays, and **zero** passcodes. Includes an offline synthetic rehearsal mode (`REHEARSAL`).
- **Google Sheet** *(Private — Restricted to Organisers)*: Converted from `MATRIX_001_Final_Matchmaking.xlsx`. Preserves all `Challenges!K:L` and `Read me!B4:B6` `COUNTIF` / `COUNTIFS` formulas.
- **Apps Script (`google-sheets-backend/Code.gs`)**: Stores `ADMIN_PASSCODE`, `RECEPTION_CODE`, and `TOKEN_SECRET` in **Script Properties** (separate secret storage) and issues HMAC-signed tokens.

---

## 1. Set Up the Google Sheets Backend (5 Minutes)

1. Upload `MATRIX_001_Final_Matchmaking.xlsx` to Google Drive and open it.
2. Click **File → Save as Google Sheets** (keep **Share** set to **Restricted**).
3. In the Google Sheet, open **Extensions → Apps Script**:
   - Paste the contents of `google-sheets-backend/Code.gs` into `Code.gs` and press **Ctrl+S**.
4. Open **Project Settings (⚙️) → Script Properties → Add script property**:
   - `ADMIN_PASSCODE`: *(set your strong organiser passcode)*
   - `RECEPTION_CODE`: *(set your reception check-in code)*
   - *(Optional)* `TOKEN_SECRET`: *(auto-generated on first request if omitted)*
5. Click **Deploy → New deployment → Select type (⚙️): Web app**:
   - **Execute as**: `Me`
   - **Who has access**: `Anyone`
   - Click **Deploy**, authorize access, and copy your `https://script.google.com/macros/s/.../exec` URL.

---

## 2. Connect `index.html` & Deploy to `github.io`

1. Open `index.html` and paste your `/exec` URL into line 67:
   ```js
   const DEFAULT_API_URL = "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec";
   ```
   *(You can also test locally first by opening `index.html` in a browser and pasting the URL into the setup prompt.)*

2. Initialize Git and push **only** the safe public files (`.gitignore` blocks `*.xlsx`, `*.csv`, `MATRIX 001.html`, and `google-sheets-backend/`):
   ```powershell
   git init
   git status   # Verify ONLY .gitignore, README.md, and index.html are untracked
   git add .gitignore README.md index.html
   git commit -m "Deploy MATRIX 001 frontend"
   git branch -M main
   git remote add origin https://github.com/<YOUR_ORG_OR_USER>/<REPO_NAME>.git
   git push -u origin main
   ```

3. In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)` → Save**.

---

## 3. Event-Day URLs (QR Code & Projector Shortcuts)

Once live at `https://<user>.github.io/<repo>/`:

- **Attendee Reception QR Code** *(hides top nav bar)*:
  `https://<user>.github.io/<repo>/?view=gate&kiosk=1`
- **Projector / Big Screen Arena** *(hides top nav bar; press `N` anytime to toggle nav, `M` to unmute audio)*:
  `https://<user>.github.io/<repo>/?view=arena&kiosk=1`
- **Organiser Command Centre**:
  `https://<user>.github.io/<repo>/?view=admin`
- **Reviewer Simulated Full-Attendance Match Breakdown**:
  `https://<user>.github.io/<repo>/?view=examples`
