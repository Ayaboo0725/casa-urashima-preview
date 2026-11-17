# Casa Urashima — content & photo checklist

This is a **development build**. Most content now comes from the restaurant
itself: its official Facebook page, posts and menu pages, collected November 2026.
In the browser, anything still unconfirmed shows a dashed **VERIFY** tag
(3 items at the moment).

## Before launch: permission

The photos are the restaurant's own, taken from
[facebook.com/official.casa.urashima](https://www.facebook.com/official.casa.urashima).
Before publishing, get Casa Urashima's written OK to use them on the website.
A short email or message from the owner is enough. If any photo was taken by an
outside photographer, the restaurant should confirm it may be reused.

## Confirmed from official sources

| Item | On the site | Source (official Facebook) |
|---|---|---|
| Founded | 2001 | Page intro “Founded in 2001” |
| Cuisine & chef | Japanese–Italian fusion, curated by Chef Taro Okawa | Page intro |
| History | Behind Kristo Rai Church until 15 Aug 2023; reopened 7 Sep 2023 | Relocation announcement; “Last 2 days operation at present location”; Grand Opening flyer |
| Address | Micro Beach Road, Garapan, next to New Wave Dental | Relocation announcement; Grand Opening flyer |
| Reservations | +1 (670) 233-3303 | Posts: “Reservation 670-233-3303” |
| WhatsApp | +1 (670) 287-3303 | Posts and page contact info |
| Email | casaurashima@gmail.com | Page contact info |
| Instagram | @official_casa_urashima | Grand Opening flyer |
| Dinner | Monday–Saturday, 5:30–10:00 PM | Posts 2024–2025 |
| Lunch | Take-out only, Monday–Friday, 11 AM–2 PM, last order 1:30 | Most recent post and “Take Out Only” menu |
| Parking | Parking lot for guests | July 4th post |
| Services | Dine-in · Outdoor seating · Take-out | Page info |
| Menu, descriptions, prices | All categories, items 1–55, new items, Dinner Set $120, bar | Official 8-page menu and the two “Popular Menu” photo sheets |

## Still to confirm (VERIFY tags)

| # | Item | Why |
|---|---|---|
| 1 | “Made to order… to be shared” | From guest reviews, not the restaurant |
| 2 | “Reservations recommended” | The restaurant asks for reservations, but “limited seating” comes from reviews |
| 3 | Google map pin | Google's listing may still show the old location. Check it points to Micro Beach Road. |

Also check:
- **Sunday closed.** Inferred from “Monday–Saturday” in every post.
- **Menu currency.** The menu pages are undated. Confirm prices and dishes are current, especially the take-out lunch list.
- **Peetan Tofu** and the **New Menu / Revival** items: confirm they are still served.

## How each dish photo was matched

Each photo was matched only on the restaurant's own labels:

- **Popular Menu sheets** (two official images): each tile is printed with its menu number and name, for example “45 Blue crab”. 42 dishes use these tiles.
- **Seafood collage** (official post “Bring the Sea to your plate”): tiles labelled “tuna”, “Mahi”, “blue crab”. Crops stop above the text.
- **Captioned posts:** “Spaghetti Vongole”, “Grilled chicken thigh”.
- **Steak:** sliced ribeye topped with rosemary, matching menu #22 (“topped with rosemary”) and its Popular Menu tile.
- **Hero / kitchen photo:** an uncaptioned kitchen shot, so it is labelled only “From the Casa Urashima kitchen” and not named as a dish.

Not used: staff group photos (people), a tile with a child in frame, the hiring,
holiday and closure notices, and the old-location photos except as history.

Dishes with no official photo show a numbered medallion instead. No placeholder
or stock image is presented as food.

## Before launch

1. Get photo permission (above) and confirm the 3 VERIFY items.
2. In `js/content.js`, set `devMode: false`. This hides the VERIFY tags and the dev bar.
3. In `index.html`, remove `<meta name="robots" content="noindex, nofollow">`.
4. Add `<link rel="canonical">` and `og:url` once the domain is known.
