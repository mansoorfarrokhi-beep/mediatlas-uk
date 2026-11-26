# MediAtlas UK — Website prototype v0.1

A static, responsive website prototype for evaluation. It runs in a browser and requires no server-side database.

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static web server.

## Free public hosting (Cloudflare Pages)
1. Create a free Cloudflare account.
2. Create a GitHub repository and upload the contents of this folder (keep `index.html` at the repository root).
3. In Cloudflare Dashboard, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select the repository. For a plain static site, leave the build command empty and set the output directory to `/` (or the repository root, depending on the interface).
5. Deploy. Cloudflare will assign a free `*.pages.dev` address and provide HTTPS.
6. You can later choose a project subdomain in the Pages project settings.

You must create and control the hosting account yourself. Do not share your account password or two-factor authentication codes.

## Security and privacy scope
- Static front-end only: no API, server, login, patient records, analytics, or form submission.
- HTTPS is provided by the hosting platform after deployment.
- No absolute security guarantee is possible. Review hosting settings, access controls and dependencies before public launch.
- Google Fonts is an external dependency. For a stricter privacy posture, remove the `@import` in `styles.css` and use system fonts.
- This is a prototype and has not undergone penetration testing, accessibility audit, clinical validation, or formal security assessment.

## Clinical and regulatory limitations
All medicine entries are illustrative demo content. They are not a substitute for the NHS, BNF, SmPC/PIL or professional judgement. No dosing recommendations, interaction checking, diagnosis or treatment recommendations are implemented. Do not use this prototype for clinical decisions or enter patient-identifiable or confidential information.

Before a real UK launch, obtain appropriate licences for medicine data, validate content with qualified UK clinicians/pharmacists, define intended purpose and assess whether MHRA medical-device requirements apply. Consider UK GDPR / Data Protection Act obligations, accessibility (WCAG 2.2 AA), and NHS clinical safety standards where relevant.

## Current features
- Responsive desktop and mobile layout
- Medicine search and category filtering (8 illustrative entries)
- Medicine detail modal with explicit demo warnings
- English, Persian and Arabic UI translations; language selector includes the intended 11 language options (remaining languages currently retain English interface copy)
- RTL layout for Persian, Arabic and Urdu
- BMI and mg/g conversion utilities
- MHRA official website link
