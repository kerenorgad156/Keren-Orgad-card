# Digital Business Card — Design Spec
**Date:** 2026-05-28  
**Owner:** Keren Orgad

---

## Goal

A digital business card that Keren can share at conferences via two channels:
1. **AirDrop** — open the card locally in iPhone Safari and AirDrop to nearby contacts
2. **QR code** — anyone (iPhone or Android) scans the QR code and reaches the profile online

---

## Card Content

| Field | Value |
|-------|-------|
| Name | Keren Orgad |
| Credential | CPA |
| Title | AI Finance Transformation Specialist |
| Company | *(none)* |
| Phone | 054-30-87-888 |
| Email | keren@org-finance.com |
| Profile page | `KerenOrgad_Profile.html` (existing Hebrew profile) |

---

## Visual Design

- **Style:** Dark & impressive — deep navy blue gradient (`#0f172a` → `#1e3a5f`)
- **Accent bar:** Thin blue gradient strip at the top (`#3b82f6` → `#60a5fa`)
- **Typography:** System UI / Segoe UI, white on dark
- **Name:** Large, bold (`26px`), white
- **CPA:** Small caps, muted (`#94a3b8`)
- **Title:** Medium, blue-tinted (`#93c5fd`)
- **Contact details:** Icon + text, light grey (`#cbd5e1`)

---

## Features

### 1. QR Code
- Embedded directly in the HTML using the `qrcode.js` CDN library
- Points to the hosted URL of `KerenOrgad_Profile.html`
- Rendered as a white square with rounded corners, centered on the card
- Falls back gracefully if JS is disabled (shows a "Scan coming soon" message)

### 2. Save Contact Button
- Downloads a `.vcf` (vCard 3.0) file via a `<a href="data:...">` link
- vCard includes: full name, title, phone, email, profile URL
- Works offline (no server needed)

### 3. View Profile Button
- Links to `KerenOrgad_Profile.html`
- Online: absolute URL to hosted page
- Offline (AirDrop): relative path — both files must be in the same folder on the device

---

## Files

| File | Description |
|------|-------------|
| `business-card.html` | The main card — self-contained, works offline and online |
| `KerenOrgad_Profile.html` | Existing Hebrew profile page (already created, copied into project) |
| `.gitignore` | Excludes `.superpowers/` brainstorm files |

No build step, no dependencies beyond one CDN call for QR code generation.

---

## Hosting

- **Platform:** GitHub Pages (free, no account needed beyond GitHub)
- **Repo:** `keren-orgad-card` (public repo, gh-pages branch or `/docs` folder)
- **URLs after deploy:**
  - Card: `https://<username>.github.io/keren-orgad-card/`
  - Profile: `https://<username>.github.io/keren-orgad-card/KerenOrgad_Profile.html`
- The QR code in the card will encode the profile URL above

---

## AirDrop Flow

1. Keren opens `business-card.html` in Safari on iPhone
2. Taps Share → AirDrop
3. Recipient accepts — `business-card.html` opens in their browser
4. They tap **Save Contact** or **View Profile**

> **Note:** Safari AirDrop sends one file at a time. The **View Profile** button will therefore always link to the **online hosted URL** (not a relative path). This means the recipient needs internet to view the full profile — which is standard for any conference scenario. The **Save Contact** button works fully offline since it uses a data URI embedded in the card.

---

## Out of Scope

- Backend / server-side logic
- Analytics or tracking
- Custom domain (can be added later)
- Animations beyond CSS transitions
