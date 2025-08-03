# Project Outline

## Project Description

**BlueZone** is a mobile app that helps skaters explore and evaluate skateparks around the California Bay Area. It offers information that matters both to experienced skaters and to families with young children. Users can browse a list of skateparks, view photos, check terrain types, and read short reviews.

As a father of two young daughters who are both learning to skate, I created BlueZone to support both adult skaters and parents looking for safe, welcoming parks. Whether someone is searching for bowls or just wants a clean place to skate with kids, this app aims to help.

My project blends personal experience with practical mobile development. I skate regularly with my daughters and visit parks across the Bay. BlueZone will reflect that mix of adventure and safety, offering a balanced view of each park’s features.

---

## Problem Being Addressed

Most skatepark apps are outdated, hard to use, or lack meaningful filters. They often miss the kind of detail a parent or skater needs. BlueZone addresses that gap by focusing on what people actually want to know:

- Is the park clean?
- Is it safe?
- Is it more street or transition?
- Is it good for kids?
- Are the bowls in good shape?

These are the kinds of real questions people ask. BlueZone helps answer them quickly and all in one place.

---

## Platform

- Android mobile phones
- Native Android development using Android Studio
- SDK and emulator for testing
- Designed for mobile usability with large touch targets and clear navigation

---

## Front-End and Back-End Support

### Front-End
- User interface built with standard Android XML layouts
- Uses scrollable lists, image views, and navigation buttons
- Clean layout optimized for readability outdoors

### Back-End
- No live backend for this version
- All park data stored locally in an array or JSON file
- Photos included in the build or stored in a local directory
- Ratings and reviews are pre-filled with static content

---

## Functionality

- View a scrollable list of Bay Area skateparks
- Each skatepark shows name, location, photo, and a brief summary
- Tap a park to open full details, including:
  - Terrain type (street, bowl, vert)
  - Cleanliness
  - Safety for young children
  - Structural condition
  - Family score
- Open Google Maps directions with one tap

---

## Design Summary

- **App Launch Screen**  
  Displays the BlueZone name and “BZ” logo with a simple “Enter” button

- **Main List View**  
  Scrollable cards showing each park’s name, photo, and family rating

- **Park Detail View**  
  Full breakdown of features and park condition  
  Includes a button to open the location in Google Maps

- **Data Storage**  
  Local data only — no user submissions or cloud syncing for this version