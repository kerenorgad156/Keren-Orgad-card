# Digital Business Card Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a self-contained HTML business card for Keren Orgad that can be shared via AirDrop and QR code at conferences.

**Architecture:** Two static HTML files deployed to GitHub Pages — `business-card.html` (the card itself, with inline vCard generation, QR code, and dark navy design) and `KerenOrgad_Profile.html` (the existing Hebrew profile page). No build step, no backend.

**Tech Stack:** HTML/CSS/JS (vanilla), qrcode.js v1.0.0 (CDN), GitHub Pages (hosting)

---

## File Map

| File | Action | Responsibility |
|------|--------|----------------|
| `.gitignore` | Create | Excludes `.superpowers/` brainstorm files |
| `KerenOrgad_Profile.html` | Copy from OneDrive | The full Hebrew profile page |
| `business-card.html` | Create | Main card: dark navy design, QR code, Save Contact, View Profile |

---

## Task 1: Project Setup

**Files:**
- Create: `.gitignore`
- Copy: `KerenOrgad_Profile.html`

- [ ] **Step 1: Create `.gitignore`**

Create `C:\Users\korga\business-card\.gitignore` with this content:

```
.superpowers/
```

- [ ] **Step 2: Copy the existing profile page into the project**

Run in PowerShell:
```powershell
Copy-Item "C:\Users\korga\OneDrive\Documents\AI\AI in finance\landing\KerenOrgad_Profile.html" `
          "C:\Users\korga\business-card\KerenOrgad_Profile.html"
