# Game Manager Application

An Android app for tracking scores and achievements across any board or card game. Define your own game types, log sessions with per-player scores, choose a difficulty and fun achievement theme, and watch your stats build up over time.

Built as a group project for **CMPT 276 — Introduction to Software Engineering** at Simon Fraser University.

---

## Screenshots

| Configuration List | Add a Configuration | Record a Game | Achievements |
|---|---|---|---|
| ![Configuration list screen](screenshots/01_config_list.png) | ![Add configuration screen](screenshots/02_add_config.png) | ![Record a game screen](screenshots/03_record_game.png) | ![Achievements screen](screenshots/04_achievements.png) |

> Screenshots are UI mockups illustrating the app's screens and flow.

---

## Features

**Game Configurations**
Create named game types (e.g. Poker, Catan, UNO) with a best expected score and worst expected score per player. These bounds are used to calculate achievement levels relative to how many players are in the game.

**Score Tracking**
Log individual player scores for each session. The app sums them into a combined total and stores the date and time automatically.

**Difficulty Modes**
Each game session can be played on Easy, Normal, or Hard difficulty. The difficulty multiplier (0.75 / 1.0 / 1.25) scales the achievement thresholds, making it harder to reach top ranks on Hard mode.

**Achievement Themes**
Choose from three themed achievement tiers — each with 10 ranked levels from top to bottom:

| Rank | Crazy Animals | Disney Characters | Marvel Heroes |
|---|---|---|---|
| 1 (Best) | Victorious Whales | Cookie Monsters | Spider-Mans |
| 2 | Glorious Giraffes | Kim Possibles | Iron Mans |
| 3 | Brave Bears | Aladdins | Captain Americas |
| ... | ... | ... | ... |
| 10 (Lowest) | Slow Snakes | Shreks | Thanos |

**Achievement Statistics**
View a breakdown of how many times each achievement level has been reached for a given game configuration — useful for tracking improvement over time.

**Game Photos**
Attach a camera photo to any game session as a memento.

**Persistent Storage**
All data is saved using `SharedPreferences` with Gson serialization, so your history survives app restarts.

---

## How It Works

1. **Create a configuration** — give your game a name, a best-case score per player, and a worst-case score per player.
2. **Record a game** — enter the number of players, each player's score, difficulty, and theme.
3. **See your achievement** — the app calculates your combined score relative to the expected range and assigns a themed achievement rank.
4. **Track your history** — browse past games and view achievement statistics per configuration.

---

## Project Structure

```
app/src/main/java/ca/cmpt276/project_7f/
├── model/
│   ├── Config.java            # Game configuration (name, best/worst score)
│   ├── ConfigManager.java     # Singleton managing all configurations
│   ├── Game.java              # Single game session with scoring and achievement logic
│   └── GameManager.java       # Singleton managing all game sessions
├── utils/
│   ├── Base64Utils.java       # Photo encoding helpers
│   ├── GsonUtils.java         # JSON serialization for persistence
│   └── SharedPreferencesUtils.java
├── ConfigurationListActivity.java   # Main screen — list of game configs
├── ConfigurationActivity.java       # Add or edit a configuration
├── GameListActivity.java            # List of recorded games for a config
├── GameActivity.java                # Record a new game session
├── AchievementsActivity.java        # View achievement tier table
├── AchievementStatisticsActivity.java  # Achievement history breakdown
├── PhotoActivity.java               # Camera integration
└── AboutActivity.java               # Team info
```

---

## Tech Stack

- **Language:** Java
- **Platform:** Android (API 31+)
- **Build:** Gradle
- **Storage:** SharedPreferences + Gson
- **Camera:** Android Camera API
- **Architecture:** Activity-based MVC with Singleton model managers

---

## Team

Built by Group 7F for CMPT 276 at Simon Fraser University:

- Arvin Bayat Manesh
- Daniel Surina
- Dongwei Han (Davis)
- Niall Shaidullin

---

## Running the App

1. Clone the repository and open in **Android Studio**.
2. Connect an Android device or start an emulator (API 31+).
3. Click **Run** — no external dependencies required.
