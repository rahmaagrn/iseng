# Design System: Homestay Najwa Nepal Van Java

Created: 2026-05-25
Source context: `/office-hours` for Homestay Najwa Nepal Van Java landing page
Project type: Mobile-first conversion landing page

## Product Positioning

Homestay Najwa Nepal Van Java is a practical mountain homestay for two high-intent audiences:

- Families visiting Butuh, Nepal Van Java for a mountain holiday.
- Hikers staying near Basecamp Pendakian Gunung Sumbing via Butuh.

The page must make visitors feel: this place is real, close to the basecamp, comfortable enough for family, practical enough for hikers, and easy to book through WhatsApp.

The design should remove doubt before it tries to impress.

## Memorable Impression

Visitors should remember:

> "This is the clear, trusted homestay near Basecamp Sumbing via Butuh. I know the price, facilities, parking situation, and how to check availability."

## Design Principles

1. Trust before decoration
   - Show real facts early: location, basecamp proximity, price, capacity, WhatsApp.
   - Avoid vague tourism copy.

2. Real photos carry the page
   - Use actual photos of rooms, bathroom, exterior, view, and access.
   - Do not use generic mountain stock images as the primary proof.

3. Mobile first, thumb first
   - Most visitors will come from Google Maps, WhatsApp, or social sharing.
   - Primary CTA must be visible early and repeated after key decision sections.

4. Transparent constraints build trust
   - Parking is not directly at the homestay. Explain the public parking and pick-up help clearly.
   - Do not hide constraints in small text.

5. Two audiences, one booking action
   - Families and hikers need different reassurance, but both should end at "Cek ketersediaan via WhatsApp."

## Visual Direction

Name: Mountain Trust, Warm Local

The visual system should feel:

- Clean but not corporate
- Warm but not rustic-dark
- Local but not crowded
- Practical but still inviting
- Natural, with enough contrast for quick mobile reading

Avoid:

- Purple/blue AI gradients
- Luxury resort gloss that overpromises
- Beige-only travel brochure styling
- Dark mountain hero images with unreadable text
- Decorative cards nested inside other cards
- Generic icon-heavy feature grids without real proof

## Design Consultation Direction

Current primary direction: keep **Mountain Trust, Warm Local**, but make it more documentary and proof-led.

Reason:

- The page is not selling a fantasy resort. It is removing practical doubt before a WhatsApp inquiry.
- The strongest design move is not more decoration. It is showing real place evidence clearly: exterior, room, bathroom, parking/access, and basecamp context.
- The audience needs fast confidence on mobile. Every visual choice should help someone decide whether to chat, not admire the page.

Safe choices, because visitors expect them:

- Clear WhatsApp CTA in the header, hero, and final section.
- Price, room count, facilities, parking, and location visible before long FAQ content.
- Natural green palette tied to mountain context.
- One-page landing structure with anchor navigation.

Risks worth taking:

- Use real documentary photos as the strongest visual layer, even if they are not perfectly polished. The gain is trust. The cost is less "premium" visual control.
- Keep the copy plain and factual instead of tourism-brochure language. The gain is credibility. The cost is less emotional flourish.
- Make the parking constraint visibly prominent. The gain is fewer disappointed guests and cleaner WhatsApp chats. The cost is exposing friction early.

### Fresh Alternative Direction

Name: Basecamp Ledger

This is the fresh direction if the current page needs a sharper, more distinctive face.

Mood:

- Practical
- Field-note-like
- Traveler logbook
- Local and grounded
- Slightly editorial, not rustic

Concept:

Treat the page like a clear mountain stay field guide. The design uses numbered facts, map-like dividers, route notes, and real photos with short captions. It should feel like the host is giving direct, useful information before the guest asks.

What changes from Mountain Trust:

- More structured fact blocks: "01 Lokasi", "02 Kamar", "03 Harga", "04 Parkir".
- More map/route visual language: thin lines, coordinates, distance/context callouts.
- Slightly more compact spacing on desktop so facts feel dense and useful.
- Captions under every real photo explaining what the guest is seeing.
- Typography can stay Fraunces + Inter, or move to Fraunces + Source Sans 3 for a warmer editorial body voice.

What should not change:

- WhatsApp remains the single conversion action.
- Real photos remain mandatory.
- Parking remains visible.
- No generic icon-heavy feature grid.

Use this alternative only if the page starts to feel too generic after real photos are added.

## Color System

Use a balanced natural palette. Green is the anchor, but the page should not become one-note green.

### Core Colors

- Pine: `#245246`
  - Primary brand color.
  - Use for headings, primary dark sections, and trusted badges.

- Valley: `#3F7D5A`
  - Secondary green for active states, section accents, and small highlights.

