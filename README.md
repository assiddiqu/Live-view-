# Live Viewers Tracker

## Features
- Real-time viewers tracking for website and Android app
- Auto Telegram updates via Firebase Cloud Functions
- Firebase Realtime Database integration

## Setup

### 1. Firebase Hosting
```
firebase login
firebase init hosting
firebase deploy --only hosting
```

### 2. Firebase Functions
Set Telegram config:
```
firebase functions:config:set telegram.token="YOUR_BOT_TOKEN_HERE" telegram.chat_id="YOUR_CHAT_ID_HERE"
```
Deploy Functions:
```
cd functions
npm install
cd ..
firebase deploy --only functions
```

### 3. Website
Open `public/index.html` in browser or host via Firebase Hosting / GitHub Pages / Hopweb.

### 4. Android App Integration
Use Firebase Realtime Database to mark active users:
```kotlin
val db = FirebaseDatabase.getInstance("https://mini-ac455-default-rtdb.firebaseio.com")
FirebaseAuth.getInstance().signInAnonymously().addOnSuccessListener {
    val uid = it.user?.uid ?: return@addOnSuccessListener
    val ref = db.getReference("activeUsers").child(uid)
    ref.setValue(mapOf("lastSeen" to System.currentTimeMillis()))
    ref.onDisconnect().removeValue()
}
```

---
Replace `YOUR_BOT_TOKEN_HERE` and `YOUR_CHAT_ID_HERE` with your Telegram Bot token and chat ID.
