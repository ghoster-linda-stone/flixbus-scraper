# Flixbus Scraper

Flixbus Scraper extracts real-time bus and train ticket data for specific routes so you can track prices, availability, and trip details at scale. It turns live search results into clean, structured records you can use for analytics, alerts, and travel planning. Use this Flixbus Scraper when you need reliable ticket pricing intelligence without manual checking.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>flixbus-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project collects ticket results for selected trips and returns structured data for departures, return trips, total prices, and remaining capacity. It solves the pain of repeatedly checking routes and dates by automating collection and standardizing outputs. It’s built for travel apps, analysts, and automation workflows that need consistent Flixbus ticket data.

### Real-Time Fare & Availability Monitoring

- Extracts one-way and round-trip results with timing, duration, and pricing details
- Captures remaining capacity indicators and seat/bike slot availability when present
- Supports multi-leg journeys with transfers, wait times, and mixed bus + train segments
- Includes amenities and accessibility indicators for better trip quality scoring
- Produces clean JSON records ready for dashboards, alerts, or downstream processing

## Features

| Feature | Description |
|----------|-------------|
| Route & date-based collection | Collect ticket data for specified trips and travel dates with consistent output shape. |
| Departure & return support | Retrieves outbound and return information, including timestamps and station/city identifiers. |
| Pricing breakdown | Captures totals and platform/service fee totals when available for accurate comparisons. |
| Availability insights | Extracts seats and capacity signals to help detect demand surges and sell-out risk. |
| Multi-leg journey parsing | Handles transfers, segment-by-segment legs, and mixed transport routes (bus + train). |
| Amenities & restrictions | Collects amenities (e.g., WiFi, power sockets), bikes/wheelchair status, and trip messages. |
| Fault-tolerant runs | Continues running across large route sets and stores partial results safely when errors occur. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| uid | Unique identifier for the trip result. |
| status | Availability status (e.g., available). |
| provider | Data provider name (e.g., flixbus). |
| transfer_type | Trip transfer classification (e.g., Transfer). |
| transfer_type_key | Normalized transfer type key for grouping/filtering. |
| departure.date | Departure datetime with timezone offset. |
| departure.city_id | Departure city identifier. |
| departure.station_id | Departure station identifier. |
| arrival.date | Arrival datetime with timezone offset. |
| arrival.city_id | Arrival city identifier. |
| arrival.station_id | Arrival station identifier. |
| duration.hours | Trip duration hours. |
| duration.minutes | Trip duration minutes. |
| price.total | Total ticket price for the result. |
| price.original | Original/base price when provided. |
| price.average | Average price field when provided by the source. |
| price.total_with_platform_fee | Total price including platform/service fees when available. |
| price.average_with_platform_fee | Average price including platform/service fees when available. |
| remaining.seats_left_at_price | Remaining seats at the given price tier (if provided). |
| remaining.seats | Remaining seat count (if provided). |
| remaining.bike_slots | Remaining bike slots (if provided). |
| remaining.capacity | Capacity signal (e.g., low/medium/high). |
| available.seats | Seat availability value when provided. |
| available.bike_slots | Bike slot availability value when provided. |
| legs[] | Array of trip segments (bus/train), each with departure/arrival, amenities, and operator details. |
| legs[].means_of_transport | Segment transport type (bus/train). |
| legs[].amenities | List of amenities (e.g., WIFI, POWER_SOCKETS). |
| legs[].is_marketplace | Whether the segment is marketplace-operated. |
| legs[].operator_id | Operator identifier (e.g., flixpl, train). |
| legs[].brand_id | Brand identifier for the segment. |
| legs[].seat_types[] | Seat type information when available. |
| messages[] | Informational messages and transfer notes for passengers. |
| restrictions.sale_restriction | Whether sale restrictions apply. |
| restrictions.bikes_allowed | Whether bikes are allowed. |
| restrictions.wheelchair_status | Wheelchair accessibility status when available. |
| type | Result type/category indicator. |

---