```

- [ ] **Step 3: Verify**

Open `C:\Users\korga\business-card\KerenOrgad_Profile.html` in a browser.  
Expected: The Hebrew profile page loads correctly with name, bio, and agent catalogue.

- [ ] **Step 4: Commit**

```bash
cd C:\Users\korga\business-card
git add .gitignore KerenOrgad_Profile.html
git commit -m "chore: add gitignore and copy profile page"
```

---

## Task 2: Build `business-card.html`

**Files:**
- Create: `business-card.html`

- [ ] **Step 1: Create `business-card.html`**

Create `C:\Users\korga\business-card\business-card.html` with the following content.  
Note: `PROFILE_URL` is a placeholder — it will be replaced in Task 4 once the GitHub Pages URL is known.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Keren Orgad · CPA</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100dvh;
      background: #0a0f1e;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      padding: 24px 16px;
    }

    .card {
      background: linear-gradient(160deg, #0f172a 0%, #1e3a5f 60%, #0f2744 100%);
      border-radius: 20px;
      padding: 36px 28px 32px;
      width: 100%;
      max-width: 360px;
      position: relative;
      overflow: hidden;
      box-shadow: 0 24px 64px rgba(0,0,0,0.5), 0 0 0 1px rgba(255,255,255,0.06);
    }

    /* Top accent bar */
    .card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 4px;
      background: linear-gradient(90deg, #3b82f6, #60a5fa, #93c5fd);
    }

    /* Subtle radial glow */
    .card::after {
      content: '';
      position: absolute;
      top: -60px; right: -60px;
      width: 200px; height: 200px;
      background: radial-gradient(circle, rgba(59,130,246,0.15) 0%, transparent 70%);
      pointer-events: none;
    }

    /* ── Name block ── */
    .name-block { margin-bottom: 24px; }

    .name {
      font-size: 28px;
      font-weight: 700;
      letter-spacing: -0.5px;
      color: #f8fafc;
      line-height: 1.15;
    }

    .credential {
      display: inline-block;
      font-size: 11px;
      color: #94a3b8;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-top: 5px;
    }

    .title {
      margin-top: 10px;
      font-size: 13.5px;
      color: #93c5fd;
      font-weight: 500;
      line-height: 1.45;
    }

    /* ── QR code ── */
    .qr-wrapper {
      display: flex;
      justify-content: center;
      margin: 22px 0;
    }

    #qrcode {
      background: #fff;
      padding: 10px;
      border-radius: 10px;
      line-height: 0;
    }

    #qrcode img, #qrcode canvas {
      border-radius: 4px;
      display: block;
    }

    .qr-label {
      text-align: center;
      font-size: 10px;
      color: #64748b;
      letter-spacing: 0.5px;
      margin-top: 7px;
      text-transform: uppercase;
    }

    .qr-fallback {
      font-size: 11px;
      color: #64748b;
      text-align: center;
      padding: 20px;
    }

    .qr-fallback a { color: #93c5fd; }

    /* ── Contact ── */
    .contact {
      display: flex;
      flex-direction: column;
      gap: 9px;
      margin-bottom: 22px;
    }

    .contact a {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 13.5px;
      color: #cbd5e1;
      text-decoration: none;
      transition: color 0.15s;
    }

    .contact a:hover { color: #f1f5f9; }

    .contact-icon {
      font-size: 15px;
      flex-shrink: 0;
    }

    /* ── Buttons ── */
    .buttons {
      display: flex;
      gap: 10px;
    }

    .btn {
      flex: 1;
      text-align: center;
      padding: 11px 8px;
      border-radius: 10px;
      font-size: 12.5px;
      font-weight: 600;
      text-decoration: none;
      transition: opacity 0.15s, transform 0.1s;
      cursor: pointer;
      display: block;
    }

    .btn:active { transform: scale(0.97); }

    .btn-primary {
      background: #3b82f6;
      color: #fff;
    }

    .btn-primary:hover { background: #2563eb; }

    .btn-secondary {
      background: rgba(255,255,255,0.08);
      color: #93c5fd;
      border: 1px solid rgba(148,163,184,0.2);
    }

    .btn-secondary:hover { background: rgba(255,255,255,0.13); }
  </style>
</head>
<body>
<div class="card">

  <div class="name-block">
    <h1 class="name">Keren Orgad</h1>
    <span class="credential">CPA</span>
    <p class="title">AI Finance Transformation Specialist</p>
  </div>

  <div class="qr-wrapper">
    <div>
      <div id="qrcode">
        <noscript>
          <p class="qr-fallback">Scan: <a href="PROFILE_URL">View Profile</a></p>
        </noscript>
      </div>
      <p class="qr-label">Scan for full profile</p>
    </div>
  </div>

  <div class="contact">
    <a href="tel:+972543087888">
      <span class="contact-icon">📱</span> 054-30-87-888
    </a>
    <a href="mailto:keren@org-finance.com">
      <span class="contact-icon">✉️</span> keren@org-finance.com
    </a>
  </div>

  <div class="buttons">
    <a id="save-contact" class="btn btn-primary" download="Keren-Orgad.vcf">💾 Save Contact</a>
    <a href="PROFILE_URL" class="btn btn-secondary" target="_blank" rel="noopener">👤 View Profile</a>
  </div>

</div>

<script>
  const PROFILE_URL = 'PLACEHOLDER_URL';

  // ── QR Code ──────────────────────────────────────────
  try {
    new QRCode(document.getElementById('qrcode'), {
      text: PROFILE_URL,
      width: 120,
      height: 120,
      colorDark: '#000000',
      colorLight: '#ffffff',
      correctLevel: QRCode.CorrectLevel.H
    });
  } catch (e) {
    document.getElementById('qrcode').innerHTML =
      '<p class="qr-fallback">QR unavailable offline</p>';
  }

  // ── vCard download ────────────────────────────────────
  const vcardLines = [
    'BEGIN:VCARD',
    'VERSION:3.0',
    'FN:Keren Orgad',
    'N:Orgad;Keren;;;',
    'TITLE:AI Finance Transformation Specialist',
    'TEL;TYPE=CELL:+972543087888',
    'EMAIL:keren@org-finance.com',
    'URL:' + PROFILE_URL,
    'END:VCARD'
  ];
  const blob = new Blob([vcardLines.join('\r\n')], { type: 'text/vcard;charset=utf-8' });
  document.getElementById('save-contact').href = URL.createObjectURL(blob);
</script>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify visual appearance**

Open `C:\Users\korga\business-card\business-card.html` in Chrome or Edge.

Expected:
- Dark navy gradient background fills the viewport
- Blue accent strip visible at top of card
- "Keren Orgad" name in large white text, "CPA" in small caps below
- "AI Finance Transformation Specialist" in blue-tinted text
- White QR code square in center (may show error or blank since PROFILE_URL is a placeholder — that's expected)
- Phone and email contact rows
- Blue "Save Contact" button and ghost "View Profile" button

- [ ] **Step 3: Verify Save Contact button**

Click **💾 Save Contact**.  
Expected: a file named `Keren-Orgad.vcf` downloads.  
Open the `.vcf` file in a text editor and verify it contains:

```
BEGIN:VCARD
VERSION:3.0
FN:Keren Orgad
N:Orgad;Keren;;;
TITLE:AI Finance Transformation Specialist
TEL;TYPE=CELL:+972543087888
EMAIL:keren@org-finance.com
URL:PLACEHOLDER_URL
END:VCARD
```

- [ ] **Step 4: Commit**

```bash
cd C:\Users\korga\business-card
git add business-card.html
git commit -m "feat: add business card HTML with dark navy design and vCard"
```

---

## Task 3: Deploy to GitHub Pages

**Goal:** Get a live URL so the QR code has a real target.

- [ ] **Step 1: Create a GitHub repository**

1. Go to https://github.com/new
2. Repository name: `keren-orgad-card`
3. Visibility: **Public** (required for free GitHub Pages)
4. Do NOT initialize with README (the repo already has content)
5. Click **Create repository**
6. Note your GitHub username — you'll need it in Step 3

- [ ] **Step 2: Push local files to GitHub**

Run in PowerShell (replace `YOUR_USERNAME` with your actual GitHub username):

```powershell
cd C:\Users\korga\business-card
git remote add origin https://github.com/YOUR_USERNAME/keren-orgad-card.git
git branch -M main
git push -u origin main
```

- [ ] **Step 3: Enable GitHub Pages**

1. Go to `https://github.com/YOUR_USERNAME/keren-orgad-card`
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Branch: `main`, Folder: `/ (root)`
5. Click **Save**
6. Wait ~60 seconds, then refresh — GitHub will show the live URL

