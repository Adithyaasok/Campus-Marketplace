# CampusMarketplace

An Android peer-to-peer campus buy/sell marketplace app built in **Java** with **Material Design**, **ViewBinding**, **MVVM architecture**, and **Firebase**. Students can browse listings by category, search and sort products, save items to a wishlist, and post or manage their own listings.

---

## Features

- **Authentication & Profiles:** Email/password registration and login via Firebase Auth, plus profile editing (`LoginActivity`, `RegisterActivity`, `ProfileFragment`).
- **Browse, Filter & Search:** Category chips (`Books`, `Electronics`, `Hostel`, `Furniture`, `Sports`, `Others`), search, and price/latest sorting (`HomeFragment`, `SearchFragment`).
- **Sell & Manage Listings:** Post items with condition (`New`, `Good`, `Used`), category, and image upload, plus edit or remove active listings (`SellFragment`, `MyListingsActivity`).
- **Wishlist:** Save and manage favorite listings (`WishlistFragment`, `WishlistRepository`).
- **Light & Dark Theme Support:** Material UI with `values-night` theme configuration.

---

## Tech Stack

- **Language:** Java (Java 11 target, Android SDK 36, minSdk 24)
- **Architecture:** MVVM (`ViewModel`, `LiveData`, `Repository` pattern) + ViewBinding
- **Backend & Storage:** Firebase Auth, Cloud Firestore, Firebase Storage
- **UI Components:** AndroidX AppCompat, Material Components, ConstraintLayout

---

## Project Structure

```text
CampusMarketplace/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/adithya/campusmarketplace/
│       │   ├── activities/   # Splash, Login, Register, Main, Detail, Sell, MyListings, Profile
│       │   ├── adapters/     # RecyclerView adapters for products, categories, wishlist & listings
│       │   ├── database/     # ProductRepository & WishlistRepository
│       │   ├── firebase/     # FirebaseManager singleton
│       │   ├── fragments/    # Home, Search, Sell, Wishlist & Profile tabs
│       │   ├── models/       # User, Product, Category, Wishlist
│       │   ├── utils/        # Validation, Date, Image, Dialog & Constants helpers
│       │   └── viewmodels/   # AuthViewModel, ProductViewModel, WishlistViewModel
│       └── res/              # Layouts, animations, drawables, menus & themes
├── gradle/
└── build.gradle.kts
```

---

## Running Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/Adithyaasok/Campus-Marketplace.git
   ```
2. **Add Firebase configuration**
   - Create a Firebase project with **Authentication** (Email/Password), **Cloud Firestore**, and **Storage** enabled.
   - Download your `google-services.json` (package name: `com.adithya.campusmarketplace`) and place it in `app/google-services.json` *(excluded from Git for security)*.
3. **Open in Android Studio**, let Gradle sync, and run on an emulator or Android device (`minSdk 24`).
