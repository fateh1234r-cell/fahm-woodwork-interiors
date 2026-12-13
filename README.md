# Fahm Woodwork And Interiors: one-page site (draft)

Plain HTML/CSS/JS, no build step. Open `index.html`, or serve the folder (`npx serve .`).
Generated from `../_build` (`node build.mjs ./clients-11-20.mjs`). Edit content in `_build/clients-11-20.mjs` and rebuild, or edit this folder by hand once the generator is retired.

## Confirm with the client
- [ ] HOURS: Google says 24 hours, their rate card says 8 AM–9 PM. Site shows 8–9 for now
- [ ] Second number 98867 67408: show both?
- [ ] Visit charge "from ₹399" (rate card): add it to the site?
- [ ] Years in business (20–27 per listings): add to the stats once confirmed
- [ ] Owner name for the About section
- [ ] Photos of repaired cricket bats for the Cricket bat repair section
- [ ] WhatsApp on 098867 67418 (assumed)
- [ ] Areas served (inferred from the address)

## Before going live
- [ ] Replace the placeholder photos in `assets/img/` with 6–10 of the client's own project photos (their Google listing already has some). Keep the file names, or update `_build/clients.mjs`.
- [ ] Delete every element marked `data-remove-before-launch` (the preview strip at the top and the "Draft: sample photos" note in Work).
- [ ] Update `CREDITS.md` once the stock photos are gone.
- [ ] Set the real domain in `<link rel="canonical">`, the `og:` tags and the JSON-LD `url` (currently `https://fahm-woodwork-interiors.pages.dev/`).
- [ ] Optional: add a Web3Forms key in `assets/js/site-config.js` if the client also wants enquiries by email (the form currently opens WhatsApp with the details filled in).

## After launch
- [ ] Add the site link to the client's Google Business Profile.
