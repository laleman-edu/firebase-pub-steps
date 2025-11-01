# 🚀 Front-End Web Development with Firebase
### *A 6-Stage Self-Learning Project for Beginner Web Developers*
*(Works with Windows PowerShell or macOS Terminal + VS Code)*

---

## 🧰 Requirements (Before You Start)

| Tool | Purpose | How to Check / Install |
|-------|----------|------------------------|
| **VS Code** | Edit and preview your project files | [code.visualstudio.com](https://code.visualstudio.com/) |
| **Node.js ≥ 18 (LTS recommended)** | Required for Firebase CLI | Run `node --version` in your terminal. Install from [nodejs.org](https://nodejs.org) if missing. |
| **Firebase CLI** | Deploys and emulates Firebase services | After Node is ready, run `npm install -g firebase-tools`. |
| **Google Chrome or Edge** | Preview your app and access Firebase Console | Download/update via browser vendor. |
| **Google Account** | Sign in to Firebase Console | Use an existing Gmail/Google Workspace account. |

💡 *Commands labeled **Windows** use PowerShell (`pwsh`). Commands labeled **macOS** use Terminal (`zsh`). When the command is identical on both platforms, it appears once.*

---

## 🌐 What Is Firebase?

Firebase is a **Google Cloud platform** that lets you:
- Publish websites online (**Hosting**)
- Store and read data (**Firestore**)
- Upload files (**Storage**)
- Test code locally (**Emulator Suite**)

You can focus on HTML/CSS/JS while Firebase handles the backend.

---

## 🎯 Learning Goals

By the end of this course you will:
- Organize a front-end project for Firebase Hosting
- Publish a live web page
- Re-deploy updates with a single command
- Connect JavaScript to Firestore for simple data storage

---

## 🧩 Overview of the 6 Stages

| Stage | Title | Focus |
|-------|--------|--------|
| 1 | Local Project Setup | Create folders and a starter page |
| 2 | Firebase Project Setup | Connect to Firebase Cloud |
| 3 | Add Firebase SDK | Enable Firebase in your webpage |
| 4 | Local Testing | Run and test with Emulator Suite |
| 5 | Dynamic Features | Add Firestore data interactions |
| 6 | Deployment | Publish your site live |

---

## 🧱 Stage 1 — Create Your Local Project

### 🧭 What You’ll Do
Create a project folder and your first HTML page.

### 📍 Where
On your computer, using VS Code and a terminal.

### 🧑‍💻 Instructions
1. Open VS Code → open a terminal (`Terminal > New Terminal`).
2. Run the commands for your operating system:

**Windows (PowerShell)**
```powershell
cd $env:USERPROFILE
mkdir my-game
cd my-game
mkdir public
New-Item -ItemType File -Path public\index.html -Force
```

**macOS (Terminal)**
```bash
cd ~
mkdir -p my-game/public
cd my-game
touch public/index.html
```

3. In VS Code’s Explorer, open `public/index.html` and paste:
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>My Game</title>
  </head>
  <body>
    <h1>Hello Firebase</h1>
  </body>
</html>
```

### About This Folder
- `my-game/` — project root (keep every file in this folder)
- `public/` — Firebase Hosting looks here for your site files
- `index.html` — required entry point for hosting

### ✅ What to Expect
Open `public/index.html` in your browser — you should see **Hello Firebase**.
