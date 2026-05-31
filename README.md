# 🌹 Romantic Birthday Surprise Website

A premium cinematic birthday website with animations, love story timeline, and personalized messages.

---

## 📁 File Structure

```
birthday-surprise/
├── index.html              ← Main page
├── README.md               ← This file
├── css/
│   ├── reset.css           ← Base reset
│   ├── variables.css       ← Colors, fonts, design tokens
│   ├── animations.css      ← All keyframe animations
│   ├── hero.css            ← Hero section
│   ├── countdown.css       ← Countdown timer
│   ├── gallery.css         ← Polaroids, slideshow, flip cards
│   ├── timeline.css        ← Love story timeline
│   ├── love.css            ← Reasons, letter, quotes, surprise
│   ├── music.css           ← Music player
│   ├── footer.css          ← Footer
│   └── popup.css           ← Secret surprise popup
├── js/
│   ├── particles.js        ← Stars, hearts, petals, fireworks
│   ├── countdown.js        ← Real-time countdown timer
│   ├── carousel.js         ← Photo & quote carousels
│   ├── animations.js       ← Scroll reveals, typing effect
│   ├── effects.js          ← Cursor, confetti, popup
│   ├── music.js            ← Audio player
│   └── main.js             ← Init & smooth scroll
└── images/                 ← 📸 PUT YOUR PHOTOS HERE
    ├── photo1.jpg – photo6.jpg   (polaroid section)
    ├── slide1.jpg – slide3.jpg   (slideshow carousel)
    ├── flip1.jpg  – flip4.jpg    (flip card memories)
    └── tl1.jpg    – tl6.jpg     (love story timeline)
```

---

## ✏️ How to Customize

### 1. 💕 Change the Name
In `index.html`, find `My Love` and replace with your girlfriend's name.
Search for: `hero-name`, popup title, footer title.

### 2. 📸 Add Photos
Place your photos in the `images/` folder.
Name them exactly:
- `photo1.jpg` through `photo6.jpg` → Polaroid section
- `slide1.jpg` through `slide3.jpg` → Slideshow
- `flip1.jpg` through `flip4.jpg` → Flip cards
- `tl1.jpg` through `tl6.jpg` → Timeline

### 3. 🎂 Change Birthday Date
Open `js/countdown.js`, line 4:
```js
const BIRTHDAY_DATE = new Date('2025-06-01T00:00:00');
```
Change to her birthday in `YYYY-MM-DD` format.

### 4. 💌 Edit the Love Letter
Open `js/animations.js`, around line 35:
```js
const letter = `Your custom love letter here...`;
```
Replace with your own heartfelt message.

### 5. 🎵 Add Background Music
1. Place your MP3 file in the project root (e.g., `song.mp3`)
2. Open `index.html`, find the `<audio>` tag (~line 242)
3. Uncomment and set the src:
```html
<audio id="bg-audio" loop src="song.mp3"></audio>
```

### 6. 📝 Edit Captions & Love Notes
In `index.html`:
- **Polaroid captions**: Find `.polaroid-caption` text
- **Timeline cards**: Find `timeline-body` sections
- **Flip card back text**: Find `flip-back-content` sections
- **Quotes**: Find `.quote-item` sections
- **Reasons I Love You**: Find `.reason-card` sections
- **Secret popup message**: Find `popup-message` div

### 7. 🎨 Change Colors/Theme
Open `css/variables.css` and modify:
- `--pink-400`, `--pink-500` → Primary accent color
- `--purple-300`, `--purple-400` → Secondary accent
- `--dark-1` through `--dark-5` → Background darkness
- `--grad-hero` → Hero gradient

### 8. 🔮 Customize Surprise Popup
In `index.html`, find `popup-message` div and edit the paragraphs with your personal message.

---

## 🚀 How to Use

1. **Simple**: Just open `index.html` in any modern browser
2. **Local server** (recommended for audio): 
   ```bash
   npx serve .
   # or
   python3 -m http.server 3000
   ```
3. **Deploy**: Upload entire folder to any web host (Netlify, Vercel, GitHub Pages)

---

## ✨ Features

- 🎆 Fireworks on page load
- 🌸 Falling rose petals
- 💫 Floating hearts & stars
- ⏳ Real-time countdown to birthday
- 📸 Polaroid photo grid with hover effects
- 🎠 Auto-playing photo carousel with touch swipe
- 🃏 Flip cards with hidden love notes
- 📖 Animated love story timeline
- 💝 "Reasons I Love You" cards
- 💌 Typewriter love letter effect
- 💬 Romantic quotes carousel
- 🎵 Music player with spinning disc
- 🔮 Secret surprise popup with confetti
- ✨ Custom cursor glow effect
- 📱 Fully responsive (mobile + desktop)
- 🌊 Smooth parallax scrolling
- 🌟 Glassmorphism design throughout

---

Made with ❤️ — just for her.
