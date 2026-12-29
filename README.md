# HappyCards

For any type of celebration card. A cheerful, mobile-first greeting card studio. Made by Sujal Kumar Bera.

- 60 illustrated card designs across 13 categories
- 134 ready-made wishes, 32 SVG stickers and 20 animated GIFs
- 24 preset colors for backgrounds and text, plus custom color pickers
- Interactive headline particle effects, live card previews, sender/recipient personalization and opening animations
- Shareable URLs, QR codes, WhatsApp sharing and device-local saved cards
- No login or backend required

## Run locally

`python -m http.server 8080`, then open the local address in a web browser.

## GitHub Pages

In repository Settings > Pages, deploy from the main branch, root directory. The site uses relative paths and the source is buildless.

## How card data works

Card data is JSON encoded in the link fragment and local browser storage. The code does not upload visitors' cards to the repository. Anyone with a card link can read its contents, so do not include secrets. Large uploaded photos can create links too long for some services. Countdown is a display effect, not a secure time lock.

All design assets are original vector illustrations and animated GIFs. QR generator attribution is in assets/js/QR-LICENSE.txt.
