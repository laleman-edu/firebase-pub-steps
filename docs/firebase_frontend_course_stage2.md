## 🔗 Stage 2 — Connect to Firebase

### 🧭 What You’ll Do
Create a Firebase project online and link it to your local folder.

### 📍 Where
- **Online:** [Firebase Console](https://console.firebase.google.com)
- **Local:** VS Code Terminal (PowerShell on Windows, Terminal on macOS)

### 🧑‍💻 Instructions
1. **Create a Firebase project**
   - In Firebase Console click **Add project** → name it `my-game-project`.
   - Disable Google Analytics for now (you can enable later).

2. **Install or update Firebase CLI (run in your terminal)**
   ```bash
   npm install -g firebase-tools
   ```
   - On macOS you may need to allow the installer to update your PATH the first time. If you see a permission error, run `sudo npm install -g firebase-tools` instead (enter your Mac password when prompted).

3. **Sign in to Firebase**
   ```bash
   firebase login
   ```
   - Accept the browser prompt to authorize your Google account.

4. **Initialize Firebase in the local folder**
   - **Windows (PowerShell)**
     ```powershell
     cd $env:USERPROFILE\my-game
     firebase init
     ```
   - **macOS (Terminal)**
     ```bash
     cd ~/my-game
     firebase init
     ```
   During the interactive prompts:
   - Select **Hosting**, **Firestore**, and **Storage** (use Space to toggle, Enter to confirm).
   - Choose **Use an existing project** → pick `my-game-project`.
   - For Hosting public directory enter `public`.
   - Configure as a single-page app? → **No**.
   - Set up automatic builds or GitHub deploys? → **No** for now.
   - Create Firestore rules file? → **Yes** (accept default `firestore.rules`).
   - Create indexes file? → **Yes** (accept default `firestore.indexes.json`).
   - Create Storage rules file? → **Yes** (accept default `storage.rules`).

### About These Files

| File | Location | Purpose |
|------|----------|---------|
| `firebase.json` | project root | Configures Hosting, Firestore, Storage, and Emulator settings |
| `.firebaserc` | project root | Stores the Firebase project alias |
| `firestore.rules` | project root | Security rules for Firestore |
| `firestore.indexes.json` | project root | Keeps Firestore index definitions |
| `storage.rules` | project root | Security rules for Storage |

All files live in your project folder (`~/my-game` on macOS, `%USERPROFILE%\my-game` on Windows).

### ✅ What to Expect
- Your project folder now includes Firebase config files.
- `firebase init` finishes with “Firebase initialization complete!”.
- Nothing is live yet; all changes remain on your computer.
