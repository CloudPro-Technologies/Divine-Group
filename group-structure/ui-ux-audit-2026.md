# Group website UI/UX audit (Dec 2026)

Six group or parent homebuilder websites, checked for UI/UX patterns that **De Divine Group** should copy or avoid. De Divine Group's prime focus is Home and Land Packages. The candidate brand names are *De Everest Homes* and *De Everest Build*.

**Method:** live pages were fetched on 10 Dec 2026 with a text-extraction tool. That shows structure, copy, CTAs, alt text and image URLs, but not the rendered look. Sticky headers, motion, colour and contrast could not be checked and are marked as *inferred* where they come up.

| Site | Fetched | Pages read |
|---|---|---|
| [bellwayplc.co.uk](https://www.bellwayplc.co.uk/) | Yes | Homepage (`/our-brands` returned 404) |
| [barrattredrow.co.uk](https://www.barrattredrow.co.uk/) | Yes | Homepage and `/about-us/our-brands` |
| [nexbg.com.au](https://nexbg.com.au/) | Live: no (HTTP 403). Saved copy: yes | Homepage, from the MHTML and PDF you saved in `assets/group-references/` |
| [abngroup.com.au](https://www.abngroup.com.au/) | Yes | Homepage and `/our-companies/` |
| [home-collective.com.au](https://home-collective.com.au/) | Yes | Homepage and `/book-a-tour/` |
| [scottparkgroup.com.au](https://scottparkgroup.com.au/) | Yes | Homepage and `/companies/` |

---

## 1. Site-by-site findings

### Bellway plc (UK): investor-first group hub
- **Nav:** About, Investors (three levels deep), Responsible Business, Careers (external site), **Land** (external strategic land site), Media, Contact. No search and no header CTA.
- **Homepage order:**
  1. Split hero, "Creating communities that feel like home."
  2. "Shaping communities for 80 years".
  3. "Why invest" stats panel.
  4. Responsible business, investor centre, strategic land, careers, media centre, regulatory news.
  5. Two brand signposts: **"Visit Bellway"** and **"Visit Ashberry homes"**.
  6. Closing line: *"5-star builder. 10 years in a row."*
- **Good:**
  - Skip link and an accessibility statement.
  - Cloudflare image transforms (`format=auto`, quality 65, a lower-quality version on slow connections, focal-point gravity), which help on mobile.
  - **Land** as a top-level nav item.
  - A brand-assets section in the media gallery.
  - A short closing trust line.
- **Weak:**
  - About half the homepage serves investors and the press.
  - Buyers only find the brands at the very bottom.
  - Generic "Read more" CTAs, and the same page linked twice.
  - A typo ("been been").
  - Alt text that is just a filename ("Bee still").

### Barratt Redrow plc (UK): best brand router, investor-led homepage
- **Nav:** About us (Leadership, Awards, Case studies, **Our brands**, Foundation, History, Building safety), Sustainability, Investors, **Land**, Careers, News, Contact. Search and Share are icon buttons. Drill-down mega-menu with "Back" buttons.
- **Homepage order:**
  1. Video hero with an "OUR PURPOSE" label above the headline, "We are an exceptional UK homebuilder", and two CTAs.
  2. Purpose image.
  3. **"At a glance" stats strip:** *5 Star (17 years in a row)*, *#1 Homebuilder in FTSE 100*, *620,000 homes built since 1958*.
  4. Three signpost cards (Leadership, Sustainability, Case studies).
  5. Four investor tiles.
  6. "Explore more" list.
- **Our brands page:** a logo row, then one row per brand. Each row has an image, a **positioning line by buyer life stage** (Barratt Homes for first steps, David Wilson for growing families, Redrow's "Arts and Crafts" homes) and "FIND OUT MORE", which opens the brand site in a new window. Non-homebuilding group companies sit under a separate "Our Group companies" heading.
- **Good:**
  - The life-stage positioning on brand cards.
  - A three-number stats strip with real figures.
  - PDF links that state file size and that they open in a new window.
  - A "Back to top" link.
- **Weak:**
  - Brands are two levels deep and not on the homepage at all.
  - Logos have empty alt text, and a link has inconsistent casing.
  - A stray CMS accessible name on the footer logo.
  - A `javascript:void` copyright link.

### NEX Building Group (AU): the most designed group site of the six
The live site blocks automated fetches (HTTP 403). These findings come from the copy you saved in `assets/group-references/` (an MHTML file and a PDF printout of the full page).

- **Nav:**
  - who we are (Our Company, Our Team, Our Awards).
  - **our businesses**: a mega-menu with the intro line *"Our diverse business operations cover residential home construction, manufacturing, interior design, finance and conveyancing."* It has three groups:
    - Residential, 9 brands: Arden, AVJennings, Brighton, Complete by McDonald Jones, McDonald Jones Homes, MJH Multi, Mojo, Weeks, Wilson.
    - Manufacturing: Supaloc steel frames.
    - Other Business: MJH Group, MyChoice Conveyancing, MyChoice Home Loans, MyChoice Design Studio.
  - community, foundation, news.
  - careers (Why NEXBG, Pathways, Application, Opportunities).
  - contact.
  - All labels are lowercase.
- **Hero:** a full-bleed photo slider with **four numbered slides shown as cards in the bottom-right corner**, and a large chevron "X" brand mark over the image. Each slide has a **two-tone headline** (first line white, second teal) and its own "Learn More":
  1. *"We are future thinkers."*
  2. *"We embrace new partnerships."*
  3. *"We are building the future."*
  4. *"Together we are leaders not followers."*
- **Homepage order:**
  1. Hero slider.
  2. *"Creating for tomorrow."*: a split block with a family photo, chevron graphics, and "About Us" and "Meet The Team" links.
  3. **Brand carousel with tabs** (Residential, Manufacturing, Other Business). Each slide has a counter (*"Residential 01/09"*), the brand logo, the name in large type, one paragraph, "Read More", a large lifestyle photo, and previous/next arrows.
  4. Mission and Vision side by side on a dark teal band.
  5. "Corporate Values." banner.
  6. **Four value blocks** on a dark background with a steel-frame image (Better Together, Be Accountable, People Matter, Think Bigger). Each has an icon, the heading in teal and a short bullet list.
  7. "Sustainability." split block.
  8. Dark footer with offices, sitemap and legal links.
- **Good:**
  - A strong, consistent visual system: navy and teal, the chevron motif, two-tone headlines.
  - The tabbed brand carousel shows 14 businesses in one compact block, and its "01/09" counter tells you where you are.
  - Finance, conveyancing and design studio sit beside the builders, which shows the "one-stop" offer at group level.
  - Mission, vision and values are presented as design features, not buried text.
- **Weak:**
  - Every CTA is "Learn More" or "Read More".
  - The hero slides are all brand slogans, with nothing for buyers. There is no home or package search and no enquiry form.
  - It shows an outdated-browser banner.
  - Carousels hide 8 of the 9 residential brands at any moment.
  - The values section is very long (four screens of dark background).
  - The text contains broken apostrophe characters ("We���ve"), a character-encoding problem.

### ABN Group (WA/VIC): best tagged company cards
- **Nav:**
  - About (history, leaders, social impact, culture, where we work).
  - Our companies: a mega-menu grouped into Residential, Commercial, Finance, Parcel Property, Construction Services and Invest with us, plus Home Collective and Home Assist.
  - Careers, News, Contact.
- **Homepage order:**
  1. Text hero, *"Delivering the dream of home ownership"*, with service tags (Residential construction, Commercial construction, Home finance, Property development).
  2. CTAs **"Discover our brands"** and "Where we work".
  3. Stats strip: homes completed since 1978, homes built in 2026, people using Resolve Finance. These are likely count-up counters.
  4. Story block, *"From little things, big things grow"*.
  5. Three dated news cards.
  6. A strip of 19 brand logos.
  7. Acknowledgement of Country, then quick links.
- **Companies page:** cards grouped by purpose (Residential, Financial services, Investor support, Land development, Commercial, "Support from start to finish", Support services). Each card has an image, the name and a **"Category | State" tag** (for example *Residential construction | WA*), plus a short description.
- **Good:**
  - Category and state tags make the cards easy to scan.
  - Grouping by what each company does for the buyer.
  - Dated news shows the site is alive.
  - Acknowledgement of Country.
- **Weak:**
  - Mega-menu category labels all lead to the same page.
  - The copy says "17 companies", but the page shows 21 cards and 19 logos.
  - No house-and-land path or enquiry CTA.
  - Filename alt text, and logos with no labels.

### Home Collective (ABN Group, WA): best buyer-journey model
- **Header:** only **"Explore"** and **"Book a Tour"**, with the full menu in a drawer. The same CTA pair repeats at the bottom of the page and is probably sticky. Three skip links.
- **Homepage order:**
  1. Split hero, *"Discover our home centres in Perth & Bunbury"*, with "Book a tour".
  2. Image mosaic.
  3. **Four service cards:** Home consultants, Design professionals, **Finance specialists**, **Land experts**.
  4. **Four buyer-stage cards:** First home, Family home, Forever home, An Investment.
  5. Location cards with address, phone, hours and a booking CTA.
  6. Ideas section.
  7. Dated event card.
  8. Newsletter sign-up asking for email only.
  9. Footer.
- **Footer endorsement line:** *"We are proudly part of the ABN Group, Australia's leader in construction, property and finance…"*, with the ABN logo linking to the group.
- **Booking:** a free 30-minute guided tour. A location dropdown, then first name, last name, email, phone and message, then "Book my visit".
- **Good:**
  - One clear main action repeated everywhere.
  - Entry points by buyer stage.
  - Land and finance shown as people you can meet.
  - Real addresses, phone numbers and opening hours.
  - The endorsement footer.
- **Weak:**
  - Two different flows for the same action ("Book a guided walkthrough" vs "Book a free consult").
  - No reviews or testimonials.
  - Stale holiday hours and a "© 2024" footer.
  - Missing alt text, and an old "outdated browser" banner.

### Scott Park Group (WA, Sumitomo partner): right size for a small group
- **Nav (7 flat items):** Home, About, **Companies**, Careers, **Trades**, **Suppliers**, Contact. No header CTA.
- **Homepage order:**
  1. Image hero, *"A **leader** in residential building in Western Australia"*.
  2. Strip of 11 brand logos.
  3. Video and display-home band.
  4. "Our Focus".
  5. About (founded 2006).
  6. **Sumitomo partnership block**, the parent as a trust signal.
  7. Teasers for companies, careers, trades and suppliers.
  8. Contact band, *"We'd love to hear from you."*
- **Companies page:** one block per company with logo, **tagline as the heading** (*"Your Home, Your Choice"*, *"Move On Up"*) and "Visit website" to an external domain. It includes **Move-In Ready Collection**, **Lets Finance** and **Haynes Park Estate** (land).
- **Good:**
  - Seven top-level items suits a small group.
  - Separate routes for trades and suppliers.
  - A video band.
  - Showing the parent partnership as backing.
  - Land, finance and move-in-ready offers sit beside the builder brands.
- **Weak:**
  - No numbers anywhere.
  - Every CTA is "Learn more" or "Visit website".
  - Brand names are buried in body copy.
  - Logos have empty alt text, and one header control has no label.
  - No phone or email.

---

## 2. Cross-site patterns: what to adopt in 2026

| # | Pattern | Seen on | Use in the De Divine homepage |
|---|---|---|---|
| 1 | **Customer-first hero with the main task in it** | None of the six (all are corporate hubs); Berkeley 2026 from earlier research | House-and-land **package search in the hero**. None of these group sites has one, so it is a differentiator |
| 2 | **One main CTA, repeated and sticky** | Home Collective | "Book a consult" in the sticky header and a mobile bottom bar |
| 3 | **Entry points by buyer stage** | Home Collective; Barratt Redrow (brand positioning) | Four stage cards that pre-filter the package results |
| 4 | **Land, finance and design as people** | Home Collective, ABN, Scott Park | One-stop "Your team" cards |
| 5 | **Stats strip with real figures** | Barratt Redrow, ABN, Bellway | Three to four count-up stats (placeholder figures in the mockup) |
| 6 | **Brand cards with a positioning line and Category \| Region tag** | Barratt Redrow + ABN | "Our brands" card for De Everest Homes, plus a future card for commercial work |
| 7 | **Endorsement footer** ("proudly part of…") | Home Collective, Weeks/NEX | "De Everest Homes is proudly part of De Divine Group" |
| 8 | **Land as a top-level route** (for landowners) | Bellway, Barratt Redrow | "Have land? Partner with us" band and nav item |
| 9 | **Separate routes for trades, suppliers and careers** | Scott Park, Bellway | Footer column "Work with us" |
| 10 | **Acknowledgement of Country** | ABN, Home Collective | Footer |
| 11 | **Dated news or events** to show the site is maintained | ABN, Home Collective | Optional; the footer year is set automatically |
| 12 | **Accessibility basics:** skip link, accessibility statement, descriptive alt text | Bellway, Barratt Redrow, Home Collective | Skip link, landmarks, alt text, `:focus-visible`, `prefers-reduced-motion`, live region for result counts |
| 13 | **Performance-aware images** | Bellway (CDN transforms) | `loading="lazy"`, set aspect ratios, a fallback if an image fails |
| 14 | **Strong visual system:** two-tone headlines and one recurring brand shape | NEX (chevron "X", navy and teal) | Two-tone headlines and a repeated "peak" (mountain) shape for De Everest |
| 15 | **Tabbed brand or service showcase with a position counter** | NEX ("Residential 01/09") | Tabbed "The De Divine Group" block (Homes / Land / Finance & design) with arrows and a counter |
| 16 | **Mission, vision and values as a design feature** | NEX | A compact band: one row, four values, not four screens |

## 3. Anti-patterns to avoid

1. **An investor-led homepage that buries the buyer** (Bellway, Barratt Redrow). De Divine is not a listed company, so investor content isn't needed.
2. **Generic "Learn more" / "Read more" CTAs** (Scott Park, Bellway). Labels should say what happens next ("View package", "Book a consult").
3. **Logos without labels or alt text** (ABN, Barratt Redrow, Scott Park).
4. **Two flows for one action** (Home Collective's walkthrough vs consult).
5. **Stale dates and copy:** a "© 2024" footer, holiday hours already passed, "17 companies" next to 21 cards.
6. **Nav labels that all lead to the same page** (ABN's mega-menu).
7. **No social proof** on a high-value purchase (Home Collective, Scott Park). Add reviews.
8. **Leftover placeholder or CMS text** (PulteGroup's "Lorem ipsum" in earlier research, Barratt Redrow's stray footer accessible name).

## 4. How the mockup applies this

[`index.html`](../index.html) (project root, published with GitHub Pages) is a single file with HTML, CSS and JS. It's a **De Divine Group homepage that puts buyers first**. Sections in order:

1. Skip link, then a sticky header that shrinks on scroll, with a mobile drawer and a "Book a consult" CTA.
2. Hero with a **package search** (region, budget, bedrooms), which jumps to the filtered results.
3. Count-up stats strip.
4. **Buyer-stage cards** (First home, Growing family, Downsizer, Investor) that filter the packages.
5. **Package cards** using the Henley data model from the earlier research: estate, suburb, lot, lot size, land status, fixed price, save and compare. They filter live, and a live region announces the result count.
6. **"Your team"** one-stop cards: land, design, finance, construction.
7. **"How it works"**, four steps.
8. **Our brands:** a De Everest Homes card with a Category | Region tag, plus a "future" commercial card.
9. Reviews.
10. "Have land?" band for landowners.
11. A **short consult form** with a "Do you already own land?" qualifier.
12. Endorsement footer: licence placeholder, Acknowledgement of Country, "Work with us" links, year set automatically.

A small **"Mockup: brand name"** toggle switches every brand mention between *De Everest Homes* and *De Everest Build*, so both naming options can be compared in context.

Images link straight to the reference sites (Home Collective, Scott Park, Barratt Redrow, Bellway), so they are **placeholders only** and must be replaced before launch. If an image fails to load, a gradient shows in its place.
