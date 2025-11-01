### 🔥 Stage 5 — Add Simple Data (Firestore)

#### 🧭 What You’ll Do
Write and read sample data using Firestore, first in the emulator and later in the cloud.

#### 📍 Where
`public/index.html`

#### 🧑‍💻 Instructions
1. Make sure the emulators from Stage 4 are running. If not, start them:
   ```bash
   firebase emulators:start --only hosting,firestore,storage
   ```

2. Update the HTML `<body>` so it contains buttons and a `<pre>` element:
   ```html
   <body>
     <h1>Hello Firebase</h1>
     <button id="saveMessage">Save Sample Message</button>
     <button id="showMessages">Show Messages</button>
     <pre id="messages"></pre>
   </body>
   ```

3. Replace the script you added in Stage 3 with the following:
   ```html
   <script type="module">
     import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
     import {
       getFirestore,
       collection,
       addDoc,
       getDocs,
       connectFirestoreEmulator,
     } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

     const firebaseConfig = {
       // your config from Firebase Console
     };

     const app = initializeApp(firebaseConfig);
     const db = getFirestore(app);

     if (location.hostname === "localhost") {
       connectFirestoreEmulator(db, "127.0.0.1", 8080);
       console.log("Connected to Firestore Emulator");
     }

     const messagesList = document.getElementById("messages");
     const saveButton = document.getElementById("saveMessage");
     const showButton = document.getElementById("showMessages");

     async function sendMessage() {
       await addDoc(collection(db, "messages"), {
         text: "Hello world!",
         createdAt: Date.now(),
       });
       console.log("Message saved!");
     }

     async function showMessages() {
       const snapshot = await getDocs(collection(db, "messages"));
       const items = [];
       snapshot.forEach((doc) => items.push(JSON.stringify(doc.data(), null, 2)));
       messagesList.textContent = items.join("\n---\n") || "No messages yet.";
     }

     saveButton.addEventListener("click", sendMessage);
     showButton.addEventListener("click", showMessages);
   </script>
   ```
   > 💡 `connectFirestoreEmulator` keeps your practice data local. When you deploy later, the same code will automatically use the live Firestore service.

#### ✅ What to Expect
- Clicking **Save Sample Message** writes to the `messages` collection in the emulator.
- Clicking **Show Messages** lists all stored messages in the `<pre>` element.
- In the Emulator UI (`http://localhost:4000`), the **Firestore** tab shows the `messages` collection.
- When you stop the emulator, the data clears—perfect for experimentation.
