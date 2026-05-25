# Office Hours Design Doc: Homestay Najwa Nepal Van Java Landing Page

Date: 2026-05-25
Mode: Startup
Project: Homestay Najwa Nepal Van Java landing page

## Goal

Build a landing page that converts interested visitors into WhatsApp inquiries for Homestay Najwa Nepal Van Java, especially during long weekends, school holidays, holiday seasons, and busy hiking periods.

Primary CTA:

> Cek Ketersediaan Homestay via WhatsApp

WhatsApp template:

```text
Halo Homestay Najwa, saya mau cek ketersediaan homestay untuk tanggal [tanggal], jumlah tamu [jumlah], keluarga/pendaki.
```

WhatsApp number: 0813-2630-4854

## Target Customers

Primary audiences:

- Families visiting the mountain area for holiday stays.
- Hikers going to Mount Sumbing via Butuh, Nepal Van Java.

The landing page should speak to both audiences, but the unifying need is the same: a clear, trusted place to stay near the mountain/basecamp with practical details answered before they message.

## Core Insight

The customer problem is not only discovery. Visitors may already come from Google Maps, word of mouth, or the nearby basecamp. The bigger conversion problem is uncertainty:

- Is the location close to the basecamp?
- Is it suitable for families?
- Are rooms clean and comfortable?
- Is hot water available?
- Is WiFi available?
- How many people can stay?
- How much does it cost?
- How does car parking work?
- Can I book quickly through WhatsApp?

The page should be a "doubt remover" before it is a visual brochure.

## Positioning

Recommended headline:

> Homestay Najwa Nepal Van Java

Recommended subheadline:

> Penginapan keluarga dan pendaki dekat Basecamp Pendakian Gunung Sumbing via Butuh, Nepal Van Java.

Supporting copy:

> Nyaman untuk keluarga, praktis untuk pendaki. Tersedia kamar, air panas, WiFi, welcome drink dan snack, dengan booking cepat melalui WhatsApp.

## Key Facts

Location:

> Butuh, Nepal Van Java, RT.008/RW.016, Butuh, Temanggung, Kec. Kaliangkrik, Kabupaten Magelang, Jawa Tengah 56153

Nearby anchor:

> Dekat Basecamp Pendakian Gunung Sumbing via Butuh, Nepal Van Java

Facilities:

- 4 rooms available
- 1 room for 2 people
- Extra bed available
- Group stays possible, confirm details via WhatsApp
- Hot water
- WiFi
- Welcome drink and snack
- Suitable for families and hikers

Pricing:

- Starts from Rp150.000 per night
- Same price for regular days and ordinary holiday periods
- Eid/major religious holiday season: +Rp50.000

Parking:

- No car parking directly at the homestay
- Car parking available at nearby public parking
- Safe
- Flat paid rate
- Pick-up/drop-off help available from parking area to homestay

## Recommended Page Structure

### 1. Hero

Purpose: immediately tell visitors they are in the right place.

Content:

- Homestay name
- Near Basecamp Sumbing via Butuh
- For families and hikers
- Starting price
- CTA button to WhatsApp

CTA label:

> Cek Ketersediaan via WhatsApp

### 2. Trust Strip

Short proof points:

- Dekat basecamp
- Air panas
- WiFi
- Cocok keluarga & pendaki
- Mulai Rp150.000

### 3. Gallery

Must show real photos, not generic mountain imagery.

Priority photos:

- Front/exterior homestay
- Bedroom
- Bathroom
- View or surrounding area
- Basecamp/location context
- Access/path from parking if relevant

### 4. Rooms and Capacity

State clearly:

- 4 rooms available
- 2 guests per room
- Extra bed available
- For groups, ask via WhatsApp

CTA:

> Tanya Kapasitas Rombongan

### 5. Facilities

Use a practical checklist:

- Kamar nyaman
- Air panas
- WiFi
- Welcome drink & snack
- Dekat basecamp
- Bantuan info lokasi

### 6. Pricing

Keep it plain:

> Mulai Rp150.000 per malam.
> Harga sama untuk hari biasa dan long weekend biasa.
> Khusus libur Hari Raya ada kenaikan Rp50.000.

### 7. Parking and Pick-Up

This should be visible, not hidden in small text.

Suggested copy:

> Parkir mobil tersedia di area parkir umum terdekat. Area parkir aman dengan tarif flat berbayar. Jika diperlukan, kami bisa bantu antar-jemput dari area parkir ke homestay.

### 8. Location

Show:

- Full address
- Google Maps embed/link
- Nearby basecamp reference
- Note that guests can ask directions through WhatsApp

CTA:

> Minta Arah Lokasi

### 9. FAQ

Recommended FAQ:

1. Apakah dekat dengan Basecamp Gunung Sumbing via Butuh?
2. Apakah cocok untuk keluarga?
3. Berapa kapasitas kamar?
4. Apakah bisa untuk rombongan pendaki?
5. Apakah tersedia air panas?
6. Apakah ada WiFi?
7. Bagaimana parkir mobil?
8. Apakah harga naik saat liburan?
9. Bagaimana cara booking?

### 10. Final CTA

Close with urgency tied to holiday periods:

> Long weekend dan musim liburan biasanya cepat penuh. Cek ketersediaan tanggal menginap melalui WhatsApp.

CTA:

> Cek Tanggal Sekarang

## WhatsApp CTA Links

Use one consistent message across CTA buttons:

```text
Halo Homestay Najwa, saya mau cek ketersediaan homestay untuk tanggal [tanggal], jumlah tamu [jumlah], keluarga/pendaki.
```

For implementation, encode this into a `wa.me` link:

```text
https://wa.me/6281326304854?text=Halo%20Homestay%20Najwa%2C%20saya%20mau%20cek%20ketersediaan%20homestay%20untuk%20tanggal%20%5Btanggal%5D%2C%20jumlah%20tamu%20%5Bjumlah%5D%2C%20keluarga%2Fpendaki.
```

## What To Measure

Since booking data is not yet structured, use the landing page to start measuring demand:

- WhatsApp clicks
- Inquiry date
- Number of guests
- Family vs hiker
- Source: Google Maps, word of mouth, basecamp, social media
- Booked or not booked
- Reason if not booked

## Recommendation

Build approach C: a combined landing page.

The top section should convert quickly for visitors who already want to book. The lower sections should answer detailed doubts for families and hikers who need more confidence before messaging.

## Open Questions

- Exact public parking distance from homestay.
- Whether there are existing guest testimonials that can be used.
- Whether real photos are ready for bedrooms, bathroom, exterior, surroundings, and parking route.
- Whether check-in/check-out rules should be listed.
- Whether cancellation/down payment rules exist.

## The Assignment

Create a mobile-first landing page for Homestay Najwa Nepal Van Java with:

- Strong first-screen identity and WhatsApp CTA
- Real location and basecamp context
- Facility checklist
- Room capacity and pricing
- Transparent parking explanation
- FAQ
- Repeated WhatsApp CTA
- Basic demand tracking plan
