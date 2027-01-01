# HealthCare Tips (Android App)

A simple Android app that shows health and nutrition tips by category. Tips are loaded from Firebase Realtime Database and displayed in a scrollable card list.

## Features

- **Splash screen** with a short loading indicator before entering the app.
- **Home screen** with an image slider and two main sections:
  - Health Tips
  - Nutrition Tips
- **Health Tips categories**
  - Health Tips (general)
  - Health Tips for Men
  - Health Tips for Women
  - Healthy Heart
  - Stress Relieve
  - Seasonal Tips
- **Nutrition Tips categories**
  - General Nutrition Tips
  - Tips for Children
  - Tips for Men
  - Tips for Women
  - Tips for Healthy Hair
  - Tips for Healthy Skin
  - Weight Gain Tips
- **Firebase Realtime Database** backed content (via FirebaseUI RecyclerView adapter).
- **Offline persistence** enabled for Firebase Realtime Database.

## Tech Stack

- **Language:** Java
- **Platform:** Android (AndroidX)
- **Build:** Gradle (AGP 4.1.1, Gradle wrapper 6.5)
- **SDK:** minSdk 21, target/compileSdk 29
- **UI:** AppCompat, Material Components, ConstraintLayout, RecyclerView, CardView, ViewFlipper
- **Backend/Data:** Firebase Realtime Database, Firebase Analytics, FirebaseUI (`firebase-ui-database`)

## Project Structure (high level)

```text
app/
  src/main/
    AndroidManifest.xml
    java/com/example/healthcareandnutritionapp/
      SplashScreenAndProgressbar.java   # Launcher/splash
      MainActivity.java                 # Home screen (slider + navigation)
      HealthTips.java                   # Health category menu
      NutritionTips.java                # Nutrition category menu
      *...category activities...*       # Leaf screens that load tips from Firebase
      AdapterRecyclerView.java          # FirebaseRecyclerAdapter
      Model.java                        # Data model (POJO)
      OffLineCapabilityAdded.java       # Enables Firebase disk persistence
    res/
      layout/                           # Activity layouts + cardview.xml
      drawable/                         # Images and custom shapes
      values/                           # strings/colors/styles
```

## App Flow

1. `SplashScreenAndProgressbar` opens first (launcher).
2. After a short delay, it navigates to `MainActivity`.
3. User chooses **Health Tips** or **Nutrition Tips**.
4. User selects a category.
5. The category screen fetches and displays tip entries from Firebase Realtime Database in a RecyclerView.

## Firebase Data (Realtime Database)

The app reads data from these paths:

### Health Tips
- `Health Tips/SubClass Health Tips`
- `Health Tips/Health Tips focused for Men`
- `Health Tips/Health Tips focused for Women`
- `Health Tips/Healthy Heart Tips`
- `Health Tips/Stress Relieve`
- `Health Tips/Seasonal Health Tips`

### Nutrition Tips
- `Nutrition Tips/General Nutrition Tips`
- `Nutrition Tips/Nutrition Tips focused for Children`
- `Nutrition Tips/Nutrition Tips focused for Men`
- `Nutrition Tips/Nutrition Tips focused for Women`
- `Nutrition Tips/Healthy Hair`
- `Nutrition Tips/Healthy Skin Nutrition Tips`
- `Nutrition Tips/Tips for Gaining Weight`

> Note: The app uses a single `Model` with category-specific fields. Your Firebase records should match the field names expected by the app/model for the corresponding category.

## Setup & Run

### Prerequisites
- Android Studio (with Android SDK 29 support)
- A Firebase project configured for this Android app

### Steps
1. Clone/open the project in Android Studio.
2. Ensure `app/google-services.json` is configured for your Firebase project/package name.
3. Create the Realtime Database structure/records (see paths above).
4. Sync Gradle and run the app on an emulator or Android device (Android 5.0+).

## Notes

- This is an older Android project setup (Java, AGP 4.1.1, `jcenter()` repository, SDK 29).
- Navigation between screens is implemented with explicit `Intent`s.
- Some network-check code is present but commented out in the source.
- Default template unit/instrumentation tests are included.

## License

No license file is currently included in this repository.
