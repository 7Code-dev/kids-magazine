# 📚 Kids Magazine

A Flutter-based multilingual story reading application designed for children. The app provides interactive story reading, transliteration, audio narration, quizzes, story uploads, and parental monitoring. Firebase is used for authentication, cloud storage, and real-time database services.

> **My Contribution:** I implemented the **Parent Dashboard**, which enables parents to monitor their child's reading habits through reading analytics, session tracking, and activity history.

---

## ✨ Features

### 📖 Story Reading
- Read stories in multiple Indian languages
- Clean and child-friendly UI
- Story highlighting while reading
- Original and transliterated text
- Smooth navigation between stories

### 🔤 Transliteration
Supports transliteration for multiple Indian languages:
- Bengali
- Hindi
- Telugu
- Gujarati
- Marathi

Users can switch between:
- Original text
- Transliterated text
- Split-view (Original + Transliteration)

---

### 🔊 Audio Support

The application provides multiple audio options:

- Pre-recorded narration
- Google Text-to-Speech (gTTS)
- Coqui TTS

Features:
- Play / Pause
- Adjustable speech rate
- Volume control

---

### 📝 Story Upload

Registered users can:

- Upload stories
- Upload images
- Upload audio files
- Select language
- Automatically generate transliterated text

Stories are stored in Firebase and can be reviewed by the admin.

---

### 👨‍💻 Admin Module

- Story approval/rejection
- Manage uploaded stories
- User management
- Content moderation

---

### 🎯 Quiz Module

- Language quizzes
- Multiple quiz levels
- Quiz statistics
- Progress tracking
- Result pages

---

# 👨‍👩‍👧 Parent Dashboard (My Contribution)

I designed and implemented the Parent Dashboard to help parents monitor their child's reading habits.

### Features

- 📚 Total stories read
- ⏱ Total reading time
- 📈 Daily reading statistics
- 📅 Reading history
- 🔴 Live reading session tracking
- Firebase Firestore integration

The dashboard automatically records reading sessions whenever a child opens and reads a story.

---

# 🏗️ Tech Stack

## Frontend

- Flutter
- Dart

## Backend

- Firebase Authentication
- Cloud Firestore
- Firebase Storage

---

# 📦 Packages Used

- flutter
- cloud_firestore
- firebase_auth
- firebase_storage
- flutter_tts
- shared_preferences
- tutorial_coach_mark
- file_picker
- path
- http
- provider
- audioplayers

---

# 📂 Project Structure

```
lib/
│
├── admin.dart
├── admin_story.dart
├── app.dart
├── AudioGenerateScreen.dart
├── BengaliStoryPage.dart
├── chunk_transliterate.dart
├── coqui_audio_page.dart
├── custom_transliterate.dart
├── delete.dart
├── firebase_options.dart
├── forverylong.dart
├── highlighting.dart
├── home.dart
├── main.dart
├── my_uploads.dart
├── nextpage.dart
├── others.dart
├── parent_dashboard.dart        ⭐ My Contribution
├── profile_page.dart
├── progress_page.dart
├── quiz_data.dart
├── quiz_game.dart
├── quiz_language.dart
├── quiz_length.dart
├── quiz_level_page.dart
├── quiz_page.dart
├── quiz_result_page.dart
├── quiz_type.dart
├── quiz1_stats_page.dart
├── QuizStartPage.dart
├── reading_tracker.dart         ⭐ My Contribution
├── register.dart
├── select.dart
├── story.dart
├── transliterate.dart
├── tts_config.dart
├── uploadStory.dart
├── user_model.dart
├── welcome.dart
└── ...
```

---

# 🔥 Parent Dashboard

The Parent Dashboard tracks each reading session using Firestore.

Each reading session stores:

- User ID
- Story ID
- Story title
- Story language
- Reading duration
- Timestamp
- Live session status

The dashboard generates:

- Reading history
- Reading statistics
- Daily reading activity
- Total reading time
- Total stories completed

---

# 🔥 Firebase Services

The application uses:

- Firebase Authentication
- Cloud Firestore
- Firebase Storage

---

# 🚀 Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/7Code-dev/kids-magazine.git
cd kids-magazine
```

---

## 2. Install Flutter

Download Flutter SDK from:

https://docs.flutter.dev/get-started/install

After installation, verify:

```bash
flutter doctor
```

Ensure all checks pass.

---

## 3. Install Android Studio

Install Android Studio and make sure the following components are installed:

- Android SDK
- Android SDK Platform
- Android SDK Build Tools
- Android Emulator

Verify installation:

```bash
flutter doctor
```

---

## 4. Install VS Code (Optional)

Install Visual Studio Code along with:

- Flutter Extension
- Dart Extension

---

## 5. Install Git

Download Git:

https://git-scm.com/downloads

Verify:

```bash
git --version
```

---

## 6. Install Flutter Dependencies

Inside the project directory run:

```bash
flutter pub get
```

---

## 7. Configure Firebase

Create a Firebase project.

Enable:

- Authentication
- Cloud Firestore
- Firebase Storage

Generate Firebase configuration using FlutterFire CLI:

```bash
dart pub global activate flutterfire_cli
```

Configure:

```bash
flutterfire configure
```

This generates:

```
firebase_options.dart
```

Replace the existing configuration if required.

---

## 8. Run the Application

```bash
flutter run
```

---

## 9. Build APK

```bash
flutter build apk
```

---

# 📊 Parent Dashboard Workflow

```
User opens story
        │
        ▼
Reading session starts
        │
        ▼
Reading duration tracked
        │
        ▼
Firestore stores session
        │
        ▼
Parent Dashboard fetches data
        │
        ▼
Displays reading analytics
```

---

# ⭐ My Contribution

Implemented the complete **Parent Dashboard**, including:

- Reading session tracking
- Firestore integration
- Live reading sessions
- Reading analytics
- Reading history
- Daily activity tracking
- Firebase query optimization
- Firestore composite index support

---

# 📌 Future Improvements

- Reading streaks
- Achievement badges
- Weekly reports
- AI-powered reading recommendations
- Reading goals
- Offline story support
- Parent notifications
- Screen time monitoring

---

# 👨‍💻 Author

**Manikanta Mavuru**

Computer Science Undergraduate  
IIT (BHU) Varanasi

GitHub: https://github.com/7Code-dev

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add feature"
```

4. Push to your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 📄 License

This project is intended for educational and learning purposes.