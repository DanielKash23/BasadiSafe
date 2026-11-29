# BasadiSafe — independent web platform

A React + TypeScript + Vite + Tailwind website starter. It is a website, not an APK wrapper.

## Included
- Responsive desktop, tablet and mobile navigation and layouts.
- Six learning pathways with lesson cards, procedural Canvas explainer visuals, timeline, play/pause/replay controls.
- Quiz Arena and Picture Arena with per-option animated visual cards.
- Browser speech narration via the Web Speech API and feedback chimes via Web Audio.
- Country selector for South Africa, Kenya and Nigeria.
- Profile settings, high contrast, text size, speech rate, badges, XP and progress stored in localStorage.
- Escape-key disguise screen and emergency/help navigation.
- No login, cloud database, analytics or tracking code.

## Requirements
- Node.js 20.19+ (or a current supported Node LTS)
- Git
- A GitHub account
- A Cloudflare account
- Ownership of `basadisafe.org` (check registration availability before purchase)

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Build and test production output
```bash
npm run build
npm run preview
```
The production site is generated in `dist/`.

## Publish to your own GitHub repository
1. Create a new empty GitHub repository named `basadisafe` under an account or organisation you control.
2. In this project folder:
```bash
git init
git add .
git commit -m "Initial BasadiSafe website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/basadisafe.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username or organisation.

## Deploy to Cloudflare Pages
1. Sign in to Cloudflare.
2. Go to **Workers & Pages → Create → Pages → Connect to Git**.
3. Connect your GitHub account and select the `basadisafe` repository.
4. Configure:
   - Framework preset: **Vite**
   - Production branch: `main`
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Root directory: `/`
5. Save and deploy. Cloudflare will provide a temporary `*.pages.dev` URL.

The `public/_redirects` file provides the SPA fallback for client-side navigation.

## Connect basadisafe.org
1. In Cloudflare Pages, open the project → **Custom domains** → **Set up a custom domain**.
2. Enter `basadisafe.org`; add `www.basadisafe.org` too if desired.
3. Follow Cloudflare's DNS instructions. If the domain is registered elsewhere, update the nameservers or add the exact DNS records Cloudflare requests.
4. Set a preferred canonical host (apex or www) and configure a redirect for the other.
5. Wait for DNS and TLS certificate provisioning. Test HTTPS on desktop and mobile.

**Domain note:** this project does not purchase or register the domain. You must register it with a registrar and keep the account, billing and recovery email under your control.

## Important safety, legal and medical launch checklist
This is a working product starter, not a medically or legally certified service.
- The hotline directory contains starter contact references and explicit verification warnings. Have every number, service description, availability and call route checked against current official sources in each country before public launch.
- Have South African, Kenyan and Nigerian legal content reviewed by qualified local legal partners. Do not assume South African rules apply in Kenya or Nigeria.
- Have SRH content reviewed by qualified clinicians and youth safeguarding specialists.
- Test all emergency flows with local safeguarding partners; the website is not an emergency dispatch service.
- Add a clear safety plan for shared devices. The disguise screen is a quick visual mask, **not** a secure exit, data erasure, or guarantee that browser history is hidden.
- The Escape shortcut can be blocked by some browsers, assistive technology or operating-system behaviour.
- Web Speech voices vary by browser/device and require user activation in many browsers. Narration is not a prerecorded studio voice track.
- Canvas visuals are procedural animated illustrations, not filmed video. They work without external video links.
- LocalStorage is not encrypted and can be read by anyone with access to the browser profile/device. Do not store names, contact details, health histories, intimate images, passwords or other sensitive personal information there.
- Clear local data does not remove browser history, screenshots, backups or data captured by the operating system.
- The Google font is fetched from Google Fonts. For strict third-party independence, self-host a licensed font file and remove the external font requests from `index.html`.
- Use HTTPS, keep dependencies updated, run accessibility and security reviews, and test on low-end Android phones and mobile browsers.

## Current scope / next engineering steps
- The country selector changes the help directory view, but curriculum lesson text is currently a shared starter curriculum; localise and review each country's legal/health content.
- XP and badges in this starter are awarded by local lesson/quiz interactions. Add robust completion rules and accessibility testing before release.
- Add content-management tooling only if needed. Avoid collecting identifiable learner data unless there is a compelling safeguarding-reviewed reason.
- Consider a professional threat model, privacy impact assessment and child safeguarding review before deployment to minors.
