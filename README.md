# greek-trainer

![greek-trainer banner](docs/banner.jpeg)

[![Vue 3](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Capacitor](https://img.shields.io/badge/Capacitor-8.x-119EFF?logo=capacitor&logoColor=white)](https://capacitorjs.com/)
[![Vitest](https://img.shields.io/badge/Vitest-4.x-6E9F18?logo=vitest&logoColor=white)](https://vitest.dev/)
[![Live PWA](https://img.shields.io/badge/PWA-Live-0F766E)](https://alexey96may.github.io/greek-trainer/)

A highly optimized, modern application for learning and memorizing Greek languages (with advanced support for Greek grammar, phonetics, and dynamic exercise building). Available as a **Progressive Web App (PWA)** and a native **Android APK** powered by Capacitor.

-   🔗 **Live Web App (PWA):** [alexey96may.github.io/greek-trainer/](https://alexey96may.github.io/greek-trainer/)
-   🔗 **Download Android APK:** [github.com/Alexey96may/greek-trainer/releases](https://github.com/Alexey96may/greek-trainer/releases)

---

## Screenshots

|                     Word of the Day                     |                 Interactive Trainer                 |
| :-----------------------------------------------------: | :-------------------------------------------------: |
| ![Word of the Day](docs/screenshot-word-of-the-day.jpg) | ![Interactive Trainer](docs/screenshot-trainer.jpg) |

---

## Key Highlights & Features

-   **Multi-Language Support (i18n):** Fully localized interface and learning materials supporting **Russian**, **English**, **Spanish**, and **French**.
-   **Cross-Platform Availability:** Works seamlessly as a web PWA and compiles into a native **Android APK** via **Capacitor**.
-   **Offline-First & Local Storage:**
    -   Web version: Powered by **IndexedDB** for reliable browser-based data persistence.
    -   Mobile APK version: Utilizes lightweight local device storage via Capacitor for offline progress tracking.
-   **Smooth Navigation:** Seamless Single-Page Application routing managed by **Vue Router**.

---

## Tech Stack & Architecture

This project is built using professional-grade, modern front-end tooling optimized for scale, performance, and cross-platform distribution:

-   **Core:** Vue 3 (Composition API, `<script setup>`)
-   **Routing:** **Vue Router**
-   **Mobile & Native:** **Capacitor** (Android deployment, native device integrations)
-   **Storage:** **IndexedDB** (Web PWA) / Local device storage (Android APK)
-   **Language:** TypeScript (Strict Mode, Zero `any` policy)
-   **State & Logic:** Custom Modular Composables (Domain-Driven design)
-   **Styling:** Tailwind CSS / Scoped CSS for precise layouts
-   **Testing Suite:** Vitest + `jsdom` for automated unit testing
-   **Build Tool & Optimization:** Vite + Terser + Rollup Code Splitting + Gzip Pre-compression

---

## Architectural Highlights & Clean Code

The main production component was heavily refactored from a monolithic file into isolated, focused modules using **Vue Composables**. This guarantees a high level of code reusability and testability.

### Core Modules Split:

1. **`useTrainerCore`**: Manages the core game loops, user answer validation engine, dynamically renders reactive HTML for question states, and handles resetting/refreshing training queues.
2. **`useTrainerCategories`**: Encapsulates data filtration layers, multi-category selection mechanics, and calculates remaining pool capacities.
3. **`useTrainerSound`**: Safely manages browser hardware audio APIs, volumes, and sound states using encapsulated reactive node clones (bypassing global memory leaks).

---

## Getting Started

Make sure you have Node.js installed on your machine.

1. **Clone the repository:**

    ```bash
    git clone https://github.com/Alexey96may/greek-trainer.git
    cd greek-trainer
    ```

2. **Install dependencies:**

    ```bash
    npm install
    ```

3. **Run the development server:**

    ```bash
    npm run dev
    ```

4. **Build and sync with Android:**
    ```bash
    npm run build:capacitor
    ```
