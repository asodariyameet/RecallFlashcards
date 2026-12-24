# RecallFlashcards

**CodeAlpha Task 1 Project** — A native Android flashcard study application built with Kotlin, Jetpack Compose, MVVM architecture, Navigation Compose, and Room Database.

---

## Project Description

RecallFlashcards (Recallify) helps learners create, organize, search, and review flashcards across multiple categories with persistent local storage. It features a clean blue-and-white Material 3 interface designed for distraction-free studying.

---

## Features

- **Home Dashboard:** Displays live total flashcard count, quick search entry, `Study All` action, top category summaries, and `+ Add Flashcard` button.
- **Categories View:** Browse all categories (`Science`, `History`, `Languages`, `General`) with live card counts.
- **Study Mode:**
  - Flip cards between **Question** and **Answer** (`Show Answer` / `Hide Answer`).
  - **Looping Previous / Next** navigation across cards in a category or `All Cards`.
  - Quick access to **Edit** and **Delete** (with confirmation dialog).
- **Add & Edit Flashcards:** Full CRUD with category selection chips and inline input validation.
- **Real-Time Search:** Instant filtering by question or answer text, sample search suggestions, live result counts, and direct jump to the selected card.
- **Persistent Local Storage:** Powered by **Room Database** with 36 pre-seeded sample flashcards created once on first launch (`Science`: 12, `History`: 10, `Languages`: 8, `General`: 6).
- **Live Status Feedback:** Shows confirmation banners when flashcards are saved or deleted.

---

## Technologies Used

- **Language:** Kotlin
- **UI Framework:** Jetpack Compose & Material 3
- **Architecture:** MVVM (`ViewModel`, `StateFlow`, Repository pattern)
- **Local Database:** Room (`room-runtime`, `room-ktx`, `room-compiler` via KSP)
- **Navigation:** Jetpack Navigation Compose
- **Build System:** Gradle Wrapper (`9.6.0`), Android Gradle Plugin (`9.5.3`), Kotlin (`2.2.10`)
- **Testing:** JUnit 4

---

## Installation Instructions

1. Clone or download this repository to your computer.
2. Open **Android Studio** (recent version supporting AGP 9.x / Kotlin 2.2+).
3. Select **File → Open** and choose the `RecallFlashcards_GitHub` project folder.
4. Wait for **Gradle Sync** to finish (Android Studio will automatically generate your local `local.properties` file).

---

## How to Run the Application

1. Connect an Android device (API 24+) via USB with **USB Debugging** enabled, or start an Android Emulator in Android Studio.
2. Click the **Run (`▶`)** button in Android Studio (or build from terminal):
   ```bash
   ./gradlew assembleDebug
   ```
3. To run unit tests:
   ```bash
   ./gradlew testDebugUnitTest
   ```
4. The debug APK will be generated at:
   ```text
   app/build/outputs/apk/debug/app-debug.apk
   ```

---

## Project Structure

```text
RecallFlashcards_GitHub/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/meet/recallify/
│       │   │   ├── MainActivity.kt
│       │   │   ├── data/local/          # Room entity, DAO, DB, seed data
│       │   │   ├── data/repository/     # FlashcardRepository
│       │   │   └── ui/
│       │   │       ├── components/      # Reusable Compose UI components
│       │   │       ├── navigation/      # RecallifyNavHost
│       │   │       ├── screens/         # Home, Categories, Search, Study, Editor
│       │   │       ├── theme/           # Blue & White color palette & typography
│       │   │       └── viewmodel/       # RecallifyViewModel
│       │   └── res/                     # Icons, drawables, values, XML rules
│       ├── test/                        # Unit tests
│       └── androidTest/                 # Instrumented tests
├── gradle/
│   ├── libs.versions.toml
│   ├── gradle-daemon-jvm.properties
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

---

## License

Developed as part of the **CodeAlpha Android Development Internship (Task 1)**.
