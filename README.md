# sg-ride
# SG Ride — Starter Code (NOT production / NOT live)

> **Starter skeleton only.** This code will NOT take real bookings, real money,
> or real drivers as-is. It is a clean starting structure for a developer team
> to build the real Passenger app, Rider app, Admin panel and backend.

SG = Suman + Ganesh. Cities planned: Bangalore first, then Chennai, Mumbai, Hyderabad.
Vehicles: Bike, Scooty, Female Scooty, Auto, Car, Car XL, Parcel.

## What is inside
```
sg-ride-starter/
  apps/passenger/     Flutter passenger app structure + screens
  apps/rider/         Flutter rider (driver/business) app structure + screens
  packages/sg_core/   Shared Dart fare/commission/penalty/tip/surge logic
  backend/            Node.js API skeleton (no dependencies) + tests
  docs/               Screens list + business rules
  .env.example        Example settings only — NO real secrets
```

## Business rules already coded (see docs/BUSINESS_RULES.md)
- Fare commission: SG Ride 15%, rider 85% of normal fare.
- Night 11 PM-5 AM / crowded place / heavy traffic: +10% each, **max +20%**,
  passenger pays it, **full extra goes to driver** (no commission on extra).
- Tip while searching: Rs10-Rs500, 98% driver / 2% SG Ride.
- Intentional cancel / fake booking penalty: **Rs250** both sides
  (genuine emergency/safety/breakdown = free; cancel while searching = free).
- 10 rides in a day: cash bonus for rider only (amount = set in Admin).
- Settlement within 24 hours to rider account and SG Ride account.
- Female Scooty: only female passenger + verified female rider.
  Female passenger may instead choose a male rider on a normal ride.
- After OTP start: live location to stored family/friends WhatsApp numbers
  until ride ends, then sharing stops.
- Two-way reviews; good rating = priority / regular passengers.
- Pickup/drop: type address with suggestions OR move map pin; fare updates.
- Lower everyday passenger price, worthy rider earning (no promise of
  always-cheapest).

## Run the backend skeleton (needs Node.js 18+)
```bash
cd backend
cp ../.env.example .env   # fill your own values later, never commit .env
npm test                  # fare logic tests
npm start                 # http://localhost:4000/health
```

Example quote:
```bash
curl -X POST localhost:4000/quote -H 'Content-Type: application/json' \
  -d '{"vehicle":"auto","distanceKm":5,"night":true,"tip":50}'
```

## Run the Flutter apps (needs Flutter SDK)
```bash
cd apps/passenger && flutter pub get && flutter run
cd apps/rider     && flutter pub get && flutter run
```
Map, OTP login, payments and WhatsApp screens are placeholders with TODOs
where the real services plug in.

## Before any real launch (owner must arrange)
1. Trademark/domain check for the name (similar-sounding apps exist — check first,
   do not spend on logo/company before this).
2. Company/proprietorship, GST, current bank account.
3. Google Maps Platform API key + billing (traffic/crowd layer, Places, Routes).
4. Payment gateway account (e.g. Razorpay/Cashfree) — never store card details.
5. WhatsApp Business API provider for live-location messages.
6. SMS/OTP provider, push notifications, production database + backups.
7. Play Store developer account ($25 one-time) and Apple Developer ($99/year).
8. Driver KYC (licence, RC, insurance, ID), state transport/aggregator and
   bike-taxi rules per city, ride insurance, privacy/terms/refund policies.
9. Support team, safety process, security audit. No app is 100% hack-proof;
   use encryption, OTP login, secure server, updates and backups.
10. Test in one small area of Bangalore first, then expand city by city.

Pay any developer milestone-wise, never full advance. Keep code, store accounts,
Maps/payment accounts and domain in the owner's name only.
