# UI/UX audit: McDonald Jones, Simonds, Henley (Dec 2026)

Companion to [ui-ux-audit-2026.md](ui-ux-audit-2026.md). Those six sites were group/parent sites; these three are volume home builders, so this audit focuses on how they sell **house and land packages**, which is the prime focus.

Sources: homepage, house-and-land listing and home-designs listing for each site, fetched 2026-12-10. Henley's filters and forms are JavaScript-rendered and may be under-reported.

## Site summaries

### McDonald Jones Homes (mcdonaldjoneshomes.com.au)
- **Hero:** a video plus an offer carousel (01/03). CTA "Explore Home Designs". Search sits in a header overlay with "Popular" and "Recent" searches.
- **"I'm looking to..." persona tiles:** Build my first home, Upsize, Knockdown rebuild, Build an investment, Downsize.
- **House and land listing:**
  - Sort: Popularity, Price ↑↓, A–Z, New Arrivals.
  - Filters: a huge "Personalisation Filters" panel (about 20 ranges) covering Package type, Home type, Collection, beds/baths/cars/living, house and lot dimensions, budget (home only vs house and land), "Made for" (persona), features, suburb, region, estate and Land status (Registered / Not registered).
  - Map/list toggle.
- **Card:** status tag, facade name, lot address and estate, price, View Package, Favourite, Compare. Specs are **unlabelled numbers**.
- **Designs listing:** By Facade / By Floorplan / Both toggle, an "N Variations" count, "On Display" badges, and a compare tray that holds both designs and packages.
- **Trust:** 39 years, 25-year structural guarantee (it also says "lifetime" elsewhere), Supaloc steel frame, ProductReview 4.7 (2,292 reviews), dated offers (price lock, build now pay later).
- **Other:** MyChoice Studio, Home Loans and Conveyancing (a one-stop group), finance calculators, Moodboard, virtual and video tours, "Home.Made" webisodes.
- **Weak:** unlabelled specs, filter overload with no result count, broken `october://` link, "01 / 0" counter, move-in-ready homes sent off-domain, "update your browser" banner.

### Simonds (simonds.com.au)
- **Hero:** "First home or forever home, discover yours." with a **tabbed search** (Home Designs / Display Homes / House & Land / Townhomes). Fields are State, Storeys, Beds and Price, with "Search" and "All Filters".
- **Personalisation:** "Suggestions based on your location" design cards, plus a **Home Finder Wizard** quiz ("lifestyle, budget, and block") and a Knockdown Rebuild Wizard.
- **"Discover Your Building Options":** tabs for Designs, H&L, KDR, Display, Offers. "Tools & Help" tiles cover the gallery showroom, online design and the wizard.
- **House and land listing:**
  - Filters: Storeys, Beds, Price, Region, Suburb, Estate, plus Map toggle, Facades/Floorplans toggle and **Download PDF** of the listing.
  - Benefits strip: Land Secured · Design Defined · Fixed Price Guarantee · Style Your Own Way.
- **Card:** range badge (Emerge / Aspirations / Elevate), "Design 37 / Lot 167", estate and suburb, width/depth/area, "From $847,737" or P.O.A., "SALE Was/now" pricing, Virtual tour badge.
- **Trust:** 75 years, 50,000+ homes, Lifetime Structural Guarantee, Fixed price, Guaranteed site start, HIA/MBV/MBQ awards, long-form "Customer stories" (no star ratings).
- **Weak:** no compare or favourites, no bath/car/lot filters, P.O.A. prices, conflicting counts (100 vs 80 displays), duplicated sections, one-slide carousel.

### Henley (henley.com.au)
- **Homepage:** a tagline "Imagine. Now live it." plus a 7-item quick-link bar instead of a hero, then 6 promo tiles.
- **"Where we build" postcode check:** New build / Knockdown rebuild / Breakthrough, then a postcode check that reveals build-zone discounts.
- **Nav:** a drawer split by intent: Build · Buy · Demolish · House & land · Acreage · Display homes · Offers · Building with us · Inspiration. Tools include Block finder, Visualiser and Glossary.
- **House and land card (best of the three):**
  - "Free Fixed Site Costs" badge, design and code, facade name.
  - Estate and lot address, collection badge.
  - House size and land m².
  - **"Fixed price\*" $839,089**.
  - **Land status: "Land titled" / "Land titles Sep 2027"**.
  - Compare, and "See terms".