Expected live URL:  
`https://YOUR_USERNAME.github.io/keren-orgad-card/`

Profile URL:  
`https://YOUR_USERNAME.github.io/keren-orgad-card/KerenOrgad_Profile.html`

- [ ] **Step 4: Verify both pages are live**

Open in a browser:
- `https://YOUR_USERNAME.github.io/keren-orgad-card/business-card.html` → card appears
- `https://YOUR_USERNAME.github.io/keren-orgad-card/KerenOrgad_Profile.html` → Hebrew profile appears

---

## Task 4: Wire Up the Real URL

**Files:**
- Modify: `business-card.html` — replace `PLACEHOLDER_URL` with the real GitHub Pages URL

- [ ] **Step 1: Replace the placeholder URL in `business-card.html`**

In `business-card.html`, find all 3 occurrences of `PLACEHOLDER_URL` and replace each with the real profile URL:

```
https://YOUR_USERNAME.github.io/keren-orgad-card/KerenOrgad_Profile.html
```

The three locations are:
1. `const PROFILE_URL = 'PLACEHOLDER_URL';` (in the `<script>` block)
2. `<p class="qr-fallback">Scan: <a href="PROFILE_URL">` (in the noscript block)
3. `<a href="PROFILE_URL" class="btn btn-secondary"` (View Profile button)

After replacement, the script block should look like:

```javascript
const PROFILE_URL = 'https://YOUR_USERNAME.github.io/keren-orgad-card/KerenOrgad_Profile.html';
```

- [ ] **Step 2: Verify QR code locally**

Open `business-card.html` in Chrome (requires internet for qrcode.js CDN).

Expected:
- A real, scannable QR code appears in the white square
- Scan with iPhone camera → should navigate to the Hebrew profile page

- [ ] **Step 3: Verify View Profile button**

Click **👤 View Profile**.  
Expected: Opens the Hebrew profile page on GitHub Pages in a new tab.

- [ ] **Step 4: Verify Save Contact vCard now includes real URL**

Click **💾 Save Contact**, open the `.vcf` in a text editor.  
Expected: The `URL:` line now shows the real GitHub Pages profile URL.

- [ ] **Step 5: Commit and push**

```bash
cd C:\Users\korga\business-card
git add business-card.html
git commit -m "feat: wire up real GitHub Pages URL in QR code and profile link"
git push
```

- [ ] **Step 6: Final live verification**

Open `https://YOUR_USERNAME.github.io/keren-orgad-card/business-card.html` in a browser.

Expected:
- Card loads with correct design
- QR code renders and is scannable
- Save Contact downloads correct vCard
- View Profile opens the Hebrew profile

---

## Task 5: Add to iPhone

- [ ] **Step 1: Open the card on iPhone**

On your iPhone, open Safari and navigate to:  
`https://YOUR_USERNAME.github.io/keren-orgad-card/business-card.html`

- [ ] **Step 2: Add to Home Screen (optional but recommended)**

Tap the **Share** button → **Add to Home Screen** → name it "My Card".  
This lets you open the card with one tap, like an app.

- [ ] **Step 3: Test AirDrop sharing**

1. Open the card in Safari on your iPhone
2. Tap the **Share** button
3. Tap **AirDrop**
4. Select a nearby contact
5. They receive `business-card.html` — it opens in their browser with full functionality

---

## Done ✅

The card is now:
- Live at `https://YOUR_USERNAME.github.io/keren-orgad-card/business-card.html`
- Shareable via AirDrop (single file, works on any browser)
- Scannable via QR code (links to Hebrew profile)
- Saves contact with one tap (works offline)
