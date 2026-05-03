# كاشف — Kashef 🌿

**An AI-powered nature explorer app for Arabic-speaking kids.**

Kashef (كاشف, "explorer") is a gamified React Native mobile app that lets children point their phone camera at plants, insects, and animals to instantly identify them using Google Gemini AI. Every discovery earns XP, unlocks badges, and gets pinned on a map — turning outdoor exploration into an adventure.

---

## ✨ Features

### 🔍 AI Nature Scanner
Point the camera at any plant, insect, or natural element and tap the scan button. Gemini 1.5 Flash analyses the image and returns the Arabic name, a rarity rating, XP reward, and a child-friendly description — all read aloud via text-to-speech in Arabic.

### 📖 Discovery Codex
Every successful scan is saved to a personal collection (the "Codex"). Cards display the emoji, Arabic name, and XP earned, with a spring-animated entrance for each entry. An empty-state nudges kids to go outside and explore.

### 🗺️ Discovery Map
Scanned items are pinned on an interactive map centered on Tunis. Each pin shows the discovery's emoji marker with an animated pop-in. A bottom sheet lists recent discoveries with their timestamps for quick reference. Supports both a static image map (current default) and Google Maps integration.

### 🏅 Badges
A grid of achievement badges rewards milestones such as scanning 20 species, finding 3 dangerous creatures, or completing a night mission. Earned badges glow; locked ones show a hint about how to unlock them.

### ⚡ XP & Level System
A persistent XP bar at the top tracks progress toward the next scout level (default: 1000 XP per level). When a discovery is added, an animated coin flies from the screen up to the XP counter with a satisfying pop.

### 🌙 Full Arabic / RTL UI
The entire interface is in Arabic with forced RTL layout. Typography uses Cairo and Plus Jakarta Sans for clean bilingual rendering.

---

## 📁 Project Structure

```
kashef/
├── App.js                      # Root: auth gate, navigation state, XP logic
├── app.config.js               # Expo config (bundle IDs, Google Maps key)
├── assets/
│   └── map.png / map.jpg       # Static map background for the map screen
└── src/
    ├── theme.js                # Colors, fonts, spacing, rarity definitions
    ├── data.js                 # Seed data: discoveries, badges, dark map style
    ├── services/
    │   └── aiService.js        # Gemini API integration (image → JSON result)
    ├── components/
    │   ├── TopBar.js           # Scout name, XP bar, coin animation
    │   ├── BottomNav.js        # 4-tab navigator (Scan / Codex / Map / Badges)
    │   └── StoryCard.js        # Result card shown after a scan
    └── screens/
        ├── LoginScreen.js      # Entry screen
        ├── ScanScreen.js       # Camera + AI identification
        ├── CodexScreen.js      # Personal discovery collection
        ├── MapScreen.js        # Pinned discoveries on a map
        └── BadgesScreen.js     # Achievement badge grid
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | React Native 0.74 + Expo SDK 51 |
| AI Vision | Google Gemini 1.5 Flash (`@google/generative-ai`) |
| Camera | `expo-camera` |
| Text-to-speech | `expo-speech` |
| Maps | `react-native-maps` (Google Maps) |
| Fonts | Cairo, Plus Jakarta Sans (`@expo-google-fonts`) |
| Animations | React Native `Animated` API |
| Navigation | Custom state-based tab navigation |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Expo CLI (`npm install -g expo-cli`)
- A physical device or emulator (camera required for scanning)
- A Google Gemini API key

### Installation

```bash
git clone <repo-url>
cd kashef
npm install
```

### Environment Variables

Create a `.env` file in the project root (or set via Expo's EAS secrets):

```env
EXPO_PUBLIC_GEMINI_KEY=your_gemini_api_key_here
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_key_here
```

> **Note:** The Gemini key is accessed client-side via `process.env.EXPO_PUBLIC_GEMINI_KEY`. For production, consider proxying through a backend to avoid key exposure.

### Running

```bash
# Start the Expo dev server
npm start

# Run on Android
npm run android

# Run on iOS
npm run ios
```

---

## 🤖 AI Identification

The `aiService.js` module sends a base64-encoded JPEG to Gemini with an Arabic prompt asking for a structured JSON response:

```json
{
  "nameAr": "اسم بالعربية",
  "emoji": "🌵",
  "rarity": "common | rare | epic",
  "xp": 100–500,
  "descriptionAr": "وصف للأطفال",
  "audioTextAr": "رسالة صوتية"
}
```

It first tries `gemini-1.5-flash` and falls back to `gemini-pro-vision` on error. The response is cleaned of any Markdown fences before JSON parsing.

---

## 🎨 Rarity System

| Rarity | Arabic | Color |
|---|---|---|
| Common | شائع | Grey `#9a9893` |
| Uncommon | غير شائع | Sage `#7fa691` |
| Rare | نادر | Steel blue `#8b9db8` |
| Epic | ملحمي | Warm tan `#a89178` |
| Legendary | أسطوري | Gold `#c9a87f` |

---

## 🗺️ Map Configuration

The map is centered on **Tunis, Tunisia** by default (`36.8065°N, 10.1815°E`). New discoveries are plotted with a small random coordinate offset within the Tunis area. To switch from the static image map to a live Google Maps view, set `showRealMap = true` in `MapScreen.js`.

---

## 📱 Screens Overview

| Screen | Icon | Description |
|---|---|---|
| Scan | 🔍 | Live camera with animated scan line; tap to identify |
| Codex | 📖 | Grid of all past discoveries with XP totals |
| Map | 🗺️ | Pinned discovery locations on a Tunis area map |
| Badges | 🏅 | Earned and locked achievement badges |

---

## 🔮 Potential Improvements

- Persistent storage (AsyncStorage / Supabase) so discoveries survive app restarts
- User profiles and cloud sync
- Real GPS coordinates for each scan instead of random offsets
- Push notifications for daily exploration challenges
- Leaderboard for scout groups or classrooms
- Expand beyond Tunis — configurable region
- Secure the Gemini API key behind a server proxy

---

## 📄 License

Built as a hackathon project. All rights reserved to the original authors.
[FARUKxKUN](https://github.com/FARUKxKUN)
                        [Chatti Mohamed Rayen](https://github.com/rayenchatti)
                        [Bouteraa Yassine](https://github.com/yassinebouteraa)

