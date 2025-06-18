# 🚀 Getting Started Guide

This guide will help you quickly set up and start using Project Lyrica for musical performances in Sky: Children of the Light.

## ⚙️ System Requirements

- **OS**: Windows 10/11 (64-bit)
- **Processor**: Intel Core i3 or equivalent
- **Memory**: 4GB RAM
- **Storage**: 100MB available space
- **Python**: 3.10+


> **Note**: Project Lyrica requires **Sky: Children of the Light** to be installed and running

## 📥 Installation

### Method 1: Pre-built Executable (Recommended)
1. Download the latest release from [GitHub Releases](https://github.com/VanilleIce/ProjectLyrica/releases)
2. Extract the ZIP file to your preferred location
3. Run `ProjectLyrica.exe`

# ⚡ First Run Configuration

When you launch **Project Lyrica** for the first time:

## 🗣 Language Selection
- Choose your preferred language and click **"Save"**

## 🖼 Sky Window Detection
- Ensure *Sky* is running in **windowed mode**
- Project Lyrica will automatically detect the Sky window

## ⚙️ Initial Settings
- **Key press duration:** Start with `0.2s`
- **Playback speed:** `1000` (default)
- Toggle keypress simulation as needed

---

# 🎵 Loading Your First Song

1. Click **"Select Song"** in the main interface  
2. Navigate to sample songs:  
   `ProjectLyrica/resources/Samples/`
3. Choose a sample song:
   - `Twinkle_Twinkle.skysheet`
   - `Sky_Theme.json`
4. Click **"Play"** to begin performance

```diff
- Important: Sky must be the active window during playback!
+ Tip: Position your character near a music sheet stand in Home
```
---

## 🔧 Basic Configuration

### Essential Settings

| Setting            | Default | Description                      |
|--------------------|---------|----------------------------------|
| Key Press Duration | 0.2s    | Time each key is held down       |
| Playback Speed     | 1000    | Base playback speed              |
| Pause Key          | #       | Pause/resume during playback     |
| Initial Delay      | 1.2s    | Delay before playback starts     |

### File Locations

| Path                 | Contents              |
|----------------------|-----------------------|
| `resources/Songs/`   | User song directory   |
| `resources/layouts/` | Keyboard layouts      |
| `resources/lang/`    | Translation files     |
| `settings.json`      | Configuration file    |

---

## 🛠 Troubleshooting First Run

| Issue                | Solution                                     |
|----------------------|----------------------------------------------|
| Sky not detected     | Run Sky in windowed mode, not full screen    |
| Keys not pressing    | Check key mapping in `settings.json`         |
| Language not loading | Verify XML files in `resources/lang/`        |
| Performance issues   | Close background apps, reduce speed          |

