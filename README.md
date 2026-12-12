# Clinic website (for GitHub Pages and PayU onboarding)

Seven pages: Home, Services & fees, About us, Contact us, Terms & conditions, Privacy policy,
Refund & cancellation policy. All clinic details live in **_config.yml**. The pages read them from there.

## Put it online (free, about 10 minutes)
1. On GitHub, create a **new public repository**, e.g. `clinic-site`. Keep it separate from the billing
   app's repository, which should stay private.
2. Upload every file and folder from this zip, keeping the `_layouts` and `assets` folders. Use "Add file" →
   "Upload files", or `git push`.
3. Repository → **Settings → Pages** → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
4. After a minute or two the site is live at `https://<your-username>.github.io/clinic-site/`.

## Fill in the clinic details
Open `_config.yml` on GitHub (pencil icon), change every value that starts with **CHANGE**, and commit.
The site rebuilds by itself in about a minute. Check that no "CHANGE" text is left on any page.

- `legal_name` must match the name on the PayU account / bank account.
- Fees can be approximate ("from ₹250"). Patients see the counter price list on the day.
- Read the three policy pages once and adjust any rule that doesn't match how the clinic works,
  e.g. the medicine return days or `refund_days`.

## For PayU onboarding
Give PayU the site's address. The policy pages are at:
- `.../terms.html`
- `.../privacy.html`
- `.../refund.html`
- `.../contact.html`
- `.../about.html`
- `.../services.html` (pricing)

## Later: your own domain
Buy a domain (e.g. `yourclinic.in`), then Settings → Pages → Custom domain. Nothing in the site needs changing.
