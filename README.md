# GharDekho (GharDhundo Indore)

GharDekho (operating as **GharDhundo Indore**) is a highly interactive, premium, and fully responsive web application for exploring verified real estate properties in Indore. It caters to students, families, and professionals looking for flats, PGs, rooms, houses, and bungalows with zero hidden charges.

---

## 🌟 Key Features

- **Indore-Centric Property Discovery:** Curated listings across prime Indore localities, including Vijay Nagar, Palasia, Bhawarkuan, Scheme 54, Nipania, MR 10, and Rau.
- **Dynamic Property Filtering:** Instantly filter properties by type (Flats, Rooms/PGs, Houses, Bungalows), locality, and budget range with real-time DOM updates.
- **Student Budget Planner:** A dedicated interactive tool that calculates monthly PG/Room expenses, food costs, and utilities to help students plan their stay.
- **Interactive EMI Calculator:** Live tool to estimate monthly home loan installments based on property price, down payment, interest rate, and tenure.
- **RERA Verification badges:** Direct visual indicators of RERA-registered properties for safety and compliance.
- **Mobile-Responsive UI:** Optimizations for mobile viewports (down to 360px), including a compact sticky navigation bar with a direct dial call action, full-width responsive grids, and clean action button layouts.
- **Social Media Reel Mode:** Integrated vertical video view (`reel.html`) with assets (voiceover audio, scripts, and editing guides) for sharing listing highlights on Instagram and YouTube Shorts.

---

## 🛠️ Technology Stack

- **Frontend:** Semantic HTML5, Vanilla CSS3 (custom layouts, smooth gradients, responsive media queries), Modern Vanilla JS (state management, filtering logic, and interactive calculators).
- **Assets:** Optimized local images and voiceover audio guides (`reel-voiceover.mp3`).
- **Dependencies:** None. Run entirely client-side for ultra-fast load times and static hosting compatibility.

---

## 🚀 How to Run Locally

You can launch the site by opening `index.html` directly in any web browser, or by serving the files using a lightweight local web server:

### Python
```bash
python3 -m http.server 8000
```

### Node.js (http-server)
```bash
npx http-server -p 8000
```

Once running, navigate to `http://localhost:8000` to view the application.

---

## 📂 Project Structure

- `index.html` — Main landing page, interactive map placeholders, property listings, and calculation widgets.
- `reel.html` — Social-media-style listing highlight slider.
- `reel-script.md` & `reel-editing-guide.md` — Reference guides for creating real estate marketing reels.
- `hero-indore.jpg` & `prop-*.jpg` — Verified property cover images.
- `reel-voiceover.mp3` — Audio voiceover file for the reel mode.
