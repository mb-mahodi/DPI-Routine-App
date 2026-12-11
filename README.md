# DPI Routine — Daffodil Polytechnic Institute (DPI) 🎓📱



An official, modern Android application for **Daffodil Polytechnic Institute (DPI)** 1st Semester **Electronics Technology (ET)** students. The app provides live class tracking, class routine schedules, subject mark distributions, teacher directories, Google Sheet live synchronization, and student profile management.

---

![description](app-poto1.jpeg)

![description](app-poto2.jpeg)


---


## 🛠️ Tech Stack & Architecture

- **Language**: 100% Kotlin
- **UI Framework**: Jetpack Compose with Material Design 3 (M3)
- **Architecture**: MVVM (Model-View-ViewModel) + Clean Architecture Layering
- **State Management**: Kotlin `StateFlow`, `MutableStateFlow`, `collectAsStateWithLifecycle`
- **Concurrency**: Kotlin Coroutines
- **Networking & Data**: Google Sheet CSV Parser / OkHttp / SharedPreferences local persistence
- **Testing**: Robolectric local JVM unit testing framework

---

## 📁 Project Structure

```text
com.example/
├── data/
│   ├── datasource/
│   │   └── DefaultRoutineData.kt       # Official BTEB curriculum & routine defaults
│   ├── local/
│   │   └── RoutineDatabase.kt          # SharedPreferences & local state persistence
│   ├── model/
│   │   ├── RoutineModels.kt            # ClassSession, Subject, Teacher, Homework models
│   │   └── StudentProfile.kt           # Student ID profile data class
│   ├── parser/
│   │   └── GoogleSheetParser.kt        # Live CSV parser for Google Sheet routine sync
│   └── repository/
│       └── RoutineRepository.kt        # Centralized data repository
├── ui/
│   ├── screens/
│   │   ├── HomeScreen.kt               # Bento grid, live progress tracker & today's schedule
│   │   ├── TimetableScreen.kt          # Timeline view & 7-day rolling selector
│   │   ├── TodayScreen.kt              # Detailed today's class cards & attendance logger
│   │   ├── SubjectsScreen.kt           # BTEB 8 subjects, marks breakdown & notes
│   │   ├── TeachersScreen.kt           # Faculty directory & guide teacher card
│   │   ├── CampusSyncScreen.kt         # Google Sheet sync, maps & APK/GitHub links
│   │   └── ProfileScreen.kt            # Student ID smart card & edit dialog
│   ├── theme/
│   │   ├── Color.kt                    # M3 Pastel color palette
│   │   ├── Theme.kt                    # Custom DPI M3 Compose Theme
│   │   └── Type.kt                     # Typography definitions
│   └── RoutineViewModel.kt             # Application ViewModel & live status ticker
└── MainActivity.kt                     # Single-activity container with custom bottom navigation
```

---

## 🚀 Building & Running the Project

### Prerequisites

- **Android Studio**: Ladybug (2024.2.1) or higher
- **JDK**: Java 17 or higher
- **Compile SDK**: 34
- **Min SDK**: 24 (Android 7.0 Nougat)

### Gradle Build Commands

1. **Build Debug APK**:
   ```bash
   gradle assembleDebug
   ```

2. **Run Unit & Robolectric Tests**:
   ```bash
   gradle :app:testDebugUnitTest
   ```


---

## 📄 License & Credits

Developed for the students of **Daffodil Polytechnic Institute (DPI)** under the Bangladesh Technical Education Board (BTEB) curriculum framework.
