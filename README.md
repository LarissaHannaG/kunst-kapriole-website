# Kunst Kapriole – Website

Website for **Kunst Kapriole**, the Büro für Kunst- und Kulturvermittlung of Hanna Pongratz (Kunsthistorikerin M.A. · Museumspädagogin). The site is in German and speaks to museums and cultural institutions.

Plain HTML and CSS: seven pages and one shared stylesheet. No build step and no dependencies apart from Google Fonts.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Startseite |
| `leistungen.html` | Leistungen (six services) |
| `ueber-mich.html` | Über mich (profile, career, studies) |
| `honorare.html` | Honorare (rates, flat fees, example calculation) |
| `kontakt.html` | Kontakt (contact details, enquiry form, process) |
| `impressum.html` | Impressum (placeholder) |
| `datenschutz.html` | Datenschutz (placeholder) |
| `style.css` | Shared styles: colours, type, stripes, buttons, header, footer |

## Design

- **Colours:** Tangerine `#EB5B2D`, Persimmon `#C2401A` (buttons), Butter `#F6DE8D`, Powder Blue `#BBD2EC`, Sea Glass `#BFE3D2`, Blush `#F7C6C0`, Oat `#F5EFE3`, Paper `#FFFAF1`, Cocoa `#2E1F17`, Rust `#8A3416`
- **Fonts (Google Fonts):** Bagel Fat One (logo), Instrument Serif (headings), Caveat (handwritten notes), DM Sans (body)
- **Responsive:** below 720px the header splits into two rows and all columns stack.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Before going live

- [ ] Replace every `XXX` with the real email, phone number and address (contact page, footer, Impressum)
- [ ] Complete the Impressum (street, postcode, VAT ID or Kleinunternehmer note)
- [ ] Add the full Datenschutzerklärung (depends on hosting and form setup)
- [ ] Connect the contact form to a form service (e.g. Formspree or Netlify Forms); it currently only prepares an email
- [ ] Replace the photo placeholders (hero photo, portrait)
- [ ] Consider self-hosting the fonts instead of loading them from Google, for GDPR

## Hosting

The site can be served as-is with GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).
