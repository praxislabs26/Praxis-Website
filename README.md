# Praxis website

Landing page for **Praxis**, a multi-day AI job simulation for finance internships and insight days. *Hire on proof, not polish.*

**Live site:** https://praxislabs26.github.io/Praxis-Website/

## What's in this repository

| File | What it is |
|---|---|
| `index.html` | The whole website in one file (HTML, CSS and JS). Each menu item shows its own short page (Home, How it works, Try it, Pricing, For firms, FAQ) using `#` links, so `…/#demo` opens straight onto the demo. Sections are assigned to pages with `data-page`, and the waitlist form sits at the bottom of every page. |
| `privacy.html` | The privacy notice (UK GDPR), linked from the waitlist form and footer. Update the date and contents if you add analytics, AI scoring or new services. |
| `assets/` | Logo files cut from the Praxis logo system: white lockup (header), white/black wordmark (footer), white icon, app tile and a 512px icon (profile pictures). |
| `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` | Browser tab and phone home-screen icons, from the app tile. |
| `og-image.png` | The 1200×630 preview image shown when the link is shared on LinkedIn, WhatsApp, iMessage, etc. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without processing. |

## Publishing on GitHub Pages

1. On GitHub, open this repository and go to **Settings › Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://praxislabs26.github.io/Praxis-Website/`.

Every push to `main` redeploys the site automatically.

To use your own domain later (e.g. `praxis.co.uk`), add it under **Settings › Pages › Custom domain** and follow GitHub's DNS instructions.

## Waitlist sign-ups

GitHub Pages only hosts static files, so the waitlist form sends each sign-up through [FormSubmit](https://formsubmit.co) to **praxisldn26@gmail.com**. You don't need an account.

**One-time setup:** the very first sign-up triggers an activation email from FormSubmit to praxisldn26@gmail.com. Click the link in it, and every sign-up after that arrives as an email with the address and type (student, employer or university). Submit a test sign-up yourself straight after publishing, so no real sign-ups are lost before activation.

Once it's activated, FormSubmit gives you a random alias for the address. If you swap it into `ENDPOINT` in `index.html`, the Gmail address no longer appears in the page source.

If a submission fails, the form shows an error and offers the email address instead, so no sign-up is lost silently.

## Contact

praxisldn26@gmail.com
