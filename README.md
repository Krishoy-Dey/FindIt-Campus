# FindIt Campus

A simple Android app (Kotlin + XML) for reporting and recovering lost and found items on campus. Students can post what they lost or found, get automatic match suggestions, and contact the finder only after verification. Everything works offline, with data stored on the device.

Built as a BCA Android Application Development mini project at Jain University, Bangalore.

## Screenshots

| Feed | Item detail | Matches | Alerts |
|------|-------------|---------|--------|
| ![Feed](screenshots/feed.png) | ![Detail](screenshots/detail.png) | ![Matches](screenshots/matches.png) | ![Alerts](screenshots/alerts.png) |

## Features

- **Lost and Found feed** with search and filters by type, category and status
- **Report an item** with photo upload, category, color, description, location, date and contact
- **Automatic color suggestion** from the uploaded photo
- **Explainable matching engine** that scores lost and found reports on:
  - same category (40 points)
  - same color (25 points)
  - shared keywords (up to 15 points)
  - same location area (10 points)
  - close dates, within 3 days (10 points)
  - Each match is shown as Strong, Good or Possible, with the reasons behind the score.
- **Privacy-first contact details**
  - Contact is never shown in the feed or on the detail screen by default
  - Revealing it requires login
  - Finders can set a private verification question, and the answer is stored as a SHA-256 hash
  - Three wrong answers lock the person out for 5 minutes
- **Owner-only actions:** only the person who posted an item can mark it as returned
- **In-app alerts** for new reports and match suggestions
- **My Profile** with item stats and All, Active and Returned tabs
- **About** and **Contact Support** (opens an email app)

## Tech Stack

- Kotlin
- Android SDK (min SDK 24)
- XML layouts with Material Components
- SharedPreferences and JSON for local storage
- No third-party libraries and no backend

## How to Run

1. Clone the repository:
   ```
   git clone https://github.com/Krishoy-Dey/FindIt-Campus.git
   ```
2. Open the project in **Android Studio**.
3. Let Gradle sync finish.
4. Run the app on an emulator or an Android device.

## Demo Accounts

| Email | Password |
|-------|----------|
| alice@campus.edu | demopassword123 |
| bob@campus.edu | demopassword123 |

You can also register a new account from the app.

## Quick Walkthrough

1. Browse the feed and try the search and filters.
2. Log in as `alice@campus.edu`.
3. Report a **Found** item and add a verification question.
4. Log in as `bob@campus.edu`, open that item and tap **Reveal Contact**.
5. Answer the question to see the contact details.
6. Check **Alerts** for match notifications.

## Project Structure

```
app/src/main/java/com/example/campuslostfound/
├── App.kt                  # Application class, initializes storage
├── Models.kt               # User, Item, Notification, MatchResult
├── Matcher.kt              # Match scoring engine
├── Store.kt                # Local data, login, notifications, privacy rules
├── Util.kt                 # Helpers (images, dates, UI builders)
├── Nav.kt                  # Screen navigation
├── BaseActivity.kt         # Shared top bar and footer
├── MainActivity.kt         # Feed
├── LoginActivity.kt / RegisterActivity.kt
├── ReportActivity.kt       # Report lost or found item
├── DetailActivity.kt       # Item details, matches, reveal contact
├── ProfileActivity.kt
├── NotificationsActivity.kt
└── AboutActivity.kt
```

## Limitations

- Data is stored only on the device, so it is not shared between phones.
- The photo suggestion detects color only, not the type of object.
- The seeded demo items have no photos.
- Match scores suggest likely candidates and are not proof of ownership.

## Future Improvements

- Cloud sync so items are shared across devices
- Push notifications
- In-app chat between the owner and finder
- Admin or staff role for moderation
- Object recognition for photos

## Author

**Krishoy Dey**
BCA, Jain University, Bangalore
GitHub: [Krishoy-Dey](https://github.com/Krishoy-Dey)

## Acknowledgements

Thanks to my project guide for the guidance and feedback throughout this project. The matching rules were inspired by an open-source web version of a campus lost and found app.
