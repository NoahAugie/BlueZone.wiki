# Changelog

All notable changes to this project will be documented here.

## [1.0.0] – 2025-08-24
### Added
- First functional release of **BlueZone**.
- Launch screen with branding and Enter button.
- Skateparks list (cards) with name, city, terrain.
- Park detail screen: features, cleanliness notes, safety notes, photos, review links, Google Maps link.
- Family-friendly score (0–100) displayed with a progress indicator.
- Local dataset (`SkateparkData`) containing curated Bay Area parks.

### Tech
- Kotlin, Jetpack Compose (Material 3), Navigation.
- No backend; static in-app dataset.

### Known notes
- Square footage varies by source for some parks (e.g., Fremont ~25k–30k+).
- Pleasanton entry is primarily an inline/hockey facility (kept for completeness).