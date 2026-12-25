# CampusTwin 🏫🎮
**A 3D digital twin of the RGIPT Bengaluru campus that you can explore right in your browser with no install.**

### ▶️ [Play it here](https://23ev3016-byte.github.io/campus-tour/)

<p align="center"><img src="docs/screenshot.jpg" alt="The campus from above" width="720"></p>

![Unity](https://img.shields.io/badge/Unity-000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222?style=flat-square&logo=githubpages&logoColor=white)

---

## 💡 What is it?
CampusTwin recreates my college campus in 3D with Unity and publishes it as a WebGL build on GitHub Pages. Visitors, new students and parents can walk around the campus from any laptop before they ever arrive.

It is the 3D half of a bigger campus digital-twin system:
- 📱 an **Android app** (YOLO-seg + ARCore) that detects real objects and measures their size and distance,
- 🗺️ a **Flask server** with a live campus map, walking directions and a gate pass,
- 🏫 and this **3D twin**, where those objects can appear on the virtual campus.

**All the source code is in [campus-digital-twin](https://github.com/23ev3016-byte/campus-digital-twin).**

---

## 🛠️ Tech stack
| Part | Tools |
|---|---|
| 3D engine | Unity 6, C# |
| Multiplayer | Photon Fusion |
| Build target | WebGL (WebAssembly) |
| Hosting | GitHub Pages |

---

## 📁 What's in this repo
This repository holds the **WebGL build** that GitHub Pages serves:
```
campus-tour/
├── index.html          # Unity web player page
├── Build/              # compiled WebAssembly + game data
└── TemplateData/       # loader styles and icons
```

## ▶️ Run it locally
WebGL builds need a local web server (opening `index.html` directly won't work):
```bash
git clone https://github.com/23ev3016-byte/campus-tour.git
cd campus-tour
python -m http.server 8000
# open http://localhost:8000
```

---

## 🗺️ Roadmap
- [x] 3D campus model playable in the browser
- [x] Buildings, courts, gate and fences modelled from site photos
- [x] Animated characters, day / sunset / night and a camera film
- [x] Year slider from 2022 to today, and a concept of the future campus
- [x] Player walks around solid objects
- [x] Objects measured by the Android app (shown while the server is running)
- [ ] Test two visitors together on the current build
- [ ] Test speed and touch on phones

## 👨‍💻 Author
**Manas Mishra** · B.Tech Electrical Engineering (EV), RGIPT · [GitHub](https://github.com/23ev3016-byte)
