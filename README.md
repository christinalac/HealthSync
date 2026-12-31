<p align="center">
  <img src="assets/logo.png" alt="HealthSync logo" width="150">
</p>

<h1 align="center">HealthSync</h1>

<p align="center">
  <b>Fitness, nutrition, hydration and sleep in one Android app.</b><br>
  Personalized targets and suggestions from day one, so beginners don't have to juggle several apps.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="Language" src="https://img.shields.io/badge/Language-Java%2011-ED8B00?style=flat-square&logo=openjdk&logoColor=white">
  <img alt="Min SDK" src="https://img.shields.io/badge/Min%20SDK-24-blue?style=flat-square">
  <img alt="Database" src="https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img alt="Food data" src="https://img.shields.io/badge/Food%20data-Open%20Food%20Facts-F5A623?style=flat-square">
  <img alt="Exercise data" src="https://img.shields.io/badge/Exercise%20data-Free%20Exercise%20DB-D9534F?style=flat-square">
  <img alt="UI" src="https://img.shields.io/badge/UI-Material%20Design-757575?style=flat-square&logo=materialdesign&logoColor=white">
</p>

<p align="center">
  <img src="assets/demo.gif" alt="HealthSync demo: login, progress, nutrition, workout and sleep screens" width="300">
  <br>
  <sub>Walkthrough: login, Progress, Nutrition, Workout (exercise search), Sleep</sub>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#personalized-targets-and-suggestions">Personalization</a> ·
  <a href="#code-map">Code map</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#team">Team</a>
</p>

---

## About

Balancing working out and physical health is hard when the information lives in several different apps. HealthSync brings fitness, nutrition, hydration and sleep management together in one place and tailors everything to the user. During sign-up the app collects age, gender, height, weight, activity level and goal, then uses them to set daily calorie, water and sleep targets and to suggest foods and workouts that fit.

HealthSync was built as a semester-long team project for an Object-Oriented Programming course.

## Features

| Area | What it does |
|---|---|
| **Login and onboarding** | Account creation followed by a short profile: name, age, gender, height, weight, activity level and goal. Pregnancy and breastfeeding options adjust the water target. Accounts and profiles are stored locally in SQLite. |
| **Progress** (home) | Today's goals summary (calories, water, sleep), personalized food and workout suggestions, and weekly or monthly graphs of calories, water and sleep built from the user's real daily history. |
| **Nutrition** | Calorie summary with carbs, protein and fat; an animated hydration meter tracked in cups; food search powered by Open Food Facts with photos and nutrition info; a Today's Meals list with adjustable servings. |
| **Workout** | A weekly split planner (choose what to train each day), today's plan with check-off, exercise search with muscle-group filters, and per-exercise info. Exercises come from the open Free Exercise DB dataset, with a built-in list as a fallback. |
| **Sleep** | Last night's stats against the sleep goal, manual sleep entries, and a weekly schedule of bedtimes and wake-up times with optional reminders and alarms. Alarms are restored after the phone restarts. |
| **Suggestions** | A pop-up of foods and workouts picked for the user's goal and targets, opened from the Progress, Nutrition and Workout screens. Foods can be added to today's meals and workouts to today's plan in one tap. |
| **Account** | Profile summary, daily targets, and dialogs to change the name, email and password, plus log out. |

## Screenshots

<table align="center">
  <tr>
    <td align="center"><img src="assets/screenshots/login.png" width="230" alt="Login screen"><br><sub><b>Login</b></sub></td>
    <td align="center"><img src="assets/screenshots/progress.png" width="230" alt="Progress screen"><br><sub><b>Progress</b></sub></td>
    <td align="center"><img src="assets/screenshots/nutrition.png" width="230" alt="Nutrition screen"><br><sub><b>Nutrition and hydration</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/workout.png" width="230" alt="Workout planner screen"><br><sub><b>Workout planner</b></sub></td>
    <td align="center"><img src="assets/screenshots/sleep.png" width="230" alt="Sleep screen"><br><sub><b>Sleep</b></sub></td>
    <td align="center"><img src="assets/screenshots/account.png" width="230" alt="Account screen"><br><sub><b>Account</b></sub></td>
  </tr>
</table>

## Personalized targets and suggestions

### Daily targets
The formulas live in `PersonalizedCalculations.java` and use well-known equations rather than a lookup table, so every target changes as the user's profile changes.

**Daily calories** = Mifflin-St Jeor BMR × activity multiplier + goal adjustment

| Step | Detail |
|---|---|
| BMR | `10 × kg + 6.25 × cm − 5 × age` then `+5` (male) or `−161` (female) |
| Activity multiplier | Sedentary 1.2 · Lightly 1.375 · Moderately 1.55 · Very 1.725 · Extra 1.9 |
| Goal adjustment | Lose weight −400 · Gain muscle +250 · Improve endurance +300 (active day) or +200 (rest day) · otherwise 0 |

**Daily water** = `kg × 0.033 L` (minus 0.3 L for women), plus an activity adjustment (up to +1.0 L), +0.3 L for lose-weight, gain-muscle and endurance goals, +0.4 L if pregnant and +0.8 L if breastfeeding. Hydration is tracked in cups (1 L = 4 cups, so one tap logs 250 ml).

