# Project Breakdown: Drum Separation Studio

## 1. Project Overview
*   **Name:** Drum Separation Studio
*   **Type:** Desktop Application (Windows target)
*   **Purpose:** A studio environment for separating and mixing drum tracks.
*   **Architecture:** Electron (Main Process) + React (Renderer Process).

## 2. Technology Stack
*   **Runtime:** **Electron (v34)** - Wraps the web application as a standalone desktop executable.
*   **Frontend:** **React (v18)** - UI library.
*   **Bundler:** **Vite (v5)** - Fast build tool and development server.
*   **Packaging:** **electron-builder** - Compiles the production `.exe` installer.
*   **Process Management:** `concurrently` & `wait-on` (used for running Vite and Electron simultaneously in dev).

## 3. Key Components

### A. Entry Point (`electron/main.js`)
The backend of the Electron app.
*   **Window Creation:** Creates a 1200x800 window.
*   **Security:** Currently configured with `nodeIntegration: true` and `contextIsolation: false`.
*   **Loading Logic:**
    *   **Dev:** Loads `http://localhost:5173`.
    *   **Prod:** Loads `../dist/index.html`.

### B. Build Configuration (`package.json`)
*   **App ID:** `com.drumseparation.studio`
*   **Output Directory:** `release/`
*   **Files Included:**
    *   `dist/**/*` (The compiled frontend)
    *   `electron/**/*` (The main process code)
*   **Target:** Windows NSIS Installer.

### C. Scripts
*   `npm run dev`: Starts Vite dev server.
*   `npm run electron:dev`: Starts Vite, waits for port 5173, then launches Electron.
*   `npm run package:win`: Builds the React app (`vite build`) and packages the Electron app (`electron-builder`).

## 4. Inferred Backend
Based on `.gitignore` entries (`backend/output/`, `__pycache__`, `*.pyc`), the project likely contains a **Python backend** used for audio processing logic that runs alongside the Electron application.

## 5. Directory Structure
```text
c:\project\dada\
├── dist/                  # Compiled React frontend (generated)
├── electron/
│   └── main.js            # Electron Main Process entry
├── node_modules/          # Dependencies
├── release/               # Final installers (generated)
├── src/                   # React source code (implied)
├── .gitignore             # Git configuration
├── index.html             # HTML entry point
├── package.json           # Project manifest
└── vite.config.js         # Vite configuration (implied)
```

## 6. Data Flow
1.  **UI:** User interacts with React interface.
2.  **Bridge:** React communicates with Electron Main process (via Node integration).
3.  **Processing:** Electron likely spawns/communicates with the Python backend for heavy audio tasks.
4.  **Output:** Results are returned to the UI for playback/display.
