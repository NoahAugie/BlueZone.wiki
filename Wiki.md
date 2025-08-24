# BlueZone – Project Overview

## What BlueZone Is
BlueZone is a lightweight Android app that helps skaters and families compare Bay Area skateparks at a glance. I centered the design on real-world decisions: terrain, size, features, cleanliness, safety, and quick links—including a simple family-friendly score.

## Problem & Goal
Park information is scattered, dated, or not family-aware. My goal was a clean, filter-ready dataset and a dead-simple UI: list → detail → back.

## Platform & Stack
- Android (Kotlin), Jetpack Compose (Material 3), Navigation
- No backend (local dataset)
- Tested with emulator API 30+

## App Flow
Launch → List → Detail → Back

## Data Model
`Skatepark(name, city, address, terrain, sizeSqFt, features, cleanlinessNotes, safety, photos, mapsUrl, reviewLinks, familyScore)`

## Included Parks (dataset mirrors the app)

- **Brentwood Skate Park** — Brentwood, CA  
  Mixed street/transition; ~18,000 sq ft; plaza + quarters/banks/rails/ledges; helmets/pads; sunrise–sunset.  
  Maps: 195 Griffith Ln, Brentwood, CA 94513

- **Sunken Gardens Skate Park** — Livermore, CA  
  Mixed flow/bowls + street; ~11,000 sq ft; adjacent walking/bike paths; LARPD facility.  
  Maps: 3800 Pacific Ave, Livermore, CA 94550

- **Val Vista Inline Skate Park & Hockey Rink** — Pleasanton, CA  
  Inline/roller rink used by skaters; not a dedicated bowl park; city facility.  
  Maps: 7350 Johnson Dr, Pleasanton, CA 94588

- **Central Park Skatepark (Fremont)** — Fremont, CA  
  Multiple bowls + street plazas + snake run; ~25k–30k+ sq ft; one of the largest in the Bay.  
  Maps: Central Park Skatepark, Fremont, CA 94538

- **Tim Brauch Memorial Skatepark (Skypark)** — Scotts Valley, CA  
  Deep bowls + flow/snake + street; ~20k–22k sq ft; well-loved community park.  
  Maps: 361 Kings Village Rd, Scotts Valley, CA 95066

- **Ken Wormhoudt Skate Park (Mike Fox Park)** — Santa Cruz, CA  
  Pool bowls + full pipe + street; ~15,000 sq ft; popular coastal park.  
  Maps: 225 San Lorenzo Blvd, Santa Cruz, CA 95060

- **Town Park Skateboarding (DeFremery Park)** — Oakland, CA  
  DIY + plaza elements; community/event space; city park hours.  
  Maps: 1651 Adeline St, Oakland, CA 94607

- **Youth UpRising Skate Plaza** — Oakland, CA  
  Street plaza; ~19,000 sq ft; campus access/hours apply.  
  Maps: 8711–8751 MacArthur Blvd, Oakland, CA 94605

- **Rainbow Recreation Center Skate Area** — Oakland, CA  
  Community skate spot at a renovated rec complex; elements vary.  
  Maps: 5800 International Blvd, Oakland, CA 94621

- **Berkeley Skate Park (Terrence McCrary Jr. Memorial)** — Berkeley, CA  
  Street course + pool-style bowls; ~18,000 sq ft; city facility with programs.  
  Maps: 711 Harrison St, Berkeley, CA 94710

## Sources
Entries include links to city pages, WestCoastSkateparks, Yelp, LARPD, etc. Some square footage values vary by source; I included conservative figures.

## Versioning
See `CHANGELOG.md`. Current release: **v1.0.0**.