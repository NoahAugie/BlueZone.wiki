# BlueZone: Augason Skate Analysis – Project Outline

## Project Description
BlueZone is an Android mobile application I designed to help skaters and families explore skateparks around the Bay Area. It combines my lifelong passion for skating with my role as a father. I have been skating for 26 years, ever since I was four years old, when my dad first introduced me to it. Now I skate with my two daughters, Hazel who is five and Julia who is two, and I wanted to build something that reflects both sides of that experience.  

The app makes it easy to find parks, see what kind of terrain they offer, and understand what the experience might be like before going. Users can check details such as features, size, cleanliness, and safety notes, and also see a family friendly score that gives a good sense of whether the park is good for kids.  

---

## Problem Being Addressed
Most skatepark apps are either outdated or incomplete. They often only show a location but do not provide the type of information parents and skaters really want to know. For me, the questions always sound like this: Is the park clean? Is it safe for kids? Is it mostly street or transition? Are the bowls in good shape? Can I bring my daughters here and feel comfortable?  

BlueZone addresses these questions directly. It pulls together the features and conditions that matter in real conversations at the park. The goal was to create something practical, family focused, and useful whether you are an experienced skater looking for a specific type of terrain or a parent wanting a safe place to take your kids.  

---

## Platform
I built BlueZone as a native Android application. I used Android Studio as my development environment, Kotlin as the programming language, and Jetpack Compose for the user interface. For testing, I ran the app on the built-in Android emulator using API 30. I kept the design clean and simple so it would be easy to use outside on a bright day and while moving around.  

---

## Front-End and Back-End Support
**Front-End:**  
The front-end of the app is built entirely with Jetpack Compose. The main screens include a launch screen, a scrollable list of skateparks, and a detail screen for each park. The list uses a LazyColumn so it scrolls smoothly, and the navigation between screens is handled through NavHost. Each park card leads to a detail page where users can see all of the important information.  

**Back-End:**  
All of the data is bundled locally inside a dataset file called `SkateparkData.kt`. This file holds the park entries, each one with a name, address, terrain type, features, cleanliness notes, safety notes, photos, a Google Maps link, and review references. By keeping everything local on my machine, the app works without requiring a network connection.  

---

## Functionality
- Launch app to see the logo and “Enter” button  
- View a scrollable list of skateparks (name, photo, summary)  
- Tap a park card to open a full profile including:  
  - Terrain type  
  - Features  
  - Cleanliness notes  
  - Safety notes  
  - Family-friendly score  
  - Links to maps and reviews  
- Navigate back to the list anytime  

---

## Wireframes
When I first started building BlueZone, I drew wireframes by hand to map out the flow of the app. I have been skating for 26 years, and I knew right away what I wanted the app to focus on: getting families and skaters to the information fast. My sketches showed the launch screen with the BlueZone logo and Enter button, a scrollable list of skateparks, and a detailed page with features, cleanliness, safety, and a family-friendly score. These early drawings helped me see how everything would fit together before starting programming in Android Studio.  

After sketching those first drafts, I used JustinMind to create a digital wireframe. This gave me a clearer picture of the layout and helped refine the structure. The digital version included a search bar at the top, detailed park cards with ratings, and a bottom navigation bar for Home, Map, and Profile. I also placed the BlueZone logo at the bottom to give it a personal touch and connect it to the final app. Using JustinMind made the flow feel more professional and confirmed that the design was simple, easy to use, and focused on the details that skaters and parents want to know.  

---

## Design
My design for BlueZone is simple on purpose. I wanted something clean and easy to use because I know how frustrating cluttered apps can be when I am out at a park with my daughters.  

- **Launch Screen** – shows my BlueZone logo with an Enter button. It feels personal because I drew the BZ logo myself, inspired by my Dad’s favorite color and surfing background.  
- **Skatepark List Screen** – scrollable card list for quick scanning and fast decisions.  
- **Park Detail View (Tim Brauch Memorial, Scotts Valley)** – includes features, cleanliness, safety notes, and a family-friendly score.  
- **Park Detail View (Central Park Skatepark, Fremont)** – consistent layout across all parks to build reliability and trust.  

---

## Dataset and Skateparks
The dataset includes parks I have visited and verified through resources like West Coast Skateparks, GoSkate, Yelp, city websites, and community pages.  

**Included Skateparks:**  
- Brentwood Skate Park – Brentwood, CA  
- Sunken Gardens Skate Park – Livermore, CA  
- Val Vista Inline Skate Park & Hockey Rink – Pleasanton, CA  
- Central Park Skatepark – Fremont, CA  
- Tim Brauch Memorial Skatepark – Scotts Valley, CA  
- Ken Wormhoudt Skate Park – Santa Cruz, CA  
- Town Park Skateboarding (DeFremery Park) – Oakland, CA  
- Youth UpRising Skate Plaza – Oakland, CA  
- Rainbow Recreation Center Skate Area – Oakland, CA  
- Berkeley Skate Park (Terrence McCrary Jr. Memorial) – Berkeley, CA  

