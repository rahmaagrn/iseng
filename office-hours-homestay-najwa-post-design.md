# Office Hours Design Doc: Homestay Najwa Post-Design Validation

Date: 2026-05-25
Mode: Startup
Project: Homestay Najwa Nepal Van Java landing page
Status: Draft
Supersedes: `office-hours-homestay-najwa-landing-page.md`

## Problem Statement

The page is no longer just a design exercise. The real question is whether it reduces enough doubt to create useful WhatsApp inquiries from families and hikers considering a stay near Basecamp Pendakian Gunung Sumbing via Butuh.

The landing page should not be judged by whether it looks polished. It should be judged by whether guests message with fewer basic questions and more booking-ready details: date, guest count, family/hiker context, room needs, and route/parking questions.

## Demand Evidence

Known evidence:

- The business has concrete booking facts: 4 rooms, Rp150.000 starting price, extra bed, hot water, WiFi, parking constraint, and WhatsApp booking.
- The target audiences are specific enough to write for: families visiting Nepal Van Java and hikers using the Sumbing via Butuh basecamp.
- The current page now answers the right doubts before the FAQ: price, facilities, room count, parking, location, and booking action.

Missing evidence:

- No recorded WhatsApp click count.
- No inquiry log showing whether guests ask fewer repeated questions.
- No before/after comparison against the old booking flow.
- No proof yet that families and hikers react differently to the page.

Position: the page is directionally right, but demand is still unproven until inquiry quality is tracked.

## Status Quo

Without the landing page, likely guest behavior is:

1. Visitor hears about the homestay from Google Maps, basecamp context, social sharing, or word of mouth.
2. Visitor sends a broad WhatsApp message asking basic questions.
3. Host repeats price, room count, facilities, parking, and availability manually.
4. Some potential guests drop because they cannot inspect the place clearly before messaging.

The landing page should replace repeated explanation with pre-chat clarity.

## Target User & Narrowest Wedge

Primary wedge:

- A family or hiking group already interested in Butuh / Nepal Van Java / Sumbing via Butuh, now deciding where to stay.

Narrowest useful version:

- One page that answers: location, price, capacity, facilities, parking, real photos, and WhatsApp booking.

Do not widen the product yet into a full tourism website, multi-property booking system, blog, or travel guide. That would dilute the wedge.

## Premises

1. The customer problem is uncertainty, not discovery.
2. Real photos are the biggest missing trust layer.
3. WhatsApp is the correct primary conversion channel for this business right now.
4. Parking transparency is a conversion advantage if explained early, not a weakness.
5. The next meaningful work is validation and proof, not more visual styling.

## Approaches Considered

### Approach A: Minimum Validation Loop

Summary: Keep the current page, add real photos, and manually track WhatsApp inquiries for 14 days.

Effort: S
Risk: Low

Pros:

- Fastest path to real demand evidence.
- Does not overbuild before learning.
- Works with the current WhatsApp workflow.

Cons:

- Requires manual discipline from the host.
- Does not automatically attribute every lead source.
- Still depends on photo quality.

Reuses:

- Current `index.html`
- Current WhatsApp CTA
- Current `DESIGN.md`

### Approach B: Measurement-First Landing Page

Summary: Add lightweight analytics/event tracking for WhatsApp clicks, source tags, and CTA variants before pushing traffic.

Effort: M
Risk: Medium

Pros:

- Clearer quantitative signal.
- Lets you compare CTA placement and source performance.
- Helps decide whether Google Maps, social, or basecamp traffic converts best.

Cons:

- More setup before learning.
- Tracking can become busywork if inquiries are still low volume.
- Does not solve missing photo trust by itself.

Reuses:

- Current landing page sections
- Existing WhatsApp link structure
- Existing measurement list from the first office-hours doc

### Approach C: Basecamp Field Guide Expansion

Summary: Expand the page into a more complete local stay guide: route notes, parking instructions, basecamp preparation, and family/hiker planning content.

Effort: M/L
Risk: Medium

Pros:

- Stronger SEO and usefulness for visitors planning the trip.
- Could make the page stand out from generic homestay pages.
- Fits the Basecamp Ledger design direction.

Cons:

- Easy to become a tourism content site instead of a booking page.
- More writing and maintenance.
- May distract from the core CTA if done too early.

Reuses:

- Basecamp Ledger section structure
- Route notes added in `index.html`
- Existing FAQ and parking copy

## Recommended Approach

Choose Approach A now.

Reason: the page already has enough structure. The biggest unknown is not design quality; it is whether real guests trust it enough to send better WhatsApp inquiries. Real photos plus a simple inquiry log will answer that faster than another round of styling.

Approach B becomes useful after there is enough traffic to measure. Approach C becomes useful only if visitors are already using the page and still need deeper route/basecamp context.

## Open Questions

- Which five real photos can be taken this week: exterior, bedroom, bathroom, surrounding area, parking/access?
- Does the host want families, hikers, or rombongan to be the priority during busy periods?
- Where will the page link be distributed first: Google Maps, WhatsApp status, Instagram, basecamp contacts, or direct sharing?
- Can the host reliably record each inquiry for 14 days?

## Success Criteria

For the next 14 days after sharing the page:

- At least 20 WhatsApp inquiries reference a date and guest count.
- At least 50% of inquiries include family/hiker context without the host asking first.
- Repeated basic questions about price, room count, and parking decrease.
- At least 5 inquiries say they saw the photos or location details before messaging.
- Host can name the top 2 lead sources.

If these do not happen, the page may still be too passive, the distribution channel may be weak, or the photos may not create enough trust.

## Distribution Plan

Immediate distribution:

- Add the page link to Google Maps profile if available.
- Send the page link as the first reply template in WhatsApp.
- Share in WhatsApp status before long weekends and school holidays.
- Share to any hiking/basecamp-related channels only if allowed and relevant.

No paid ads yet. Paid traffic before photo proof and inquiry tracking would be premature.

## Dependencies

- Five real photos.
- A public URL for the landing page.
- A simple inquiry log.
- Host agreement to use the landing page link before answering repetitive questions manually.

## The Assignment

Do this before changing the page again:

1. Take the five required photos in daylight.
2. Put the landing page link in front of real prospects for 14 days.
3. Log every WhatsApp inquiry with: date requested, guest count, family/hiker/rombongan, source, booked/not booked, reason if not booked.
4. After 14 days, compare what guests still ask repeatedly. Those repeated questions become the next page improvements.

## What I Noticed

The project is strongest when it stays practical. The page gets weaker when it tries to look like a tourism brochure. The sharpest positioning is: clear trusted homestay near Basecamp Sumbing via Butuh, with price, parking, facilities, and WhatsApp availability explained before the guest has to ask.

The current risk is over-polishing before proving demand. The next move is not another design pass. It is real photos and real inquiry data.
