# Itqan Pro: update notes

## How to upload to GitHub (no command line needed)
1. Unzip this file. Open the `itqan-pro` folder inside it.
2. On github.com open your repository `tetagemohsen-cmyk/itqan-pro`.
3. Click **Add file → Upload files**, then drag in **everything inside the folder** (index.html, 404.html, assets, and the other files). Keep the `assets` folder structure.
4. Write a commit message (for example "Redesign and fixes") and click **Commit changes**.
5. Wait about a minute, then open https://tetagemohsen-cmyk.github.io/itqan-pro/ and press Ctrl+Shift+R (hard refresh).

هذه النسخة مجهزة للنشر من حساب tetagemohsen-cmyk على رابط جديد.

## Your design choices (applied)
Palette A Refined Indigo · Header 2 Floating pill · Buttons 3 Sharp with depth · Cards 3 Photo overlay · Typography 1 Alexandria + Outfit · Homepage 2 Centered with facts strip.

Small additions to your picks: the colored icon stays in the top corner of each service card, and the four training cards use the outlined button so the page doesn't carry four heavy filled buttons in a row.

## Fixes
- Hamburger menu no longer shows on desktop.
- Arabic is now the default for every visitor. English opens only after someone taps the language button, and the choice is remembered.
- Mobile: sticky "Request a service / Join as a pro" bar (hides while the request or join form is on screen). The chat button moved up so it no longer covers the form or the bar.
- Larger tap targets on links and buttons.
- Social preview image uses a full URL (needed by WhatsApp, Facebook, X); PNG app icons and a working web manifest added; 404 page added.
- Arabic headline no longer clips its descenders. Fuchsia removed from the favicon and all gradients.

## Trust and content (nothing invented)
- Removed: "15 minutes", "100%", "4.9 / 5", the star-rating card, "most requested", "within minutes", "in seconds", and the response-time figure in the dashboard and chat replies.
- Added four facts you can count on the site: 3 service sectors, 3 vetting stages, 4 training tracks, 4 order stages.
- New "How we vet every pro" steps, taken from your own FAQ.
- Dashboard says clearly that its names and requests are samples. Its "avg. response" tile now shows open requests.
- Chat assistant is labeled as an automated assistant with preset answers.
- Contact section stays hidden. To show it, fill in `assets/js/contact-config.js` (phone, WhatsApp, email). Filled values appear in the footer, and WhatsApp also adds a button to the mobile bar.

## Experience
- Request form is now 3 steps (service, your details, confirm) with a progress bar, per-step checks, a review summary, and the map in step 2.
- Phone fields accept Arabic digits (٠١٠…) and convert them, limited to 11 digits.
- Modals keep keyboard focus inside and return it when closed. Form fields are flagged for screen readers. Button and menu labels are translated.

## Still to know
- Fonts (Google Fonts) and map tiles (OpenStreetMap) load from the internet. I could not download the fonts here to host them yourself.
- The chat assistant and the forms are still demo features: nothing is sent anywhere yet. Connect the forms to WhatsApp or an API before real use.
- Sample dashboard people are demo data and stay in Arabic in the English version.
- Some marketing wording ("سرعة استجابة", "ضمان وجودة مقاسة", "الأفضل") is worth reviewing, since it is a claim you should be able to back up.
- If you change the website address, update `canonical`, `og:url`, `og:image` in index.html and the address in sitemap.xml.
- Added: 404.html, contact-config.js, 4 PNG icons. Changed: index.html, site.css, app.js, site.webmanifest, favicon.svg, README.md.
