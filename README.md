# 🎧 iPod — Interactive iPod Classic Clone (React + ZingTouch)

> A fully interactive **iPod Classic Clone** built with **ReactJS** and **ZingTouch**, bringing back the nostalgic feel of navigating with a _click wheel_!  
> This project simulates the original iPod interface — menu navigation, music playback, and smooth transitions — right in your browser.

---

## 🪩 Project Overview

The **iPod** project is a modern re-creation of the original Apple iPod interface using **React**.  
It includes a **working control wheel**, a **screen UI**, and multiple interactive menus such as **Music**, **Games**, **Coverflow**, and **Settings**.

The core functionality — the iconic **wheel rotation** — is powered by the **ZingTouch library**, which captures circular gestures and updates the active menu dynamically.

---

## ✨ Features

### 🌀 Click-Wheel Navigation

- Real rotational control using **ZingTouch**.
- Scroll through menu options just like on an actual iPod!
- Supports both **clockwise** and **anti-clockwise** wheel rotation.

### 🎵 Music Playback

- Play and pause songs from the built-in music library.
- Navigate through sub-menus like:
  - All Songs
  - Albums
  - Artists
- Displays song info, album art, and playback progress.

### 🕹️ Menu System

- Functional iPod-style navigation:
  - **Coverflow**
  - **Music**
  - **Games**
  - **Settings**
- Press **OK** to select, and **Menu** to go back.

### 🎨 Interface

- Pixel-perfect UI styled with pure CSS.
- Includes a dynamic screen area and a realistic iPod control section.
- Compact, responsive layout that fits beautifully on any display.

---

## 🧱 Folder Structure

```
IPOD/
│
├── public/
│   └── index.html
│
├── src/
│   ├── components/
│   │   ├── css/               # Styling for all components
│   │   ├── images/            # UI and album art assets
│   │   ├── songs/             # Music files for playback
│   │   ├── Albums.js
│   │   ├── AllSongs.js
│   │   ├── Artists.js
│   │   ├── Controls.js        # Click-wheel logic and buttons
│   │   ├── Coverflow.js
│   │   ├── Games.js
│   │   ├── Music.js
│   │   ├── MusicMenu.js
│   │   ├── Screen.js          # Main screen display
│   │   ├── Settings.js
│   │   └── SideMenu.js
│   ├── project-screenshot/
│   │   ├── 1.png
│   │   ├── 2.png
│   │   └── 3.png
│   ├── App.js                 # Main application logic
│   ├── App.css
│   ├── index.js
│   └── index.css
│
├── package.json
└── README.md
```

---

## ⚙️ Tech Stack

| Category               | Technology         |
| ---------------------- | ------------------ |
| **Frontend Framework** | ReactJS            |
| **Gesture Handling**   | ZingTouch          |
| **Styling**            | CSS3               |
| **Language**           | JavaScript (ES6+)  |
| **Audio**              | HTML5 Audio API    |
| **Tooling**            | npm, React Scripts |

---

## 🧠 Core Logic Highlight

The magic of the rotating wheel lies in the **ZingTouch Region binding** inside your `App.js`:

```javascript
const myRegion = new ZingTouch.Region(document.getElementById("controls"));
const rotateArea = document.getElementById("wheel");

myRegion.bind(rotateArea, "rotate", function (event) {
  const distanceFromLast = event.detail.distanceFromLast;

  if (distanceFromLast > 1) {
    // Clockwise rotation: move menu down
  } else if (distanceFromLast < -1) {
    // Counter-clockwise rotation: move menu up
  }
});
```

This detects **gesture rotation** and updates the active menu item dynamically — giving you that classic iPod scrolling experience.

---

## 🎮 Controls

| Button                            | Function                          |
| --------------------------------- | --------------------------------- |
| 🔘 **OK**                         | Open the selected menu item       |
| ⏪ **Left**                       | Previous song / Navigate backward |
| ⏩ **Right**                      | Next song / Navigate forward      |
| 🔼 **Up / Down (Wheel rotation)** | Scroll through menu items         |
| 🔙 **Menu**                       | Go back to the previous screen    |

---

## 🖼️ Screenshots

### 🏠 Home Screen

![Home Screen](./src/project-screenshot/1.png)

### 🎵 Music Player

![Music Player](./src/project-screenshot/2.png)

### ⚙️ Settings Menu

![Settings Menu](./src/project-screenshot/3.png)

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/kanishk-469/iPod-Interactive-iPod-Classic-Clone-React-ZingTouch-.git
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Start the App

```bash
npm start
```

Your app will run at 👉 **http://localhost:3000**

---

## 🧩 Dependencies

| Package             | Purpose                                  |
| ------------------- | ---------------------------------------- |
| **react**           | Core library for UI rendering            |
| **zingtouch**       | Captures and processes rotation gestures |
| **react-scripts**   | CRA configuration for React app          |
| **HTML5 Audio API** | Plays music files directly in browser    |

---

## 🧭 Future Enhancements

- Add **volume control** via wheel rotation.
- Introduce **theme customization** (light/dark mode).
- Add real-time **playlist and shuffle** feature.
- Enhance animations for smoother transitions.
- Mobile-optimized layout for smaller screens.

---

## 👨‍💻 Author

**Kanishka Singh**  
🎧 Frontend Web Developer | React Enthusiast | UI Recreator  
🌐 [GitHub](https://github.com/kanishk-469)  
💼 [LinkedIn](https://www.linkedin.com/in/kanishka-singh-14291157/)

---

> 🕹️ _“Scroll. Click. Groove. The iPod lives again — powered by React and nostalgia.”_
