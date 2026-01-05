🎵 Musify – Full-Stack Music Streaming Application
Musify is a full-stack music streaming web application inspired by platforms like Spotify, built using React and Firebase.
It supports user authentication, playlist management, admin-controlled content, subscription-based access, and a UPI payment workflow with manual admin verification.

This project focuses on real-world system design, data persistence, and secure access control, making it suitable for academic and practical evaluation.

🚀 Features
👤 User Features
User authentication using Firebase Auth

Play / Pause / Next / Previous controls

Real shuffle & repeat logic

Audio-reactive soundwave

Create, rename, and delete playlists

Add / remove songs from playlists

Playlist cover auto-set from first song

Global dark / light mode

Multi-language support (applies across the app)

User privacy & security settings

Subscription-based content access

📂 Playlist System
Firestore-driven playlists (no local storage)

User-specific playlists

Persistent data after reload

Real-time updates

Full CRUD operations:

Create playlist

Add song

Remove song

Rename playlist

Delete playlist

💳 Subscription Plans
Plan	Price	Features
Free	₹0	Songs with ads
Basic	₹199	Songs without ads
Premium	₹349	Songs + Podcasts + Radio (No ads)

Access enforced at UI, route, and database level

Subscription status stored in Firestore

💰 Payment System (UPI-Based)
UPI-only payment workflow

User submits Transaction ID (UTR)

Payments stored as Pending

Manual admin approval required

Subscription activated only after approval

🛠️ Admin Features
Admin panel with role-based access

Add songs, podcasts, and radio content

Admin payment dashboard

Approve / reject user payments

Admin can access premium content without subscribing (for testing)

🌟 Unique Feature
Intent-Based Listening Mode

Users select listening intent (Focus, Energy, Background, etc.)

Player behavior adapts based on intent

Focuses on how music is played, not just what is played

🧰 Technology Stack
Frontend
React (Vite)

Tailwind CSS

React Context API

React Router

Framer Motion

React Icons

Backend (Cloud)
Firebase Authentication

Firebase Firestore

Firebase Storage

No traditional backend server is used. Firebase acts as the backend.

🗂️ Project Structure
css
Copy code
src/
├── Admin/
│   ├── Pages/
│   └── Components/
├── Pages/
├── Components/
├── Context/
├── Routes/
├── firebase.js
├── App.jsx
└── main.jsx
🔐 Security
Firebase Authentication for identity

Firestore Security Rules for access control

User-specific data protection

Admin-only routes and actions

Premium content protected at database level

⚙️ Setup Instructions
1️⃣ Clone Repository
bash
Copy code
git clone <your-repo-url>
cd musify
2️⃣ Install Dependencies
bash
Copy code
npm install
3️⃣ Firebase Configuration
Create a Firebase project and add your config in firebase.js:

js
Copy code
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
4️⃣ Run Application
bash
Copy code
npm run dev
📊 Firestore Collections
users
js
Copy code
{
  email,
  language,
  theme,
  subscriptionPlan,
  isAdmin
}
playlists
js
Copy code
{
  userId,
  name,
  coverImage,
  songs[],
  createdAt
}
payments
js
Copy code
{
  userId,
  userEmail,
  plan,
  amount,
  transactionId,
  status
}
🎥 Project Demo
A detailed 20–22 minute explanation video is provided covering:

Architecture

Features

Admin flow

Payment workflow

Unique features

🎓 Academic Value
This project demonstrates:

Full-stack thinking

Cloud backend integration

Secure payment logic

Role-based access control

Real-world application design

📌 Future Enhancements
Push notifications

Listening analytics

Social sharing

Download for offline playback

👨‍💻 Author
MR Mohan

📄 License
This project is for educational purposes only.