- Mist: `#F4F7F2`
  - Main page background.
  - Keeps the page bright and clean.

- Cloud: `#FFFFFF`
  - Surface background for room, FAQ, pricing, and facility blocks.

- Charcoal: `#202624`
  - Main text color.
  - Warmer than black, still highly readable.

- Stone: `#6C746F`
  - Secondary text and metadata.

- Sunrise: `#E6A93C`
  - Warm accent for price, availability prompts, and small attention moments.
  - Use sparingly.

- Sky: `#DDECF0`
  - Soft supporting color for location/map sections.

- Clay: `#B96345`
  - Warning/constraint accent, especially parking notes or holiday price notes.
  - Use sparingly and never as the dominant color.

### Semantic Colors

- Success/available: `#2F855A`
- Notice/info: `#2B6CB0`
- Warning: `#B7791F`
- Error/unavailable: `#C53030`

### Color Usage

- Primary CTA background: Pine `#245246`
- Primary CTA text: Cloud `#FFFFFF`
- WhatsApp CTA variation: `#1FAF61` only when the WhatsApp identity needs to be explicit.
- Price highlight: Sunrise `#E6A93C` on light background or Cloud text on Pine background.
- Parking note: Cloud surface with Clay left border.

## Typography

Use typography that feels editorial enough for travel, but simple enough for a local business page.

### Preferred Fonts

- Display: `Fraunces`
  - Use for hero headline and major section titles.
  - Rationale: warm, memorable, hospitality-friendly, not generic SaaS.

- Body/UI: `Inter`
  - Use for paragraphs, buttons, details, FAQ, and forms.
  - Rationale: highly readable on mobile and works well with Indonesian copy.

### Fallbacks

```css
--font-display: "Fraunces", Georgia, serif;
--font-body: "Inter", Arial, sans-serif;
```

### Type Scale

- Hero title: 42-56px desktop, 34-40px mobile
- Section title: 28-36px desktop, 24-30px mobile
- Card title: 18-22px
- Body: 16-18px
- Small detail: 14-15px
- Button: 15-16px, medium or semibold

Letter spacing should be `0`.

Do not scale font size with viewport width.

## Layout System

### Page Shape

Use a single-page landing page with clear bands:

1. Hero
2. Trust strip
3. Gallery
4. Families and hikers split section
5. Rooms and capacity
6. Facilities
7. Price
8. Parking and pick-up
9. Location
10. FAQ
11. Final WhatsApp CTA

### Width

- Max content width: 1120px
- Text-heavy sections: 720-820px
- Mobile side padding: 20px
- Desktop section padding: 72-96px vertical
- Mobile section padding: 48-64px vertical

### Grid

- Hero: full-width image-backed or image-led section with readable overlay treatment.
- Gallery: responsive grid with one large image and supporting smaller images.
- Facility list: dense but scannable, 2 columns desktop, 1 column mobile.
- Family/hiker segment: two side-by-side sections desktop, stacked mobile.

### Cards

Cards are allowed for:

- Room/capacity summary
- FAQ items
- Segment-specific reassurance blocks
- Pricing block

Card radius: 8px maximum.

Do not put UI cards inside other cards.

## Components

### Primary Button

Label examples:

- Cek Ketersediaan via WhatsApp
- Tanya Kapasitas Rombongan
- Minta Arah Lokasi

Style:

- Solid Pine background
- Cloud text
- 8px radius
- 48px minimum height
- Include WhatsApp or message icon when available

Hover/focus:

- Slightly darker Pine `#1D4037`
- Visible focus ring `#E6A93C`

### Sticky Mobile CTA

Use a bottom sticky CTA on mobile after the first viewport.

Content:

- Button: "Cek Ketersediaan"
- Optional secondary text: "Mulai Rp150.000"

Keep it compact. It must not cover important text.

### Trust Strip

Use short factual chips:

- Dekat Basecamp
- Air Panas
- WiFi
- Cocok Keluarga
- Mulai Rp150.000

Chips should be quiet and functional, not decorative pills with oversized styling.

### Pricing Block

Must state:

- Mulai Rp150.000 per malam
- Harga sama untuk hari biasa dan long weekend biasa
- Libur Hari Raya: +Rp50.000

Avoid hiding holiday pricing.

### Parking Note

Use a visible callout:

> Parkir mobil tersedia di area parkir umum terdekat. Area parkir aman dengan tarif flat berbayar. Jika diperlukan, kami bisa bantu antar-jemput dari area parkir ke homestay.

Visual treatment:

- Light Cloud or Mist background
- Clay left border
- Small location/parking icon
- Not red error styling

### FAQ

Use accordion or stacked details.

Questions:

