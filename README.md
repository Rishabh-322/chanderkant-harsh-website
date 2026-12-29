# Chanderkant Harsh Website — GitHub Pages + FormSubmit

Static website prepared for GitHub Pages.

## Appointment form

The appointment form posts directly to FormSubmit and delivers submissions to:

`chanderkantharsh.mindhealer@gmail.com`

No Flask, PHP, SMTP credentials, Web3Forms key, or server-side backend is required.

### First FormSubmit submission

FormSubmit requires a one-time activation for a new recipient address. After the site is live, submit the appointment form once, open the activation email sent to `chanderkantharsh.mindhealer@gmail.com`, and confirm it. Submissions will then be delivered to that inbox.

## GitHub Pages

Upload the CONTENTS of this folder to the root of a GitHub repository so that `index.html` is at the repository root. Enable Pages from the `main` branch and `/ (root)`.

## Custom domain

The intended custom domain is `www.chanderkantharsh.com`. Configure it in Repository Settings > Pages, then point the GoDaddy DNS records to GitHub Pages. Do not remove MX/TXT/DKIM/SPF records used for email.

## December 29, 2026 website update

- The featured event is the **Third Eye Activation Workshop, 4–10 January 2027, 11 AM–12 PM daily, offline, ages 5–18, Sector 76, Faridabad**. The poster is `assets/event-poster-january-2027.webp`.
- The previous seven-day workshop poster remains in the Past Batch collection alongside the August and May 2026 batches. Its original poster did not specify dates, so no date was invented.
- The welcome dialog plays `assets/workshop-january-2027.mp4` automatically, muted and looping, on every page load or refresh. Visitors can unmute, pause or close it. The video stops and resets when the dialog closes and restarts when reopened via **Watch Workshop Video** in Events.
- The Google review count is 15; the existing rating is unchanged.
- The appointment form, FormSubmit settings and custom domain configuration are unchanged.

## Deploying the update

Extract the ZIP and copy its contents into the root of your existing cloned Git repository, replacing files with matching names and merging the assets folder. This archive intentionally does not include the .git directory, so your existing repository's history and remotes will remain intact.

Commit and push to the GitHub Pages deployment branch. CSS and script URLs have a new cache-busting version. GitHub Pages deployments can take a few minutes to propagate; perform a hard refresh (Ctrl+Shift+R) if the old version is cached.