**Sleep** is suggested by age: 8–10 h (14–17), 7–9 h (18–64), 7–8 h (65+).

*Worked example* (the profile in the screenshots): a 22-year-old, 160 lb, 5'10", moderately active user with the goal "Gain Muscle" gets
BMR ≈ 1,732 → × 1.55 ≈ 2,685 → + 250 = **2,935 kcal**, and **3.04 L (about 12.2 cups)** of water.

### Suggestions
Suggestions are rule-based and use no external API. `SuggestionEngine` ranks a built-in food list for the user's goal: most protein per calorie for weight loss (skipping foods that would use up too much of a meal), most calories and protein for muscle gain, most carbs for endurance, and portions close to half a meal otherwise. Workouts are filtered to suit the goal, with the muscle group from today's weekly split shown first. Each suggestion includes a short reason for why it was picked.

## Code map

All code is in `app/src/main/java/com/example/healthsync/`.

| Area | Key classes |
|---|---|
| Login and onboarding | `SplashActivity` (login), `SignupActivity`, `SignupInformationActivity`, `DatabaseHelper` (SQLite users and profiles) |
| Targets and suggestions | `PersonalizedCalculations`, `DailyGoals`, `SuggestionEngine`, `SuggestionsBottomSheet` |
| Progress | `ProgressActivity`, `ProgressHistory` (one record per day for the graphs) |
| Nutrition | `NutritionActivity`, `NutritionViewModel`, `NutritionState`, `NutritionRepository`, `OpenFoodFactsApi`, `FoodSearchBottomSheet`, `MealsListController`, `WaterProgressBar` |
| Workout | `WorkoutActivity`, `ExerciseCatalog`, `FreeExerciseDbApi`, `ExerciseSearchBottomSheet` |
| Sleep and alarms | `SleepActivity`, `SleepStore`, `AlarmScheduler`, `AlarmService`, `AlarmReceiver`, `BootReceiver`, `NotificationHelper` |
| Account | `AccountActivity`, `AccountStore` |

## Tech stack

| Area | Technology |
|---|---|
| Language / tooling | Java 11, Android Studio, Gradle (Kotlin DSL); min SDK 24, target SDK 37 (the project was translated from Kotlin) |
| UI | Material Components, ConstraintLayout, RecyclerView, bottom sheets, a custom Canvas view, vector drawables |
| Architecture | Activity + ViewModel + LiveData + Repository (Nutrition module) |
| Local data | SQLite (`SQLiteOpenHelper`) for accounts and profiles; `SharedPreferences` with JSON for meals, sleep schedules and daily history |
| Networking | `HttpURLConnection` + `org.json`; [Open Food Facts](https://world.openfoodfacts.org) for food data and [Free Exercise DB](https://github.com/yuhonas/free-exercise-db) for exercises |
| System features | `AlarmManager` exact alarms, a foreground service for the alarm sound, notifications, a boot receiver |
| Images | Glide |

## Getting started

**Requirements:** Android Studio with JDK 11 or newer, and an emulator or device running Android 7.0 (API 24) or higher with internet access (food search and the exercise list are fetched online).

```bash
git clone https://github.com/christinalac/HealthSync.git
```

1. Open the project in Android Studio and let Gradle sync.
2. Run the `app` configuration on an emulator or a connected device.
3. Create an account. The sign-up flow collects the profile used for your targets.

Both data sources are open, so no API keys are needed. The Sleep tab uses notifications and exact alarms, so newer Android versions will ask for those permissions. Open Food Facts asks apps to identify themselves, so if you fork the project, set your contact email in the `USER_AGENT` constant in `OpenFoodFactsApi.java`.

## Team

HealthSync was built by a student team. Credits below follow the developer headers in each source file.

| Name | Contributions |
|---|---|
| **Christina LaCombe** | Team Lead, Login, sign-up and onboarding flow and the SQLite database; with Anthony Ramirez, the Sleep tab and alarms, daily progress history, suggestion engine and account storage |
| **Maximiliano Salinas** | Nutrition and hydration tab end to end: calorie summary, animated water meter, Open Food Facts food search, meal logging with servings, and connecting the personalized calorie and water goals to the user's profile |
| **Anthony Ramirez** | With Christina LaCombe: Sleep tab and alarms, daily progress history, suggestion engine and account storage |
| **Jared Baldwin** | Progress & Home screen |
| **Zoey Lira** | Workout screen with Free Exercise DB Api implementation for tracking weekly and daily workout splits |

## Roadmap

- Hash and salt the login passwords stored in SQLite. They are currently kept unhashed because security hardening was outside the scope of the course timeline; `AccountStore` already contains a salted SHA-256 approach that can be reused.
- Derive rest days from the weekly workout split, so the endurance calorie adjustment applies automatically
- Barcode scanning for packaged foods
- Group meals into breakfast, lunch and dinner
- Unit tests for `PersonalizedCalculations` and `SuggestionEngine`

## Acknowledgements

Food data comes from [Open Food Facts](https://world.openfoodfacts.org) and its contributors. The database is available under the Open Database License (ODbL) and product images under CC BY-SA. Exercise data comes from the public-domain [Free Exercise DB](https://github.com/yuhonas/free-exercise-db) (Unlicense).
