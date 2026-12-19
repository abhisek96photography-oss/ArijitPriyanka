# Arijit & Priyanka — Wedding Invitation

A mobile-first, static wedding invitation website ready for Vercel.

## Included
- User-controlled chapter navigation (the opening never advances automatically)
- Five supplied pre-wedding photographs
- Groom, bride, parents, sibling and pet-parent details
- Wedding and reception details with Google Maps links
- Original synthesized romantic piano-style background track
- Persistent play/pause music control
- The House of Tales logo and Call / WhatsApp / Email links
- No RSVP section

## Deploy to Vercel
1. Create a new GitHub repository, e.g. `arijit-priyanka-invitation`.
2. Upload **all contents** of this folder (the `index.html`, `README.md`, and `assets` folder) to the repository root.
3. In Vercel, choose **Add New → Project**, import this GitHub repository, and deploy.
4. Framework preset: **Other**. Build command: leave blank. Output directory: `.` (or leave the default for a static site).
5. After deployment, open the Vercel URL on a phone and test all chapters, maps, music, call and WhatsApp links.

## Notes
- The audio file is an original computer-synthesized piano-style instrumental, not a commercial recording.
- Music starts only after the visitor taps **Begin the journey**, because mobile browsers block autoplay.
- Event timings were not supplied, so none are displayed.
- The hill-station name was not supplied, so the design uses the couple's own photographs rather than naming a location.
- Add the remaining 2–3 photographs by placing them in `assets/` and updating the `photos` array in the script in `index.html`.
