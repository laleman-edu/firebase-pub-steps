### 💻 Stage 4 — Test Locally with Emulator Suite

#### 🧭 What You’ll Do
Run your Firebase project locally so you can test without publishing.

#### 📍 Where
VS Code Terminal in the project root (`my-game`).

#### 🧑‍💻 Instructions
1. Make sure you are inside the project folder:
   - **Windows (PowerShell)**  
     ```powershell
     cd $env:USERPROFILE\my-game
     ```
   - **macOS (Terminal)**  
     ```bash
     cd ~/my-game
     ```
2. Start the emulators:
   ```bash
   firebase emulators:start --only hosting,firestore,storage
   ```
   Keep this terminal running; the emulators stop when you press `Ctrl + C` (Windows) or `Control + C` (macOS).

3. Open your browser:
   - `http://localhost:5000` → your site (Hosting emulator)
   - `http://localhost:4000` → Emulator UI dashboard (manage Firestore/Storage data)

#### ✅ What to Expect
- The terminal shows log lines for each emulator that starts successfully.
- Visiting `http://localhost:5000` displays your **Hello Firebase** page.
- The Emulator UI lets you inspect data created during development.

> ℹ️ If a port is already in use, add `--port` options (e.g. `firebase emulators:start --only hosting --port 5050`). You can also stop the other program and rerun the command.
