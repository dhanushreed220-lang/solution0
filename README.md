# Think Med Solutions — Website

A single-page marketing site for Think Med Solutions (Medical Billing & Revenue Cycle Management). Pure static HTML/CSS/JS — no build step, no server code, no environment variables.

## Structure

```
index.html    # the entire site (markup + styles + interactivity)
vercel.json   # deployment config
package.json  # project metadata
```

## Run it locally

```bash
npx serve .
```

## Deploy to Vercel

**Dashboard**
1. Push this folder to a GitHub repo (or use the one you already connected).
2. vercel.com → **Add New Project** → import the repo.
3. Framework preset: **Other**. Leave build command empty.
4. Click **Deploy** — no environment variables needed.

**CLI**
```bash
npm i -g vercel
vercel
```

## Contact form

The form on the Contact section submits to **[FormSubmit.co](https://formsubmit.co)**, a free third-party form backend — no server code or hosting config required. It's already wired to:

**dhanushreed220@gmail.com**

### One-time activation (important)

The **first** time the form is submitted after deployment, FormSubmit sends a confirmation email to dhanushreed220@gmail.com asking you to click a link to activate delivery for this site. Until that link is clicked:
- the first submission won't arrive in the inbox (it's the activation request itself)
- submit the form once yourself right after deploying, check that inbox (including spam folder), and click "Confirm"
- after that, every future submission is delivered automatically

### Changing the destination email

If you ever want submissions to go to a different address, replace `dhanushreed220@gmail.com` in **two places** in `index.html`:
1. The `<form action="https://formsubmit.co/...">` attribute
2. The `fetch('https://formsubmit.co/ajax/...')` call near the bottom of the file

The new address will need its own one-time confirmation click, same as above.

### Spam protection

A hidden field named `_honey` silently discards bot submissions server-side (FormSubmit's built-in honeypot convention) — real visitors never see it.

## Other things to connect before going live

- **Booking CTA**: swap the "Book a Consultation" button's behavior for a scheduling tool (e.g. Calendly) if you want instant self-serve booking.
- **Resource downloads**: the checklist/guide cards currently link to the contact form ("Request a copy"). Replace with direct PDF download links once those documents exist.
- **Email/phone**: replace the placeholder email and phone number in the Contact section and footer with your real details.
- **Favicon/logo**: the current mark is a simple generated "TM" icon — swap in a real logo file if you have one.

## Notes on the design

- Colors, type, and the "claim ledger" hero widget were designed around the billing/RCM subject matter (claim codes, statuses, clean-claim rate) rather than a generic template.
- Fully responsive down to mobile, keyboard-focus visible, and respects `prefers-reduced-motion`.
