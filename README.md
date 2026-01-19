# 🪐 Prize Orbit

**Prize Orbit** is a visually immersive, space-themed web application designed to showcase prizes, products, or awards. It features a 3D rotating carousel with neon aesthetics, smooth animations, and an auto-play feature, making it perfect for lucky draws, event displays, or digital kiosks.

## ✨ Features

* **3D Carousel Interface:** Smooth CSS transforms create a depth-based rotating card effect.
* **Neon Cyberpunk Aesthetic:** Dark mode interface with glowing Gold and Cyan accents.
* **Auto-Rotation:** The carousel cycles through prizes automatically every 5 seconds.
* **Interactive Controls:**
* Pause on hover (stops rotation when the user interacts).
* Manual navigation arrows (Previous/Next).
* Click-to-navigate on adjacent cards.


* **Data-Driven:** Content is separated into a simple `data.js` file for easy updates without touching the HTML.
* **Responsive Basics:** Flexbox layout centered for various screen sizes.

## 🛠️ Tech Stack

* **HTML5** (Semantic structure)
* **CSS3** (Variables, Keyframes, 3D Transforms, Flexbox)
* **Vanilla JavaScript** (DOM manipulation, Interval logic)

## 📂 Project Structure

To ensure the app works correctly, organize your files as follows:

```text
prize-orbit/
├── index.html          # Main application file
├── data.js             # Prize data configuration
└── images/             # Folder for prize images
    ├── mx-master-3s.png
    ├── airpods-4.png
    ├── capitaland-voucher.png
    └── ... (other images matching data.js)

```

## 🚀 Quick Start

1. **Download the files:** Save the provided `index.html` and `data.js` into a project folder.
2. **Create the images folder:** Create a folder named `images` inside your project directory.
3. **Add your assets:** Place your prize images (PNG/JPG) into the `images` folder.
4. **Launch:** Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari). No server is required; it works directly from the file system.

## ⚙️ Configuration

### 1. Adding/Editing Prizes (`data.js`)

Modify `data.js` to change the prizes displayed. The `prizeData` array contains objects with a `name` and an `image` path.

```javascript
const prizeData = [
  {
    name: "New Prize Name",
    image: "./images/my-new-image.png" // Ensure this file exists in /images folder
  },
  // ... add more objects here
];

```

### 2. Changing Rotation Speed (`index.html`)

To make the carousel rotate faster or slower, open `index.html` and look for the `ROTATION_INTERVAL` constant inside the `<script>` tag (approx. line 160):

```javascript
// Time in milliseconds (5000 = 5 seconds)
const ROTATION_INTERVAL = 5000; 

```

### 3. Customizing Colors (`index.html`)

You can easily theme the app by changing the CSS Variables at the top of the `<style>` block:

```css
:root {
    --bg-color: #1a1a1a;       /* Background color */
    --accent-gold: #FFD700;    /* Primary highlight (Active card) */
    --accent-blue: #00FFFF;    /* Secondary highlight (Borders/Buttons) */
    --card-width: 600px;       /* Width of the prize card */
    --card-height: 400px;      /* Height of the prize card */
}

```

## 🖼️ Image Best Practices

For the best visual results:

* **Format:** Use transparent **PNGs** for the prize images so they blend well with the card background.
* **Size:** Images should be roughly **400x300px** or similar aspect ratios.
* **Style:** The CSS applies a drop-shadow filter automatically, so clean cut-outs look best.

## ⚡ Vibe Check

The project is vibecoded using Google Antigravity.