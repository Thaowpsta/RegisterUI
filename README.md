# RegisterUI - DEPI Android Assignment

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![DEPI](https://img.shields.io/badge/DEPI-Digital%20Egypt%20Pioneers%20Initiative-003366?style=for-the-badge)

A clean and responsive Login / Registration UI screen built with **Android (Kotlin)** and **XML ConstraintLayout**. This project was created as part of the **Digital Egypt Pioneers Initiative (DEPI)** Android Development track.

---

## 📱 Features & Highlights

- 🎨 **Modern & Custom UI Design**: Styled with a distinct orange accent theme (`#DC4F3B`) and rounded elements.
- 📐 **Responsive ConstraintLayout**: Built using `ConstraintLayout` to adapt seamlessly across various Android screen sizes and densities.
- ✏️ **Custom Input Fields**:
  - Phone Number input with a phone vector icon (`phone.png`).
  - Password input with a lock vector icon (`lock.png`) and password masking.
  - Custom rounded border drawables (`rounded_text.xml`).
- 🔘 **Action Buttons & Options**:
  - Custom rounded primary "Login" button (`rounded_filled_text.xml`).
  - Secondary "Sign Up" button.
  - "Remember Me" checkbox with custom color tint.
  - "Forgot Password?" navigation text element.
- 📍 **Branding**: Top pin icon branding layout (`location_pin.png`).

---

## 🛠️ Tech Stack & Requirements

| Specification | Technology / Version |
|---|---|
| **Language** | Kotlin |
| **UI Paradigm** | XML Layouts (`ConstraintLayout`) |
| **Min SDK** | API 24 (Android 7.0 Nougat) |
| **Target SDK / Compile SDK** | API 34 (Android 14) |
| **Build System** | Gradle (Kotlin DSL - `build.gradle.kts`) |
| **JDK Version** | Java 17 / Java 1.8 compatibility |

---

## 📂 Project Structure

```text
RegisterUI/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/assignment11/
│   │       │   └── MainActivity.kt          # Main Activity hosting the UI
│   │       ├── res/
│   │       │   ├── drawable/
│   │       │   │   ├── location_pin.png     # Logo icon
│   │       │   │   ├── phone.png            # Phone field icon
│   │       │   │   ├── lock.png             # Password field icon
│   │       │   │   ├── rounded_text.xml     # Outlined rounded background
│   │       │   │   └── rounded_filled_text.xml # Filled rounded background
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml    # ConstraintLayout UI XML definition
│   │       │   └── values/
│   │       │       ├── colors.xml           # Custom color resources (e.g., orange accent)
│   │       │       └── strings.xml          # App string resources
│   │       └── AndroidManifest.xml          # App manifest
│   └── build.gradle.kts                      # App module Gradle configuration
├── build.gradle.kts                          # Top-level Gradle configuration
└── README.md                                 # Project documentation
```

---

## 🎨 Design System

### Color Palette

- **Orange Accent**: `#DC4F3B` (`@color/orange`)
- **White**: `#FFFFFF` (`@color/white`)
- **Black**: `#000000` (`@color/black`)

### Drawable Shapes

- `rounded_text.xml`: Transparent background with a `2dp` orange stroke and `30dp` corner radius.
- `rounded_filled_text.xml`: Solid orange background with `30dp` corner radius.

---

## 🚀 Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (Hedgehog / Jellyfish / Ladybug or newer recommended).
- Android SDK 34 installed.
- Emulator or physical Android device running Android 7.0 (API 24) or higher.

### Installation & Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/RegisterUI.git
   cd RegisterUI
   ```

2. **Open in Android Studio**:
   - Launch Android Studio.
   - Select **Open** and choose the `RegisterUI` folder.

3. **Build & Run**:
   - Wait for Gradle sync to complete.
   - Select your connected device/emulator.
   - Press **Run** (`Shift + F10` or click the green Play icon).

---

## 🎓 About DEPI

This project is submitted for the **Digital Egypt Pioneers Initiative (DEPI)** - Android Development Track.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