- **Design detail page:**
  - **Facade switcher** with about 10 facades and a floorplan size variant switch (267 / 306 / 322).
  - "On display at …" link to the display home.
  - Make enquiry and Download brochure buttons.
  - Room-labelled gallery and a virtual tour.
- **Display homes:** a List/Map toggle with Suburb and Estate filters. Location cards show the number of homes on display, the address (Maps link), a tel link, opening hours and "More details".
- **Trust:** Sumitomo Forestry parent backing, 50-year structural guarantee, an 18-month price lock, 7-star energy rating, charity homes.
- **Weak:** no visible filters on listings, a dev "Change Environment" switcher left in production, two unlabelled price bases, SEO copy pushes product down, no reviews.

## What all three get wrong (our edge)
1. Spec numbers without labels or icons on every card.
2. No visible result count or active-filter chips.
3. Weak or missing reviews (only McDonald Jones shows a rating).
4. Inconsistent claims (warranty years, display counts, badge wording).
5. Journeys that leave the site (completebymjh.com.au, issuu brochures).

## Patterns to inherit (ranked for a house-and-land-first group site)

| # | Pattern | From | Why |
|---|---|---|---|
| B1 | Tabbed hero search (H&L / Designs / Display / Ready-built) | Simonds | One entry point for every buyer intent |
| B2 | "I'm looking to..." persona photo tiles that pre-filter | McDonald Jones | Replaces our 4 buyer-stage cards with 5 clearer ones |
| B3 | Package card with fixed price, land status, lot and house size, facade, labelled specs | Henley + fixes | Answers "can I build now, what's included" |
| B4 | Sort + result count + active chips + "All filters" drawer (curated, ~8 fields) | McDonald Jones/Simonds, trimmed | Power without overload |
| B5 | Map / list toggle on packages | All three | Location is the first decision for H&L |
| B6 | Facade switcher + floorplan size variants on a featured design | Henley, McDonald Jones | Rich and visual |
| B7 | Home Finder quiz (3 questions, then filtered results) | Simonds | Gentle guided path for first-home buyers |
| B8 | Display home locator cards (homes on display, hours, directions, call, book) | Henley | Clearest offline bridge |
| B9 | Guarantees strip (fixed price, site start, structural guarantee, price lock) | Simonds/Henley | Strong trust in a short line |
| B10 | Ready-to-move-in homes kept **on our own domain** | McDonald Jones (fixed) | Avoids the completebymjh split |
| B11 | Video/virtual tour block + room-labelled gallery | All three | Asset-rich, high engagement |
| B12 | Postcode build-zone check | Henley | Personalised pricing hook |
| B13 | One compare tray for designs and packages | McDonald Jones | Extends our existing tray |
| B14 | Download/share shortlist as PDF | Simonds | Buyers share with partner/broker |

**Avoid:** about 20-field filter walls, P.O.A. prices, one-slide carousels, SEO text walls above product, journeys that leave the site, unlabelled numbers.

## Implemented in the mockup ([index.html](../index.html))
- **New logo:** a solid square "D" with a bar underneath, plus a spaced "DEDIVINE GROUP" wordmark. It uses the page 16 palette (navy on light, cream on dark).
- **Hero:**
  - A video slide plus 2 photo slides.
  - Tabbed search (B1), with fields that change per tab and "Popular" quick searches.
  - A link that opens the home finder quiz (B7).
- **Trust and buyer type:** a guarantees strip (B9), and 5 "I'm looking to…" photo tiles (B2) that filter the packages; knockdown rebuild goes to designs instead.
- **Packages:**
  - 9 cards (B3), each with a 3-photo slideshow and room labels.
  - Labelled spec icons, land size, frontage, home size, land status and a fixed price.
  - Save and compare on every card.
- **Package tools:** sort, an "All filters" dialog with about 7 fields, removable filter tags, a live result count, "Saved only", and a map/list toggle on an illustrative SE QLD map (B4, B5).
- **Featured design (B6):** 6 facades and 3 floorplan sizes, an add-to-compare button and a brochure button.
- **Move-in ready (B10):** 3 homes, kept on our own site.
- **Display homes (B8):** 4 villages, filtered by region, each with directions, call and book-a-visit buttons.
- **Tours and gallery (B11):** 4 video tours and a 9-photo gallery labelled by room, with a lightbox.
- **Compare tray (B13, B14):** holds packages and designs together, with a printable shortlist.
- **Images:** about 80 hotlinked images and videos from the reference sites, all checked to load as of 2026-12-10.
