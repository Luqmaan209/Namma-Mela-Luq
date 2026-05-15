# 🎭 Namma-Mela — Drama Company Digital Box-Office

> **A Cultural Pride Initiative**  
> Bringing professional management to the unorganized rural theatre sector.

Namma-Mela is a dedicated Android app for **rural Indian drama companies** (Village Mela Nataka Troupes). It is a digital box-office that solves a real problem — fans travelling 50km to discover that the front row is sold out, with no way to know tonight's cast.

---

## 1. Problem Statement

Village Melas (Fairs) have amazing "Drama Troupes" (Company Nataka) but no booking system. Audiences travel from far away and:

- Cannot reserve front-row seats in advance
- Don't know tonight's cast list
- Have no way to leave feedback for the artists

## 2. The Vision

**Namma-Mela** is a "Drama Company Digital Box-Office" with four major modules:

| Module | What it does |
|--------|--------------|
| 🎭 Tonight's Play | Digital Poster, Name, Description, Duration |
| 👥 Cast List | Photos & bio of Lead Actor, Comedian, Singer |
| 🎫 Seat Map | Live grid-based seat layout with real-time booking |
| 👏 Fan Wall | Audience applause & star ratings for the artists |

A built-in **Manager Panel** lets the troupe manager update tonight's play and reset bookings.

---

## 3. Tech Stack

| Layer | Library |
|-------|---------|
| Language | Java |
| Min SDK | 21 (Android 5.0) |
| Target SDK | 34 |
| Local DB | **Room (AndroidX)** |
| Images | **Glide 4.16** + CircleImageView |
| UI | Material Components, ConstraintLayout, CardView, ViewPager2, RecyclerView |
| Architecture | Activity + Fragments + Repository (DAO) |

---

## 4. Project Structure

```
NammaMela/
├── app/
│   ├── src/main/
│   │   ├── java/com/nammamela/app/
│   │   │   ├── SplashActivity.java
│   │   │   ├── MainActivity.java
│   │   │   ├── SeatBookingActivity.java
│   │   │   ├── ManagerActivity.java
│   │   │   ├── CastDetailActivity.java
│   │   │   ├── adapters/
│   │   │   │   ├── SeatAdapter.java
│   │   │   │   ├── CastAdapter.java
│   │   │   │   └── ApplauseAdapter.java
│   │   │   ├── database/
│   │   │   │   ├── AppDatabase.java
│   │   │   │   ├── PlayDao.java
│   │   │   │   ├── CastDao.java
│   │   │   │   ├── SeatDao.java
│   │   │   │   └── ApplauseDao.java
│   │   │   ├── models/
│   │   │   │   ├── Play.java
│   │   │   │   ├── CastMember.java
│   │   │   │   ├── Seat.java
│   │   │   │   └── Applause.java
│   │   │   ├── ui/fragments/
│   │   │   │   ├── HomeFragment.java
│   │   │   │   ├── CastFragment.java
│   │   │   │   ├── SeatsFragment.java
│   │   │   │   └── FanWallFragment.java
│   │   │   └── utils/
│   │   │       ├── DataSeeder.java
│   │   │       └── ImageHelper.java
│   │   ├── res/
│   │   │   ├── drawable/  (40+ vector icons + posters + actor images)
│   │   │   ├── layout/    (12 screen & item layouts)
│   │   │   ├── values/    (colors, strings, themes)
│   │   │   ├── menu/      (bottom navigation)
│   │   │   ├── anim/      (curtain_open, fade_in, slide_up)
│   │   │   └── xml/       (backup rules)
│   │   ├── assets/images/ (poster + actor JPGs for hi-res reference)
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
├── gradle.properties
└── gradle/wrapper/gradle-wrapper.properties
```

---

## 5. How to Run

1. **Open in Android Studio**: `File → Open` → select the `NammaMela` folder.
2. Wait for Gradle Sync to complete (it will auto-download Room, Glide, Material, CircleImageView).
3. Connect an emulator or device (API 21+).
4. Click **Run ▶** — the app installs and launches the splash screen.

> The Room database is seeded with 2 plays, 3 cast members and 64 seats (8 rows × 8 cols) on first launch.

---

## 6. Theatrical UI Design

The whole UI uses a **bold theatrical palette** matching real Indian drama posters:

- **Deep Maroon** `#7B1E1E` — like stage curtains
- **Royal Gold** `#D4A437` — for ornate borders & titles
- **Cream/Ivory** `#FFF8E7` — like vintage paper handbills
- **Ink Black** `#1A0F0F` — for high-contrast poster frames

Headers use a **curtain gradient** with a thin gold strip below them, all titles use bold letter-spaced typography with shadows — exactly the aesthetic of a Company Natakam pamphlet.

---

## 7. Success Criteria — Mapped to Code

| Requirement | Where it lives |
|-------------|----------------|
| ✅ Seat Map updates when a seat is reserved | `SeatAdapter.applyStyle()` + `SeatBookingActivity.showBookingDialog()` |
| ✅ Tonight's Play easily updatable by manager | `ManagerActivity.saveCurrentPlay()` |
| ✅ "Theatrical" and bold UI | Maroon/Gold theme + curtain headers + ornate cards |
| ✅ Room DB for persistent seat booking status | `AppDatabase` + `SeatDao.update()` |
| ✅ Glide for drama posters | `ImageHelper.loadPoster()` |
| ✅ Grid-based seat layout | `GridLayout` in `activity_seat_booking.xml` |

---

## 8. Screens

1. **Splash Screen** — animated logo with curtain-open scaling
2. **Home (Tonight's Play)** — digital poster, description, duration, venue, show-time and availability counter
3. **Cast List** — circular profile photos with role chips
4. **Cast Detail** — full bio screen for each artist
5. **Seat Map** — 64-seat grid with stage, legend and live selection
6. **Booking Confirmation Dialog** — pricing breakdown & booker name
7. **Fan Wall** — applause with star ratings & timestamps
8. **Manager Panel** — edit play details & reset all bookings

---

## 9. Impact Goals

- 🪔 **Cultural Economy** — strengthens traditional rural theatre
- 📊 **Digital Management** — formal systems for the unorganized art sector
- 🎉 **Community Entertainment** — organized arts access for rural communities

---

*Built as a final-year Android project • Java + Room + Glide • 2026*
