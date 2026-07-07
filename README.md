# 🎵 CRESCENDO — A Web Application for Mood-Based Music Player

> _"Discover Music That Resonates."_

Crescendo is a web-based music player that recommends songs based on a user's **current emotional state** instead of forcing them to browse genres and playlists manually. Users pick a mood — Happy, Sad, Calm, Energetic, and more — and Crescendo instantly serves up a matching, curated playlist.

This project was built as an academic project at **Mahatma Gandhi Institute of Technology (MGIT), Hyderabad**, and the underlying research has been published in the _Journal of Research and Reviews in Human Computer Interaction_ (Vol. 1, Issue 3, Sep–Dec 2025).

📄 **Published Paper:** [CRESCENDO: A Web Application for Mood Based Music Player](https://doi.org/10.5281/zenodo.15728580)

---

## 📖 Overview

Traditional music streaming apps require users to manually search through genres and playlists — a process that can feel tedious and emotionally disconnected. Crescendo removes that friction: users simply tell the app how they feel, and it streams songs mapped to that emotion.

Beyond mood selection, Crescendo combines music and emotion analytics to promote mental wellness, offering:

- Secure sign-up / login with email-based OTP verification
- Manual mood selection (with future scope for AI-driven emotion detection)
- Personalized playlists and favorite-artist curation
- Listening history tracking
- A conversational chatbot experience for music discovery
- A clean, mobile-responsive interface

---

## ✨ Key Features

| Feature                             | Description                                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------------------------- |
| 🔐 **Secure Authentication**        | Account creation with hashed passwords, OTP email verification, and JWT-secured sessions     |
| 🔁 **Forgot Password**              | Time-bound OTPs sent via email for secure password resets                                    |
| 🎭 **Emotion-Based Song Selection** | Songs fetched and filtered server-side based on the user's selected mood                     |
| 🕘 **Listening History**            | Every played song is logged to the user's personal history; history can be viewed or cleared |
| ⭐ **Personalized Playlists**       | Users select favorite artists to tailor recommendations                                      |
| 🤖 **AI Chatbot**                   | An in-app chatbot that asks how you're feeling and suggests music accordingly                |
| 📱 **Responsive UI**                | Fully responsive layout that adapts across desktop and mobile screens                        |
| ✉️ **Email Services**               | NodeMailer-driven OTPs for verification and password recovery, each with an expiry window    |

---

## 🏗️ System Architecture

The system defines distinct user roles and a cloud-based authentication flow to keep access secure while personalizing the experience for each user.

<p align="center">
  <img src="screenshots/fig1-block-diagram.png" alt="Crescendo System Block Diagram" width="700">
  <br>
  <em>Fig. 1 — System block diagram</em>
</p>

### User Flow

The full interaction cycle — from registration/login, through mood selection, to song playback and history — is mapped out below:

<p align="center">
  <img src="screenshots/fig2-flowchart.png" alt="Crescendo User Flow Diagram" width="400">
  <br>
  <em>Fig. 2 — User flow diagram</em>
</p>

**Flow summary:**

1. User opens the website and lands on Login / Sign-up.
2. Forgotten passwords are recovered via a registered-email OTP reset.
3. Login credentials are verified (Firebase Authentication in the current build).
4. On success, the user selects a mood: Happy, Sad, Calm, or Energetic.
5. The backend queries the database for mood-tagged songs and returns them to the frontend.
6. The user plays songs (logged to history) or jumps to Favorites / History pages.

---

## 🧰 Tech Stack

**Frontend:** HTML, CSS, JavaScript — mood selection buttons, playback controls, and responsive layouts via media queries

**Backend:** Node.js + Express (as designed in the published paper) — this repository's runnable prototype uses a lightweight Python entry point (`app.py`) alongside the static frontend pages

**Database:** Oracle DB — stores users, songs, moods, and `song_moods` join data via SQL joins; auto-incremented sequences (`users_seq`, `history_seq`) generate unique IDs

**Auth:** JWT-secured sessions + OTP-based email verification

**Email:** NodeMailer for OTP delivery (verification & password reset)

**Realtime (future scope):** Socket.IO — architected for real-time chat / emotion-aware chatbot assistance

---

## 🖼️ Screenshots

|                                                                                                                                                            |                                                                                                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Home Page** — landing page introducing Crescendo as an AI-powered playlist companion <br> ![Home Page](screenshots/fig3-home-page.png)                   | **Login Page** — secure sign-in for returning users <br> ![Login Page](screenshots/fig4-login-page.png)                                   |
| **Account Creation** — sign-up form collecting name, username, password, and email <br> ![Account Creation](screenshots/fig5-account-creation.png)         | **OTP Verification** — email OTP confirms identity before granting access <br> ![OTP Verification](screenshots/fig6-otp-verification.png) |
| **Personalized Playlist** — users pick favorite artists to shape recommendations <br> ![Personalized Playlist](screenshots/fig7-personalized-playlist.png) | **Mood Selection** — "How are you feeling today?" mood-therapy picker <br> ![Mood Selection](screenshots/fig8-mood-selection.png)         |
| **Song Results** — mood-matched song list with play/pause/lyrics controls <br> ![Related Songs](screenshots/fig9-related-songs.png)                        | **Chatbot** — conversational assistant that recommends music based on how you say you feel <br> ![Chatbot](screenshots/fig10-chatbot.png) |

---

## 📂 Project Structure

```
├── index.html                 # Landing / home page
├── login.html / login.js      # Login page + logic
├── signup.html                # Account creation & OTP verification
├── reset-password.html        # Forgot-password / OTP reset flow
├── dashboard.html / dashboard.js   # Main navigation hub after login
├── mood.html / mood-d.html    # Mood selection interfaces
├── songs.html / songs-d.html / songs.js   # Mood-based song playback
├── select-artist1.html / select-artist-d.html  # Personalized playlist / favorite artists
├── stress-threapy.html / stress-threapy-d.html # Mood-based music therapy flow
├── history.html                # Listening history
├── lyrics.html                 # Song lyrics view
├── chatbot.html                # AI chatbot interface
├── profile.html                # User profile
├── page1.html                  # Supporting page
├── app.py                      # Backend entry point
├── style.css                   # Global styling
├── script.js                   # Shared frontend logic
├── AIhead.jpg, musicphone.jpg  # Existing repo images (artists/promo assets)
└── screenshots/                # App screenshots used in this README (from the published paper)
    ├── fig1-block-diagram.png
    ├── fig2-flowchart.png
    ├── fig3-home-page.png
    ├── fig4-login-page.png
    ├── fig5-account-creation.png
    ├── fig6-otp-verification.png
    ├── fig7-personalized-playlist.png
    ├── fig8-mood-selection.png
    ├── fig9-related-songs.png
    └── fig10-chatbot.png
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/Charvigosala/user-support-portal-crescendo-.git
cd user-support-portal-crescendo-

# Run the backend
python app.py

# Then open index.html in your browser (or serve the folder with a static server)
```

> Configure your email service credentials (for OTP/NodeMailer) and database connection before running in a real environment.

---

## 🔮 Future Scope

- **Real-time emotion detection** via facial recognition, voice analysis, or wearable sensor data for automatic mood input
- **Streaming platform integration** (Spotify, YouTube APIs) for a broader song catalog
- **Machine learning-driven recommendations** that adapt to listening behavior over time
- **Cross-platform mobile app** using Flutter or React Native
- **Cloud-based analytics** to track engagement and emotional trends at scale
- **Real-time chat support** via Socket.IO for user-to-user or chatbot interaction

---

## 📚 Related Work

This project builds on prior research in emotion-aware music recommendation, including CNN-based facial emotion detection, EEG/brainwave-driven mood classification, MobileNet-based lightweight emotion models, and deep-learning approaches to the cold-start recommendation problem. Full citations are available in the published paper.

---

## 👩‍💻 Authors

- **E.A. Tanushree** — Student, CSE, MGIT
- **G.V. Charvi** — Student, CSE, MGIT
- **Dr. Ch. Ramesh Babu** — Associate Professor, CSE, MGIT
- **Dr. Meera Alphy** — Assistant Professor, CSE, MGIT
- **Dr. K. Sreekala** — Assistant Professor, CSE, MGIT
- **Y. Pavan Narasimha Rao** — Assistant Professor, CSE, MGIT

---

## 📄 Citation

If you reference this work, please cite:

> E.A. Tanushree, G.V. Charvi, Dr. Ch. Ramesh Babu, Dr. Meera Alphy, Dr. K. Sreekala, & Y. Pavan Narasimha Rao. (2025). _CRESCENDO: A Web Application for Mood Based Music Player._ Journal of Research and Reviews in Human Computer Interaction, 1(3), 1–9. https://doi.org/10.5281/zenodo.15728580

---

## 📬 Contact

**G.V. Charvi** — gvenkatacharvi_cse2305e5@mgit.ac.in
GitHub: [@Charvigosala](https://github.com/Charvigosala)
