# Portfolio Web App (Kotlin Multiplatform & Wasm)

[![Kotlin Multiplatform](https://img.shields.io/badge/Kotlin_Multiplatform-100%25-7F52FF?style=flat&logo=kotlin)](https://kotlinlang.org/docs/multiplatform.html)
[![Compose Multiplatform](https://img.shields.io/badge/Compose_Multiplatform-v1.7.3-4285F4?style=flat&logo=jetpackcompose)](https://github.com/JetBrains/compose-multiplatform)
[![Wasm](https://img.shields.io/badge/WebAssembly-Wasm--JS-654FF0?style=flat&logo=webassembly)](https://kotl.in/wasm)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A modern, high-performance personal portfolio website built with **Kotlin Multiplatform (KMP)** and **Compose Multiplatform**, compiled to **WebAssembly (`wasmJs`)** for fast web performance.

Designed and developed by **Andrey Acosta Ramirez** ([@MrAndrey24](https://github.com/MrAndrey24)) — Software Engineer based in Costa Rica 🇨🇷.

---

## 🌟 Features & Highlights

- ⚡ **WebAssembly (`wasmJs`) Engine**: Fast, native-like rendering in modern web browsers powered by Kotlin/Wasm and Compose for Web.
- 🎨 **Material 3 Design**: Fully custom theme with clean typography, responsive layouts, dark/light surface styling, and tech stack badges.
- 🗺️ **Type-Safe Navigation**: Powered by Navigation Compose for seamless client-side routing (`Home`, `Posts`, `PostDetail`).
- 📝 **Markdown Article Reader**: Built-in Markdown renderer supporting rich blog posts loaded straight from Compose Resources (`Res.readBytes`).
- 📱 **Cross-Platform Architecture**: Code organized for maximum reusability across Web (`wasmJs`, `js`), Android, iOS, and Server.

---

## 🏗️ Project Architecture & Modules

The repository follows standard Kotlin Multiplatform modular conventions:

```text
Portfolio/
├── app/
│   ├── shared/                # Core shared UI & presentation logic (Compose Multiplatform)
│   │   └── src/
│   │       ├── commonMain/   # Shared UI components, screens, navigation, and data models
│   │       ├── androidMain/  # Android-specific UI previews and integrations
│   │       ├── iosMain/      # iOS framework entry point
│   │       ├── jsMain/       # JS-browser target setup
│   │       └── wasmJsMain/   # WebAssembly target configuration
│   ├── webApp/                # Web entry point targeting Wasm & JS (index.html, main.kt)
│   ├── androidApp/            # Android application entry point
│   └── iosApp/                # iOS application entry point (SwiftUI container)
├── core/                      # Shared business models and domain logic across all platforms
└── server/                    # Ktor backend server application
```

### Key Components (`app/shared/src/commonMain`)

- **`ui/App.kt`**: Root composable initializing `PortfolioTheme`, `Surface`, and `AppNavigation`.
- **`ui/screens/`**:
  - `Home.kt`: Hero section, latest blog posts, selected project portfolio, and contact details.
  - `Posts.kt`: List view of published and upcoming articles.
  - `PostDetail.kt`: Markdown renderer for reading full articles (`.md` resources).
- **`ui/components/`**: Modular UI elements (`Header`, `ProjectCard`, `PostCard`, `TechBadge`, `RowSocialLinks`).
- **`ui/navigation/`**: Type-safe routes (`HomeRoute`, `PostsRoute`, `PostDetailRoute`) and top app bar setup.
- **`ui/data/`**: Project list (`Project.kt`) and post metadata (`Posts.kt`).

---

## 🛠️ Tech Stack & Ecosystem

- **Languages**: Kotlin (100%), Swift, Java, Go, Python
- **UI Framework**: Compose Multiplatform (Material 3)
- **Target Platforms**: WebAssembly (`wasmJs`), JavaScript (`js`), Android, iOS, Ktor Server
- **Routing**: `androidx.navigation:navigation-compose`
- **Markdown Engine**: `multiplatform-markdown-renderer` (M3)
- **Serialization**: `kotlinx.serialization`
- **Formatting**: Spotless with Ktfmt

---

## 🚀 Running the Web Application

### Web Commands (Wasm & JS)

Run the local web development server using WebAssembly (`wasmJs`):

```bash
# Development server (Wasm - recommended for modern browsers)
./gradlew :app:webApp:wasmJsBrowserDevelopmentRun

# Production build distribution (Wasm)
./gradlew :app:webApp:wasmJsBrowserProductionWebpack
```

For legacy browser testing via JavaScript target:

```bash
./gradlew :app:webApp:jsBrowserDevelopmentRun
```

### Other Targets

```bash
# Android App
./gradlew :app:androidApp:assembleDebug

# Ktor Server
./gradlew :server:run
```

---

## 🧪 Running Tests

```bash
# Web Wasm tests
./gradlew :app:shared:wasmJsTest

# Web JS tests
./gradlew :app:shared:jsTest

# Android unit tests
./gradlew :app:shared:testAndroidHostTest

# Server tests
./gradlew :server:test
```

---

## 🎨 Code Formatting

This project enforces Kotlin code formatting standards using **Spotless** with **Ktfmt**.

```bash
# Check code formatting
./gradlew spotlessCheck

# Automatically format code
./gradlew spotlessApply
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```text
Copyright (c) 2026 Andrey Acosta Ramirez
```
