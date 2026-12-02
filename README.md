# Personal Portfolio Website — TSIS #01 (Software Engineering)

A minimalist, responsive, trilingual (Kazakh, Russian, English) personal portfolio website built through a documented vibe-coding engineering workflow.

## Project Overview
- **Author:** Aziza (B.Sc. Information Systems, KBTU | RFMS Alumna)
- **Live URL:** `https://[YOUR_SUBDOMAIN].freedev.app`
- **Tech Stack:** Semantic HTML5, Vanilla CSS3 (Custom Properties, Grid/Flexbox), Vanilla JavaScript (ES6+ client-side i18n)
- **Supported Languages:** Kazakh (`kk`), Russian (`ru`), English (`en`)

## Repository Structure
```text
├── index.html                    # Semantic HTML5 single-page structure
├── styles.css                    # Responsive mobile-first stylesheet
├── i18n.js                       # Trilingual translation dictionary (KK/RU/EN) and state controller
├── README.md                     # Project overview, setup, and licensing documentation
├── AGENTS.md                     # AI agent conventions, constraints, and acceptance criteria
├── LICENSE                       # MIT License for source code
├── diagrams/
│   ├── sequence_diagram.mmd      # Editable Mermaid source for language switching flow
│   └── component_diagram.mmd     # Editable Mermaid source for system architecture
└── assets/
    └── images/
        ├── cake-1.jpg            # Original author-owned baking photograph
        └── cake-2.jpg            # Original author-owned baking photograph
```

## Local Preview
No build step or package manager is required. Open `index.html` directly in any modern browser or serve locally via Python:
```bash
python3 -m http.server 8080
```

## Licensing & Asset Attribution
- **Source Code:** MIT License (Author: Aziza).
- **Photographs (`assets/images/*.jpg`):** All rights reserved by the author; original photographs of homemade cakes taken by the student.
- **Icons:** Custom inline SVG icon (CC0 / MIT).
