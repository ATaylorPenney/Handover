# Harris Farm — Shift Handover PWA

Mobile-first progressive web apps for Perishables and Ambient shift handovers at Greystanes DC.

---

## How to get this live in 5 minutes

### Step 1 — Create a GitHub account
Go to https://github.com and sign up (free). You only need one account for both forms.

### Step 2 — Create a new repository
1. Click the **+** icon (top right) → **New repository**
2. Name it: `handover`
3. Set it to **Public**
4. Tick **Add a README file**
5. Click **Create repository**

### Step 3 — Upload the files
1. Inside your new repo, click **Add file** → **Upload files**
2. Drag and drop the entire contents of this folder (everything: index.html, the perishables folder, the ambient folder)
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Branch: **main** / folder: **/ (root)**
4. Click **Save**

### Step 5 — Get your URL
After about 60 seconds, your site will be live at:
```
https://YOUR-GITHUB-USERNAME.github.io/handover/
```
That's your link. Share it with supervisors.

---

## Installing on phones (supervisors do this once)

### iPhone (Safari)
1. Open the link in **Safari**
2. Tap the **Share** button (box with arrow)
3. Tap **Add to Home Screen**
4. Tap **Add**

### Android (Chrome)
1. Open the link in **Chrome**
2. Tap the **three dots** menu
3. Tap **Add to Home screen**
4. Tap **Add**

The app icon will appear on their home screen. It opens full screen, works offline, and behaves like a native app.

---

## Updating the forms
To make changes, edit the relevant `index.html` file and re-upload it to the repository. GitHub Pages updates within ~60 seconds.

---

## Files in this package
```
index.html                  ← Landing page (pick Perishables or Ambient)
perishables/
  index.html                ← Perishables handover form
  manifest.json             ← PWA config
  sw.js                     ← Service worker (offline support)
  icon-192.png              ← App icon (home screen)
  icon-512.png              ← App icon (splash screen)
ambient/
  index.html                ← Ambient handover form
  manifest.json             ← PWA config
  sw.js                     ← Service worker (offline support)
  icon-192.png              ← App icon (home screen)
  icon-512.png              ← App icon (splash screen)
```
