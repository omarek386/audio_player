<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=220&section=header&text=Audio%20Player&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=Flutter%20Audio%20Player%20with%20Lottie%20Animations%20%26%20Responsive%20UI&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="Audio Player Header Banner" />

<br />

<!-- Tech Stack Badges -->
<p>
  <a href="https://flutter.dev/">
    <img src="https://img.shields.io/badge/Flutter-Material%203-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A" alt="Flutter Material 3" />
  </a>
  <a href="https://dart.dev/">
    <img src="https://img.shields.io/badge/Dart-%5E3.6.0-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A" alt="Dart ^3.6.0" />
  </a>
  <a href="https://pub.dev/packages/audioplayers">
    <img src="https://img.shields.io/badge/audioplayers-%5E6.1.0-396685?style=for-the-badge&labelColor=21384A" alt="audioplayers ^6.1.0" />
  </a>
  <a href="https://pub.dev/packages/lottie">
    <img src="https://img.shields.io/badge/lottie-%5E3.3.0-79ADAD?style=for-the-badge&labelColor=21384A" alt="lottie ^3.3.0" />
  </a>
  <a href="https://pub.dev/packages/flutter_screenutil">
    <img src="https://img.shields.io/badge/flutter__screenutil-%5E5.9.3-79ADAD?style=for-the-badge&labelColor=21384A" alt="flutter_screenutil ^5.9.3" />
  </a>
</p>

<!-- Quick Navigation -->
<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#author">Author</a>
</p>

</div>

---

## Overview

