# Casa Urashima — website (development build)

A single-page, cinematic site for Casa Urashima, Garapan, Saipan.
Plain HTML, CSS and JavaScript, with no build step.

## Run it locally

```bash
node serve.js
```

Then open http://localhost:5173. Add `?intro` to the URL to replay the opening
sequence. Otherwise it plays once per browser session.

## Files

| Path | What it is |
|---|---|
| `index.html` | Page structure, SEO meta, structured data |
| `css/styles.css` | Palette, typography, washi textures, all layouts |
| `js/content.js` | **All restaurant content**: facts, menu, signature dishes, gallery, hours, photos. Edit this file, not the HTML. |
| `js/hero.js` | Opening: folding-screen intro, WebGL light/smoke/seigaiha scene, gold dust, sliding-door transition |
| `js/art.js` | Photo loading, fallback placeholder artwork, and the ensō brush stroke |
| `assets/photos/` | Official restaurant photos, web-optimized |
| `js/main.js` | Section rendering, scroll choreography, menu tabs, gallery lightbox, reservation request form |
| `CONTENT-VERIFICATION.md` | Every fact still to be confirmed with the restaurant |

Libraries load from CDNs: GSAP 3.12.5 + ScrollTrigger (cdnjs), Lenis 1.1.13
(unpkg), and fonts from Google Fonts.

## Photographs

All 57 photos in `assets/photos/` come from the official Casa Urashima Facebook
page. They were cropped, resized and re-encoded for the web (about 3 MB in
total). Each dish photo was matched using the restaurant's own labels; see
`CONTENT-VERIFICATION.md`. **Get the restaurant's written permission before
publishing.**

Photos are registered in `js/content.js` under `photos` (slug → file and alt
text). Menu items point to a photo with `photo: "<slug>"`.

To replace a photo with a better one, for example from a professional shoot:
1. Save it over the existing file, such as `assets/photos/blue-crab.jpg`
   (about 1600–2000 px on the long edge).
2. Update its `alt` text in `js/content.js` if the picture changes.

To add a photo for a dish that has none (it shows a numbered medallion):
1. Add the file.
2. Register it under `photos`.
3. Add `photo: "<slug>"` to that menu item.

Dishes without an official photo: Fresh Springroll, Peetan Tofu, Green Apple &
Pear Caesar, Avocado Tomato Salad, the pizzas other than Margherita and Rib Eye,
Tomato Basil, Eringi Peperoncino, Cod Roe, Salty Plum, both risottos, and Ice
Cream.

## Accessibility and motion

- Respects the visitor's "reduce motion" system setting. There is also a
  **Reduce motion** switch in the footer and in the mobile menu.
- With reduced motion the intro, smooth scrolling, pinned sections and
  animated grain are off. The hero renders as a still frame.
- Keyboard: skip link, focus styles, arrow keys on menu tabs, and a lightbox
  with Esc, arrow keys and a focus trap.

## Reservation form

The form does not book anything. It composes a request and opens WhatsApp or
the visitor's email app, ready to send. The page says plainly that a table is
confirmed only when the restaurant replies.