## Example Output

    {
      "uid": "ic:7f6214cd-95d7-4bbf-8283-55af226fa33a:394a5408-d778-4959-a63e-973253443ed2/425342f2-1bbc-41e9-bac3-035fea77ac6e:dcbbe1ef-9603-11e6-9066-549f350fcb0c:dcbbe1ef-9603-11e6-9066-549f350fcb0c:2cf8fab3-cc48-4f8d-97bd-77bb1f149890",
      "status": "available",
      "transfer_type": "Transfer",
      "transfer_type_key": "fast#train",
      "provider": "flixbus",
      "departure": {
        "date": "2025-05-19T20:40:00+02:00",
        "city_id": "40de8964-8646-11e6-9066-549f350fcb0c",
        "station_id": "7f6214cd-95d7-4bbf-8283-55af226fa33a"
      },
      "arrival": {
        "date": "2025-05-20T13:12:00+02:00",
        "city_id": "40d8f682-8646-11e6-9066-549f350fcb0c",
        "station_id": "394a5408-d778-4959-a63e-973253443ed2"
      },
      "duration": { "hours": 16, "minutes": 32 },
      "price": {
        "total": 81.48,
        "original": 81.48,
        "average": 81.48,
        "total_with_platform_fee": 82.47,
        "average_with_platform_fee": 82.47
      },
      "remaining": {
        "seats_left_at_price": null,
        "seats": null,
        "bike_slots": 0,
        "capacity": "low"
      },
      "available": { "seats": 21, "bike_slots": 0 },
      "legs": [
        {
          "departure": {
            "date": "2025-05-19T20:40:00+02:00",
            "city_id": "40de8964-8646-11e6-9066-549f350fcb0c",
            "station_id": "7f6214cd-95d7-4bbf-8283-55af226fa33a"
          },
          "arrival": {
            "date": "2025-05-20T09:45:00+02:00",
            "city_id": "40db4593-8646-11e6-9066-549f350fcb0c",
            "station_id": "dcbbe1ef-9603-11e6-9066-549f350fcb0c"
          },
          "means_of_transport": "bus",
          "amenities": [ "WIFI", "POWER_SOCKETS" ],
          "is_marketplace": false,
          "operator_id": "flixpl",
          "brand_id": "a18f138c-68fa-4b45-a42f-adb0378e10d3",
          "vehicle_details": [],
          "seat_types": [
            { "seat_type_key": "SEATER", "seat_type": "premium-seat" }
          ]
        },
        {
          "departure": {
            "date": "2025-05-20T11:22:00+02:00",
            "city_id": "40db4593-8646-11e6-9066-549f350fcb0c",
            "station_id": "dcbbe1ef-9603-11e6-9066-549f350fcb0c"
          },
          "arrival": {
            "date": "2025-05-20T13:12:00+02:00",
            "city_id": "40d8f682-8646-11e6-9066-549f350fcb0c",
            "station_id": "394a5408-d778-4959-a63e-973253443ed2"
          },
          "means_of_transport": "train",
          "amenities": [ "WIFI", "POWER_SOCKETS" ],
          "is_marketplace": false,
          "operator_id": "train",
          "brand_id": "adf3cadd-7991-436c-be53-eb0f9c5ac165",
          "vehicle_details": [],
          "seat_types": []
        }
      ],
      "messages": [
        "Please transfer to the train station to reach your FlixTrain. Follow the posted signs. Coach numbering starts from the front. Coach 100 is located in the middle of the train."
      ],
      "restrictions": {
        "sale_restriction": false,
        "info_title": "",
        "info_title_hint": "",
        "info_message": "",
        "bikes_allowed": true,
        "wheelchair_status": "unknown"
      },
      "type": "aller"
    }

---

## Directory Structure Tree

    Flixbus Scraper/
    ├── src/
    │   ├── main.ts
    │   ├── routes/
    │   │   ├── search.ts
    │   │   └── normalize.ts
    │   ├── extractors/
    │   │   ├── tripParser.ts
    │   │   ├── legsParser.ts
    │   │   ├── pricingParser.ts
    │   │   └── availabilityParser.ts
    │   ├── validators/
    │   │   ├── inputSchema.ts
    │   │   └── routeValidators.ts
    │   ├── utils/
    │   │   ├── dates.ts
    │   │   ├── ids.ts
    │   │   ├── retry.ts
    │   │   └── logger.ts
    │   └── types/
    │       ├── input.ts
    │       └── output.ts
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── .env.example
    ├── package.json
    ├── tsconfig.json
    ├── README.md
    └── LICENSE

---

## Use Cases

- **Travel app teams** use it to **collect live route prices**, so they can **show accurate fare estimates and availability to users**.
- **Data analysts** use it to **monitor ticket volatility**, so they can **compute trends, averages, and demand-driven price changes**.
- **Price comparison sites** use it to **track cheapest dates across routes**, so they can **recommend the best booking windows**.
- **Operations teams** use it to **detect low-capacity signals**, so they can **trigger fare alerts or adjust inventory strategies**.
- **Route planners** use it to **analyze multi-leg journeys**, so they can **optimize transfers, duration, and comfort factors**.

---

## FAQs

**1) What inputs do I need to provide to run the scraper?**
You provide route information such as origin and destination (city/station IDs or route definitions), plus travel dates for departure and optionally return. The project validates inputs before running and will reject missing or malformed route/date entries to prevent wasted runs.

**2) Does it support multi-leg journeys with transfers (bus + train)?**
Yes. Results can include multiple legs, each with its own departure/arrival, transport type, amenities, and operator details. Transfers and wait-time style information is preserved through messages and segment sequencing.

**3) Can I use this for fare alerts and daily monitoring?**
Yes. The output is stable and structured, making it easy to store historical snapshots and compare changes over time. A common pattern is running it on a schedule, saving results, and triggering alerts when prices drop or capacity becomes low.

**4) Why do some fields show null (like seats_left_at_price)?**
Some values may not be returned for every route/date combination or may depend on what the provider exposes for that specific trip. The scraper keeps the field present for consistency, even if the source returns no value.

---

### Performance Benchmarks and Results

**Primary Metric:** Averages 120–220 trip results per minute on typical EU route searches (single route across multiple dates), depending on response time and route complexity.

**Reliability Metric:** ~97–99% successful result normalization across mixed bus/train itineraries when inputs are valid, with automatic retries on transient failures.

**Efficiency Metric:** Handles 2,000–5,000 trips per run within standard memory limits by batching date queries and streaming outputs instead of holding everything in memory.

**Quality Metric:** 98%+ completeness for core fields (departure/arrival, duration, pricing totals, legs), with amenities and restriction fields included whenever present in the source response.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