**Audio Player** is a dark-themed Flutter audio player application built with Material 3, [`audioplayers`](https://pub.dev/packages/audioplayers), [`lottie`](https://pub.dev/packages/lottie), and [`flutter_screenutil`](https://pub.dev/packages/flutter_screenutil).

It comes with **7 bundled audio tracks** (`.mp3` and `.m4a`) stored as local app assets and paired with remote cover artwork. Users can browse the track catalog from the home screen, control playback from a floating bottom control bar, or open a bottom-sheet player screen with animated Lottie visuals and an interactive seek bar.

---

## Features

- **Dark Material 3 Interface** — Built on a pure black scaffold (`Colors.black`) with `useMaterial3: true`, a rounded dark track drawer (`Colors.grey[800]`), and a rounded black bottom sheet for the active player.
- **Bundled Track Catalog** — Includes 7 local audio assets (`assets/audios/`) modeled with `Music` (`title`, `artist`, `cover`, `path`):
  - *Wala Youm* — Amr Diab (`.mp3`)
  - *Atr El Hya* — Ahmed Mekky (`.m4a`)
  - *Ahkelak* — Mohamed Fouad (`.m4a`)
  - *Ana Baree2* — Al A5rass (`.m4a`)
  - *Basra7 watoh* — CairoKee (`.m4a`)
  - *El Sabr Gamel* — Maha Ftouni (`.m4a`)
  - *Etnasyt* — Moslem (`.m4a`)
- **Home Screen & Track List** — Displays a dynamic `AppBar` title (`Playing: <track>` while active, `Home Screen` otherwise), a playback-synced astronaut Lottie animation (`astro.json`), and a scrollable track list (`BouncingScrollPhysics`) with cover thumbnails and a live playing indicator (`playing.json`) on the selected track.
- **Bottom-Sheet Music Player** — Tapping any track starts playback (if not already selected) and opens `MusicScreen` inside a bottom sheet featuring circular cover art layered over a playback-synced Lottie animation (`lottieMusic.json`).
- **Playback Controls** — Available on both the home screen floating bar (`ControlUnit`) and the player sheet (`ControlUnitOfMusicScreen` / `PlayPauseButton`):
  - **Tap** Play/Pause button to toggle playback
  - **Long-press** Play/Pause button to stop playback
  - **Skip Previous / Skip Next** buttons to move between tracks
- **Live Seek Slider & Time Display** — `SliderAndTimeRow` tracks `onPositionChanged` and `onDurationChanged` streams from `AudioPlayer`, formats elapsed and total time (`mm:ss`), and supports seeking to any second via `audioPlayer.seek(...)`.
- **Responsive Layout Scaling** — Configured via `ScreenUtilInit` (`375 × 812` base design size) alongside a `MediaQueryExt` `BuildContext` extension for screen dimensions.

---

## Screenshots

<div align="center">

<table>
  <tr>
    <th align="center">Home Screen</th>
    <th align="center">Music Player Sheet</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/6ef0bee2-1e1e-4c67-9205-5beea7231fac" width="300" alt="Home Screen" />
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0feb5e37-dcea-486f-b04a-535df5d05b1a" width="300" alt="Music Player Screen" />
    </td>
  </tr>
</table>

</div>

---

## Tech Stack

| Category | Package / Tool | Version | Role in Repo |
| :--- | :--- | :---: | :--- |
| **Framework** | [Flutter](https://flutter.dev/) | Material 3 | Cross-platform UI framework (`android`, `ios`, `web`, `macos`, `linux`, `windows` runners included) |
| **Language** | [Dart](https://dart.dev/) | `^3.6.0` | Application language (`pubspec.yaml` SDK constraint) |
| **Audio Engine** | [`audioplayers`](https://pub.dev/packages/audioplayers) | `^6.1.0` | Local `AssetSource` playback, state, position, duration, and completion streams |
| **Animations** | [`lottie`](https://pub.dev/packages/lottie) | `^3.3.0` | Playback-synced JSON animations (`astro.json`, `lottieMusic.json`, `playing.json`) |
| **Responsive UI** | [`flutter_screenutil`](https://pub.dev/packages/flutter_screenutil) | `^5.9.3` | Responsive width, height, radius, and font scaling (`375 × 812` design base) |
| **Icons** | [`cupertino_icons`](https://pub.dev/packages/cupertino_icons) | `^1.0.8` | Cupertino icon set alongside Material Icons |
| **Linting** | [`flutter_lints`](https://pub.dev/packages/flutter_lints) | `^5.0.0` | Static analysis ruleset configured in `analysis_options.yaml` |

---

## Project Structure

```text
audio_player/
├── assets/
│   ├── audios/                                        # 7 bundled audio files (.mp3, .m4a)
│   └── lottie/                                        # Lottie JSON animations (astro, lottieMusic, playing)
├── lib/
│   ├── constants/
│   │   ├── animations.dart                            # Lottie asset path constants
│   │   ├── audio.dart                                 # Bundled audio asset paths
│   │   ├── images.dart                                # Remote cover art URLs
│   │   └── musics.dart                                # Predefined list of 7 Music tracks
│   ├── extantions/
│   │   └── media_quiry.dart                           # BuildContext screen height/width helpers
│   ├── models/
│   │   └── music.dart                                 # Music model (title, artist, cover, path)
│   ├── presentation/
│   │   ├── screens/
│   │   │   ├── home_screen.dart                       # Main screen, AudioPlayer state, Lottie header & track list
│   │   │   └── music_screen.dart                      # Bottom-sheet player layout
│   │   └── widgets/
│   │       ├── home/
│   │       │   ├── control_unit.dart                  # Floating playback bar on HomeScreen
│   │       │   ├── inti_audio.dart                    # AudioPlayer stream listeners (duration, position, state, complete)
│   │       │   └── list_of_music.dart                 # Scrollable ListView of tracks & active indicator
│   │       └── music/
│   │           ├── control_unit_of_music_screen.dart  # Previous, Play/Pause, Next controls in player sheet
│   │           ├── play_pause_button.dart             # Tap to play/pause, long-press to stop
│   │           ├── poster_widget.dart                 # Circular network cover art over Lottie animation
│   │           └── slider_and_time_row.dart           # Interactive seek slider & mm:ss time labels
│   └── main.dart                                      # Entry point, ScreenUtilInit & MaterialApp dark theme
├── android/ | ios/ | web/ | macos/ | linux/ | windows/ # Flutter platform configurations
├── test/
│   └── widget_test.dart                               # Default Flutter widget test scaffold
├── analysis_options.yaml                              # Dart analyzer & flutter_lints configuration
└── pubspec.yaml                                       # Dependencies, SDK constraints & asset declarations
```

---

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) installed and on your `PATH`
- **Dart SDK `^3.6.0`** (bundled with a compatible Flutter version)
- A connected physical device, Android emulator, iOS simulator, or supported desktop/web target
- Active internet connection on the target device to load remote track cover artwork via `Image.network` (audio files are bundled locally)

### Setup & Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/omarek386/audio_player.git
   cd audio_player
   ```

2. **Install dependencies**

   ```bash
   flutter pub get
   ```

3. **Run static analysis (optional)**

   ```bash
   flutter analyze
   ```

4. **Launch the app**

   ```bash
   flutter run
   ```

   To target a specific platform or device, list available targets with `flutter devices` and run:

   ```bash
   flutter run -d <device_id>
   ```

---

## Author

<div align="center">

### Omar Khalifa
**Mobile & Full-Stack Developer** · Alexandria, Egypt

<p>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-396685?style=for-the-badge&logo=googlechrome&logoColor=79ADAD&labelColor=21384A" alt="Portfolio" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=79ADAD&labelColor=21384A" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-79ADAD?style=for-the-badge&logo=gmail&logoColor=79ADAD&labelColor=21384A" alt="Email" />
  </a>
</p>

<!-- Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=120&section=footer" width="100%" alt="Audio Player Footer Banner" />

</div>
