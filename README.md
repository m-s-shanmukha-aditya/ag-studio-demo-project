# AG Studio — Updated four-page starter website

Extract this folder and open `index.html` in Chrome or another modern browser. No build tools or server required for the demo. All pages are independent HTML documents, not hash-based routes. For public hosting, upload the entire folder intact.

## Edit the website
- `index.html`: Home, split text/photo layout, short introduction, three design values and a final enquiry call to action.
- `projects.html`: Portfolio, four cards and editable project descriptions/specifications in the card data attributes.
- `services.html`: Studio, three core services and four-step process.
- `contact.html`: Enquiry form and a responsive Google Maps embed, with all phone/email/hours in the footer.
- `styles.css`: Shared typography, layout, colours and responsive styles. Palette variables appear at the top.
- `script.js`: Shared navigation, image handling, portfolio filters/gallery and form/contact interactions.
- `config.js`: Approved contact details and optional real form endpoint. Leave demoMode true for a fictional outreach demo.
- `assets/logo.svg`: Original AG monogram.

The same small header/footer markup is present in every HTML file so every page works directly from disk. Edit each copy if changing the footer or navigation structure. City and contact values are configurable centrally. The contact form validates but deliberately does not transmit or store sample personal data. In real mode it can POST JSON to your configured HTTPS endpoint; the backend is not included. WhatsApp opens a prefilled chat only with an approved number in real mode. No fictitious credentials, testimonials or real client results are represented.

## Map configuration
The Contact page embeds a city-level map for Bhopal, the existing illustrative studio city. The map and its separate Open in Google Maps link use the city from `config.js`. To use an actual office location, set a verified `mapQuery` and optionally `map` in `config.js`, and disable demo mode only when real contact details are ready. Google Maps requires an internet connection; the map is not evidence of an actual studio.

## Photography
There are five primary stock image references (one home and four portfolio photos). No decorative stock images on Services/About or Contact. Photos load from `assets/images`, with secondary stock photo URLs as fallbacks. Images are reference imagery for fictional design concepts, not proof of completed work.

Primary photo sources:
- Hero: https://www.pexels.com/photo/modern-indian-living-room-with-sheesham-wood-accents-33559373/ (The Funiture Studio)
- Aangan Residence: https://www.pexels.com/photo/luxurious-living-room-in-kashmir-home-interior-34623004/ (Imad Clicks)
- Ivory Apartment: https://images.unsplash.com/photo-1600210492493-0946911123ea
- Olive Room: https://images.unsplash.com/photo-1517248135467-4c7edcad34c4

Pexels and Unsplash license information: https://www.pexels.com/license/ and https://unsplash.com/license