1. Apakah dekat dengan Basecamp Gunung Sumbing via Butuh?
2. Apakah cocok untuk keluarga?
3. Berapa kapasitas kamar?
4. Apakah bisa untuk rombongan pendaki?
5. Apakah tersedia air panas?
6. Apakah ada WiFi?
7. Bagaimana parkir mobil?
8. Apakah harga naik saat liburan?
9. Bagaimana cara booking?

## Imagery

Required image types:

- Exterior/front of Homestay Najwa
- Bedroom
- Bathroom
- View or surrounding mountain village
- Nearby basecamp/context
- Parking/access route if useful

Image treatment:

- Natural color, no heavy filters
- Bright enough to inspect details
- Avoid dark overlays except in hero, and only if text remains readable
- Prefer real documentary photos over staged lifestyle images

Hero image should immediately signal place. The first viewport must show either:

- Homestay exterior with mountain/village context, or
- A strong local mountain view with the homestay/basecamp context made explicit in text

### Photo Proof Rules

The gallery is a trust section, not a decoration section.

Each photo should answer one practical question:

- Exterior: "Is this place real and easy to recognize?"
- Bedroom: "Can my family or group sleep here comfortably?"
- Bathroom/hot water: "Is the facility clean enough?"
- Surrounding village/view: "What kind of area am I staying in?"
- Parking/access/basecamp context: "How do I arrive and how close is it to my plan?"

Every photo must have a short caption. Captions should state facts, not mood.

Good captions:

- "Tampak depan homestay dari akses utama."
- "Kamar tamu untuk 2 orang, bisa tambah extra bed."
- "Area parkir umum terdekat, bisa dibantu antar-jemput."

Avoid captions like:

- "Nikmati suasana yang tak terlupakan."
- "Pemandangan indah yang memanjakan mata."
- "Tempat sempurna untuk semua momen."

## Copy Voice

Voice:

- Clear
- Honest
- Helpful
- Local
- Direct

Avoid:

- "Hidden paradise" cliches
- Overpromising luxury
- Empty adjectives like premium, exclusive, unforgettable unless backed by proof

Good copy:

> Penginapan keluarga dan pendaki dekat Basecamp Pendakian Gunung Sumbing via Butuh.

> Mulai Rp150.000 per malam. Harga sama untuk hari biasa dan long weekend biasa.

> Parkir mobil tersedia di parkiran umum terdekat. Kami bisa bantu antar-jemput ke homestay.

## Motion

Use minimal motion:

- Button hover lift: 1-2px
- FAQ accordion open/close: 160-220ms
- Image reveal on scroll only if it does not hurt performance

No parallax. No autoplay carousel as the main proof.

If using the Basecamp Ledger alternative, motion can include a subtle section reveal or route-line draw, but only if it stays under 400ms and does not delay reading.

## Accessibility

- Text contrast must meet WCAG AA.
- CTA buttons must be reachable by keyboard.
- Image alt text must describe real content.
- Do not rely on color alone for pricing notes or parking constraints.
- Tap targets minimum 44px.
- Sticky CTA must not block FAQ or footer content.

## Responsive Rules

Mobile:

- One-column layout
- CTA visible early
- Gallery scroll or stacked grid
- Price and parking blocks appear before long FAQ

Tablet:

- Two-column layout for audience segments and facility groups

Desktop:

- Wider hero composition
- Gallery can use asymmetric editorial grid
- Keep copy line lengths controlled

## Implementation Notes

The first implementation can be static HTML/CSS/JS. Avoid a heavy framework unless future needs require it.

WhatsApp URL:

```text
https://wa.me/6281326304854?text=Halo%20Homestay%20Najwa%2C%20saya%20mau%20cek%20ketersediaan%20homestay%20untuk%20tanggal%20%5Btanggal%5D%2C%20jumlah%20tamu%20%5Bjumlah%5D%2C%20keluarga%2Fpendaki.
```

Measure manually at first:

- Count WhatsApp inquiries
- Ask source: Google Maps, basecamp, word of mouth, social media
- Record date requested, guest count, family/hiker, booked/not booked

## Design Checklist Before Shipping

- Real photos are visible before the FAQ.
- Every gallery photo has a factual caption.
- Price is shown before the final CTA.
- Parking limitation is explained clearly.
- WhatsApp CTA works on mobile.
- The page answers family and hiker concerns.
- Hero does not look like generic travel stock.
- Text fits on small screens.
- No section uses vague filler copy.
- Page can be understood in under 10 seconds.

## Changelog

| Date | Change | Notes |
|------|--------|-------|
| 2026-05-25 | Initial design system created | Based on office-hours and design-consultation for Homestay Najwa Nepal Van Java |
| 2026-05-25 | Design consultation update | Kept Mountain Trust as the primary direction, added Basecamp Ledger as a fresh alternative, and tightened photo proof rules |
