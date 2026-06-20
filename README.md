# Tide — SVT Daily Check-in

A 60-second daily symptom tracker for a right-calf superficial venous thrombosis (SVT).
One self-contained `index.html`. No build step, no server, no dependencies. Works offline once loaded.

## What it tracks
- **vs. yesterday** (better / same / worse) — the fast gestalt
- **Pain** (0–10), location (calf / hamstring / quad / spreading up), and quality
- **The cord** — is the firm vein bigger or longer? (your at-home read on clot growth)
- **Swelling** — tape-measure cm (right vs left) *or* a by-eye estimate
- **Skin** — redness (incl. spreading), warmth, discoloration, hardness
- **Function** — walking comfort, activity, self-care (ibuprofen, compress, elevation, compression, Xarelto)
- **Safety check** — red flags that prompt you to call your doctor or seek emergency care
- **Notes**

Plus a **Trends** tab (pain "tide" chart, calf-circumference chart, watch-flag frequency)
and a **Log** tab with CSV export and a one-tap **visit summary** to paste/show your hematologist.

Your data stays in your browser on your device (localStorage). Nothing is uploaded anywhere.

## Put it on GitHub Pages
1. Create a new repo (e.g. `svt-tracker`).
2. Upload `index.html` to the root.
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `/root` → Save.
4. Wait ~1 minute. Your app is live at `https://<your-username>.github.io/svt-tracker/`.
5. Open it on your phone and tap **Share → Add to Home Screen** so it opens like an app.

## Note
This is a personal log, not medical advice or a diagnosis. If something feels wrong, contact
Dr. Parsi or your care team, or seek emergency care. Follow-up: Jul 24.
