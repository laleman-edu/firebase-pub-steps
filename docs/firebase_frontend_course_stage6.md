### 🌍 Stage 6 — Deploy to Firebase Hosting

#### 🧭 What You’ll Do
Publish your site so others can visit it on the web.

#### 📍 Where
VS Code Terminal (`my-game` folder).

#### 🧑‍💻 Instructions
1. Stop the emulator session from Stage 4/5 if it is still running (`Ctrl + C` or `Control + C`).
2. Confirm you are in the project folder:
   - **Windows (PowerShell)**  
     ```powershell
     cd $env:USERPROFILE\my-game
     ```
   - **macOS (Terminal)**  
     ```bash
     cd ~/my-game
     ```
3. Deploy Hosting, Firestore rules, and Storage rules:
   ```bash
   firebase deploy --only hosting,firestore:rules,storage:rules
   ```
4. Optional: create a preview site with a temporary URL before the main deploy:
   ```bash
   firebase hosting:channel:deploy staging
   ```

#### ✅ What to Expect
- The terminal ends with **Deploy complete!** and shows the Hosting URL, e.g. `https://my-game-project.web.app`.
- Visit the URL in your browser—your page is live 🎉.
- Firestore now writes to the cloud database. Refresh the Firebase Console → Firestore Data tab to see the `messages` collection.

#### 🧠 Next Steps
- Update HTML/CSS/JS anytime. Re-deploy with:
  ```bash
  firebase deploy --only hosting
  ```
- Add real game data or forms that store player info.
- Share the live link as a portfolio piece.
