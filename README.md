# ✨ ASCII Art Studio

**Transform your photographs into living, animated ASCII portraits.**

ASCII Art Studio is a creative browser-based application that converts photographs into animated portraits made entirely of ASCII characters. Watch your portrait breathe, blink, follow your cursor, and move its hair with realistic wind effects.

Built using **HTML, CSS, and Vanilla JavaScript**, with no external libraries or build tools required.

🔒 **Privacy First:** Your photographs are processed locally and never uploaded to an external server.

---

## 🌟 Features

- **ASCII Portrait Generation:** Convert photographs into detailed ASCII character artwork.
- **Animated Portraits:** Bring your artwork to life with smooth animations.
- **Eye Tracking:** Portrait eyes follow your cursor movements.
- **Realistic Blinking:** Animated eyes with natural blinking effects.
- **Hair Animation:** Dynamic hair strands move with simulated wind.
- **Breathing Effects:** Subtle body movements create a living portrait.
- **Interactive Effects:** Cursor lighting, ripples, shimmer, and visual effects.
- **Custom Portrait Support:** Upload your own photographs.
- **Dark & Paper Themes:** Switch between dark and light visual styles.
- **PNG Export:** Save your animated portrait's current frame.
- **Privacy Focused:** Images remain on your local device.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project directory:

```bash
cd ASCII-Art-Studio
```

### 2. Run the Project

Open `index.html` in your browser.

You can use Chrome, Firefox, Edge, or Safari.

### 3. Upload Your Photo

- Click **Choose a Photo**.
- Select an image from your computer.
- Alternatively, drag and drop an image onto the page.
- Watch your photograph transform into an animated ASCII portrait.

No installation or build process is required for basic usage.

---

## 🖼️ Create Your Own Permanent Portrait

You can embed your photograph into the project so that your customized portrait loads automatically.

This process requires [Node.js](https://nodejs.org/).

### Step 1: Add Your Photograph

Place your photograph inside the project directory.

Example:

```text
ASCII-Art-Studio/
├── my-photo.jpg
```

### Step 2: Generate Your Portrait

Open the terminal inside the project directory and execute:

```bash
node tools/embed-photo.js my-photo.jpg
```

This generates:

```text
my-portrait.js
```

The generated file contains your embedded photograph and portrait settings.

### Step 3: Configure Your Portrait

1. Open `index.html`.
2. Press `C` on your keyboard.
3. Click the left eye, right eye, and chin.
4. Copy the generated settings.
5. Update the corresponding settings in `my-portrait.js`.

Reload the page to see your customized animated portrait.

**Privacy Notice:** Keep `my-portrait.js` and your personal photographs out of public repositories. Add them to `.gitignore` to prevent accidental uploads.

---

## 🎮 Keyboard Controls

| Key / Action | Function |
|---|---|
| Mouse Movement | Eye tracking, lighting, and visual ripples |
| Click / Tap | Creates interactive ripple effects |
| `C` | Configure eye and face positions |
| `D` | Enable portrait debugging mode |
| `T` | Switch between dark and paper themes |
| `S` | Save the current frame as a PNG |
| `R` | Replay the animation |
| Drag & Drop | Upload another photograph |
| `Esc` | Cancel portrait calibration |

---

## 🎨 Portrait Customization

Portrait settings allow you to control different aspects of the animation.

| Setting | Description |
|---|---|
| `eyes` | Eye positions and dimensions |
| `face` | Face boundary and facial region |
| `wind` | Direction and movement of hair |
| `body` | Clothing and body animation regions |
| `hand` | Hand outline configuration |
| `fingers` | Individual finger positions |

Coordinates use normalized values between `0` and `1`.

- `x: 0` represents the left edge.
- `x: 1` represents the right edge.
- `y: 0` represents the top.
- `y: 1` represents the bottom.

Use the `C` key for calibration and the `D` key to visualize configured regions.

---

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and visual presentation |
| JavaScript | ASCII generation and animation |
| HTML Canvas | Rendering animated ASCII artwork |
| Node.js | Embedding photographs into JavaScript |

---

## 📁 Project Structure

```text
ASCII-Art-Studio/
│
├── tools/
│   └── embed-photo.js
│
├── ascii_animation.js
├── portrait_to_ascii.js
├── index.html
├── style.css
├── README.md
├── LICENSE
│
└── my-portrait.js
```

**File descriptions:**

| File | Description |
|---|---|
| `index.html` | Main application page |
| `style.css` | Application styling and welcome screen |
| `ascii_animation.js` | ASCII rendering, animation, and interactions |
| `portrait_to_ascii.js` | Default portrait settings |
| `tools/embed-photo.js` | Embeds photographs into JavaScript |
| `my-portrait.js` | Generated personal portrait and settings (private) |
| `README.md` | Project documentation |
| `LICENSE` | Project license |

`my-portrait.js` is generated locally and should not be committed to a public repository.

---

## 💡 How It Works

1. **Image Processing:** The uploaded photograph is drawn onto an internal canvas.
2. **Brightness Detection:** Pixel brightness determines which ASCII characters represent different areas of the image.
3. **Character Rendering:** ASCII characters are rendered with colors sampled from the original photograph.
4. **Background Removal:** Background regions are removed or faded to create a seamless portrait.
5. **Animation:** Individual characters receive movement effects to simulate breathing, blinking, and flowing hair.
6. **Interactive Rendering:** Cursor movements, lighting, and ripple effects add depth to the final artwork.

---

## 📸 Tips for Better Results

- Use clear, high-quality photographs.
- Prefer evenly lit portraits.
- Choose images with good contrast between the face and background.
- Head-and-shoulders photographs generally work well.
- Images around 700–1200 pixels wide are sufficient for good results.

---

## 🔐 Privacy

Your photographs are processed locally in your browser.

No external image upload or cloud processing is required for the basic application.

Keep generated personal portrait files and original photographs private when publishing the repository.

---

## 📄 License

This project includes an MIT License. See the [LICENSE](LICENSE) file for details.

---

**Made with creativity and JavaScript ✨**