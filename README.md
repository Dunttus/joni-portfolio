# Joni Hakala - IT Portfolio Website
[External link to hosted site dunttus.com](https://dunttus.com)
Personal portfolio website. The site features a professional dark mode aesthetic inspired by cybersecurity environments (HackTheBox), CSS Grid layouts, and optimized Javascript-driven image galleries. Site mapping script for robots.txt: [dunttus/webhosting-scipts/generate_sitemap.sh](https://github.com/Dunttus/webhosting-scripts/blob/main/generate_sitemap.sh)

## Features

* **Modern Dark UI:** Custom CSS variables for consistent dark mode styling.
* **Responsive Design:** Fully responsive layouts using CSS Grid and Flexbox (Mobile/Tablet/Desktop).
* **Project Randomizer:** The homepage project cards are shuffled randomly on every page refresh using a Fisher-Yates algorithm.
* **Lazy Loading:** All images utilize `loading="lazy"` for high performance.
* **Sub-Projects:**
    * **Patterns Gallery:** A generated grid displaying 100 seamless textures.
    * **AI Backgrounds:** Test image gallery with a hover overlay and "Copy Prompt" functionality.
* **Linux Cheat Sheet:** A formatted text file (`komentoja.txt`) linked directly for quick reference.

## 📂 Visual Tree View

This structure is required for all links and scripts to function correctly.

```text
├── index.html            # Main Portfolio Homepage
├── generic.html          # Contact Page
├── style.css             # Master Stylesheet (Used by all pages)
├── README.md             # This file
├── komentoja.txt         # Linux Commands Reference
├── robots.txt         # Linux Commands Reference
│
├── images/               # Main Portfolio Images
│   ├── Joni_Hakala.jpg
│   ├── favicon.ico
│   ├── webptomp4.jpg
│   ├── winoptimizer.jpg
│   ├── ai_backgrounds.jpg
│   └── portfolio01.jpg ... portfolio09.jpg
│
├── patterns/             # "Omat kuviotaustat" Project
│   ├── index.html        # Patterns Gallery Script
│   └── images/
│       ├── dunttus_patterns_1.jpg ... 100.jpg  (Thumbnails)
│       └── full_images/
│           └── dunttus_patterns_1.jpg ... (Full 4K)
│
└── ai-backgrounds/       # "AI Backgrounds" Project
    ├── backgrounds.html  # AI Gallery Script (with prompts)
    └── images/
        ├── ai_bg_1.jpg ... 25.jpg        (Thumbnails)
        └── full_images/
            └── ai_bg_1.jpg ... 25.jpg    (Full 4K)
