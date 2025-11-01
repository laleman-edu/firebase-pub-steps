### ⚙️ Stage 3 — Add Firebase SDK to Your Page

#### 🧭 What You’ll Do
Connect your HTML page to the Firebase project you created.

#### 📍 Where
`public/index.html`

#### 🧑‍💻 Instructions
1. In Firebase Console go to **Project settings** → **Your apps**.
2. If no web app exists, click **</> Add app**, give it a nickname (e.g. `my-game-web`), and skip hosting setup when asked.
3. Under **SDK setup and configuration** choose **CDN** and copy the config snippet that looks like:
   ```js
   const firebaseConfig = {
     apiKey: "...",
     authDomain: "...",
     projectId: "my-game-project",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "...",
   };
   ```
4. In VS Code open `public/index.html` and add this just before `</body>`:
   ```html
   <script type="module">
     import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";

     const firebaseConfig = {
       // paste the config from Firebase Console here
     };

     const app = initializeApp(firebaseConfig);
     console.log("Firebase initialized", app.name);
   </script>
   ```
   > 🔒 Keep your config values safe. Do not post them publicly—only classmates or instructors should see them.

#### ✅ What to Expect
- Refresh `public/index.html` in your browser.
- Open **Developer Tools → Console**. You should see `Firebase initialized`.
- If you get a module error, double-check the script tag uses `type="module"` and that the closing `</script>` tag is present.
