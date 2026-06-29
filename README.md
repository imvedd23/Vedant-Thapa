# 🏆 Chew Champion — Count Your Chews!

> A fun, browser-based chew counter for kids that uses real-time face detection to track jaw movement and encourage healthy eating habits.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-FaceMesh-22d3ee?style=for-the-badge)

---

## 📖 About

**Chew Champion** is a single-file web app designed to make healthy eating fun for kids. It uses your device's camera and MediaPipe FaceMesh to detect jaw movement in real time, automatically counting each chew. Kids can set a chew goal, track their progress, and earn a trophy when they hit their target!

---

## ✨ Features

- 🦷 **Automatic chew detection** — MediaPipe FaceMesh tracks jaw landmarks to count chews hands-free
- 📷 **Live camera feed** with subtle facial landmark overlay
- 📊 **Real-time stats** — total chews, chews per minute, and best session record
- 🎯 **Chew goals** — choose a target of 20, 30, 40, or 50 chews per bite
- 🏆 **Achievement banner** that celebrates when you reach your goal
- 💾 **Best session saved** locally in the browser (localStorage)
- 🎮 **Manual fallback mode** — if camera access is denied, kids can tap a button or press `Space` to count manually
- 🧠 **Fun chewing facts** to educate kids about digestion
- 📱 **Responsive design** — works on desktop and mobile browsers

---

## 🚀 Getting Started

### Option 1 — Open directly (no setup needed)

Download `chew-champion.html` and open it in any modern browser:

```
double-click chew-champion.html
```

> **Tip:** Use Chrome or Edge for best camera compatibility.

### Option 2 — Serve locally

If your browser blocks camera access for local files, serve it with a simple HTTP server:

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Then open `http://localhost:8080/chew-champion.html`.

### Option 3 — Deploy to GitHub Pages

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Visit `https://<your-username>.github.io/<repo-name>/chew-champion.html`

---

## 🎮 How To Use

1. Open the app in your browser
2. Choose a **chew goal** (20, 30, 40, or 50 chews)
3. Click **▶ Start Chewing!** and allow camera access when prompted
4. Take a bite of your food and chew in front of the camera
5. Watch the counter go up automatically — hit your goal to win! 🏆

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 / CSS3 / JavaScript | UI and app logic |
| [MediaPipe FaceMesh](https://google.github.io/mediapipe/solutions/face_mesh) | 468-point facial landmark detection |
| [@tensorflow-models/face-landmarks-detection](https://github.com/tensorflow/tfjs-models/tree/master/face-landmarks-detection) | TensorFlow.js model wrapper |
| [Google Fonts — Fredoka One + Nunito](https://fonts.google.com/) | Typography |

All dependencies are loaded via CDN — no `npm install` required.

---

## 🔬 How Chew Detection Works

The app uses landmark points on the lips and jaw to measure mouth openness each frame:

- **Landmark 13** — upper lip center
- **Landmark 14** — lower lip center
- **Landmark 4** — nose tip (used for face-height normalization)
- **Landmark 152** — chin

The ratio of `lip gap / face height` is calculated every frame. When this ratio crosses a threshold (mouth opens) and then drops back (mouth closes), one chew is counted. A small frame-delay filter prevents false positives from small facial movements.

---

## 📁 Project Structure

```
chew-champion/
└── chew-champion.html   # The entire app — one self-contained file
└── README.md            # This file
```

---

## 🌐 Browser Compatibility

| Browser | Camera Support | Face Detection |
|---|---|---|
| Chrome 90+ | ✅ | ✅ |
| Edge 90+ | ✅ | ✅ |
| Firefox 90+ | ✅ | ✅ |
| Safari 15+ | ✅ | ✅ |
| Mobile Chrome | ✅ | ✅ |
| Mobile Safari | ✅ | ⚠️ May vary |

> Camera access requires `HTTPS` or `localhost`. Opening the file directly (`file://`) may block camera on some browsers.

---

## 🤝 Contributing

Contributions are welcome! Some ideas for future improvements:

- [ ] Sound effects on each chew
- [ ] Animated mascot character
- [ ] Multi-bite session tracking
- [ ] Leaderboard for family/classroom use
- [ ] PWA support for offline use

Feel free to open an issue or submit a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 💛 Acknowledgements

- [Google MediaPipe](https://google.github.io/mediapipe/) for the FaceMesh solution
- [TensorFlow.js](https://www.tensorflow.org/js) for in-browser ML
- Built with love for healthy little chompers 🦷

---

*Made with ❤️ — Chew Champion © 2025*