---

## Development Process
I built BlueZone over the course of several weeks. Most of the work was done offline where I could focus on building and testing in Android Studio.  

Key steps:  
- Created hand-drawn and digital wireframes  
- Built the Skatepark data class and dataset  
- Designed navigation between screens with NavHost  
- Linked parks directly to Google Maps for directions  
- Refined design for clarity and readability  
- Pushed final draft to GitHub with dataset, nav cleanup, and polished code  

---

## GitHub Resources
- [Project Wiki – full outline](https://github.com/NoahAugie/BlueZone/wiki/BlueZone-Wiki)  
- [Home & Outline Overview](https://github.com/NoahAugie/BlueZone/wiki/Home-&-BlueZone-Outline)  
- [Repository – source code & README](https://github.com/NoahAugie/BlueZone)  
- [Changelog](https://github.com/NoahAugie/BlueZone/wiki/Change-Log)  

---

## Challenges and Lessons Learned
- Learning Jetpack Compose navigation was challenging but rewarding.  
- Building a dedicated data class and dataset solved organization issues.  
- Biggest lesson: keep the app focused on what matters instead of overloading features.  

---

## Future Improvements
- Add user-submitted reviews and ratings  
- Show a live map with all skatepark locations  
- Include in-app photo galleries  
- Add filtering (terrain, safety, location)  
- Expand dataset to Southern California and beyond  

---

## Conclusion
BlueZone represents a mix of my personal life and technical skills. It is built from my own experience as a skater and as a father who wants safe, clean, and fun places to skate with my daughters. It is also a practical Android project that gave me hands-on experience with Kotlin, Jetpack Compose, navigation, and data design.  

This app fills a real need, and I plan to keep improving BlueZone beyond this class.  

---

## References
- Android Developers. (2018b). *Introducing Android Jetpack*. [YouTube](https://www.youtube.com/watch?v=LmkKFCfmnhQ)  
- Android Developers. (2025a). *Background tasks overview*. [Developer Guide](https://developer.android.com/develop/background-work/background-tasks)  
- Brentwood Parks and Recreation. (2025). *Skate Park | Brentwood, CA*. [Brentwood.gov](https://www.brentwoodca.gov/government/parks-recreation/parks-and-trails/parks/park-information/skate-park)  
- City of Berkeley. (2024). *Terrence McCrary Jr. Memorial Skate Park*. [Berkeley.gov](https://berkeleyca.gov/community-recreation/parks-recreation/facilities/skate-park)  
- City of Fremont. (n.d.). *Fremont Skate Park*. [Fremont.gov](https://www.fremont.gov/government/departments/parks-recreation/parks/skatepark)  
- City of Oakland. (2022). *DeFremery Recreation Center*. [Oakland.gov](https://www.oaklandca.gov/Community/Parks-Facilities/Recreation-Centers/DeFremery-Recreation-Center)  
- City of Pleasanton. (2025). *Val Vista Community Park*. [Pleasanton.gov](https://www.cityofpleasantonca.gov/assets/your-community/recreation/park-facility-rentals/val-vista-community-park.pdf)  
- Emery, C. (2022). *Fremont Skatepark 2025 – Stray Rocket*. [StrayRocket](https://www.strayrocket.com/fremont-skatepark)  
- GoSkate. (2025). *Skateboard Lessons*. [GoSkate.com](https://goskate.com/)  
- Livermore Parks & Rec. (2025). *Sunken Gardens Skate Park*. [LARPD.org](https://www.larpd.org/sunken-gardens-skate-park)  
- McCormick, H. (2021). *Santa Cruz County Skateparks*. [GrowingUpSC](https://growingupsc.com/santa-cruz-county-skateparks/)  
- PhotoWall. (2025). *Skateboard Trick – Wall Mural*. [PhotoWall](https://www.photowall.com/us/skateboard-trick-wallpaper)  
- Trucks and Fins. (2025). *Skatepark Directory*. [TrucksandFins.com](https://www.trucksandfins.com/)  
- uCertify. (2025). *Android Programming with Android Studio for Beginners*. uCertify, Inc.  
- West Coast Skateparks. (2025a). *Brentwood Skatepark*. [WestCoastSkateparks](https://www.westcoastskateparks.com/skateparks/brentwood-skatepark-brentwood-california)  
- West Coast Skateparks. (2025b). *West Coast Skateparks*. [WestCoastSkateparks](https://www.westcoastskateparks.com/)  
- Youth UpRising. (2025). *Youth Uprising*. [YouthUprising.org](https://www.youthuprising.org/)  