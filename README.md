# 🎯 Master App — Flutter Tools & Games Collection

> An all-in-one Flutter mobile app combining everyday utility tools and casual games, wrapped in a consistent pink/blue pastel theme.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?style=flat-square&logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-green?style=flat-square)
![Material](https://img.shields.io/badge/Material-3-757575?style=flat-square&logo=material-design&logoColor=white)

---

## ✨ What's Inside

### 🔧 Tools

| Tool | Description |
|---|---|
| **Calculator** | Full expression evaluator — supports `+` `−` `×` `÷` `%` with backspace and clear |
| **AI Chat** | Conversational chat powered by **Gemini 1.5 Flash** |
| **AI Image** | Text-to-image generation via **Stable Diffusion XL** (Hugging Face) |
| **Stopwatch** | Millisecond-precision timer displayed as `HH:MM:SS:mmm` |
| **Unit Converter** | Converts across Length, Mass, Temperature, Volume, Area, and Time |

### 🎮 Games

| Game | Description |
|---|---|
| **Colour Click** | Tap the matching colour before the countdown — speed increases with each level |
| **Truth or Dare** | Random truth questions and dare challenges for groups |
| **Tic-Tac-Toe** | Classic 3×3 board with a computer opponent |

---

## 📱 Screens

```
Greeting Page  →  Home Page  →  Tools
                           ↘  Games  →  Individual game
```

- **Greeting Page** — Animated `Welcome!` typewriter text slides in, then a scale-in "Get Started" button navigates to the home screen
- **Home Page** — 2×3 grid of tool/game buttons with a live search bar that filters by name
- **Game Hub** — Dedicated page listing all three games

---

## 🚀 Getting Started

### Prerequisites

- Flutter 3.x — [Install Flutter](https://docs.flutter.dev/get-started/install)
- A physical device or emulator (Android / iOS)

### 1. Clone

```bash
git clone https://github.com/your-username/master-app.git
cd master-app
```

### 2. Add your API keys

The app uses two external AI services. Before running, replace the placeholder keys in the source:

**AI Chat** — `lib/screens/tools/ai_chat_page.dart`
```dart
final String _apiKey = 'YOUR_GEMINI_API_KEY';
```
Get a free key at [Google AI Studio](https://aistudio.google.com/app/apikey).

**AI Image** — `lib/screens/tools/ai_image_page.dart`
```dart
static const String apiToken = 'YOUR_HUGGINGFACE_TOKEN';
```
Get a free token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).

> ⚠️ **Never commit real API keys to a public repository.** Store them in a `.env` file or use `--dart-define` at build time and add the file to `.gitignore`.

### 3. Run

```bash
flutter pub get
flutter run
```

---

## 📋 Dependencies

| Package | Purpose |
|---|---|
| `google_generative_ai` | Gemini 1.5 Flash API for AI Chat |
| `http` | HTTP client for Hugging Face image generation |
| `animated_text_kit` | Typewriter animation on the greeting page |
| `math_expressions` | Expression parsing and evaluation for the calculator |

---

## 🗂️ Project Structure

```
lib/
├── main.dart                        # App entry point, MaterialApp setup
└── screens/
    ├── greeting_page.dart           # Animated splash/welcome screen
    ├── home_page.dart               # Tool grid + search bar
    ├── game_page.dart               # Game selection hub
    ├── tools/
    │   ├── calculator_page.dart     # Expression calculator
    │   ├── ai_chat_page.dart        # Gemini chat interface
    │   ├── ai_image_page.dart       # Stable Diffusion image generator
    │   ├── stop_watch.dart          # HH:MM:SS:mmm stopwatch
    │   └── unit_converter.dart      # Multi-category unit converter
    └── games/
        ├── tap_color_game_page.dart # Colour Click reflex game
        ├── tic_tac_toe.dart         # Tic-Tac-Toe vs computer
        └── truth_or_dare.dart       # Truth or Dare prompt picker
```

---

## 🎨 Theme

All screens share a consistent pastel palette:

| Role | Colour |
|---|---|
| Background | `#FDBDBD` — soft pink |
| Primary / buttons | `#00B8D4` — cyan |
| Card / input fields | `#90E0EF` — light blue |
| Text | `#3C1E48` — deep purple |
| Font | *Playwrite* (headings & timer) |

---

## 🔒 API Key Security

The current code has API keys written directly in the source. Before sharing or publishing:

1. Move keys to a `.env` file (use [`flutter_dotenv`](https://pub.dev/packages/flutter_dotenv)), or
2. Pass them at build time:
   ```bash
   flutter run --dart-define=GEMINI_KEY=your_key --dart-define=HF_TOKEN=your_token
   ```
   Then read them in Dart with:
   ```dart
   const apiKey = String.fromEnvironment('GEMINI_KEY');
   ```
3. Add `.env` to `.gitignore`.

---

## 🤝 Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/new-tool`
3. Commit: `git commit -m 'Add new tool'`
4. Push: `git push origin feature/new-tool`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
