# AGENTS.md — Engineering Conventions & Constraints

## Scope
Static personal portfolio website for KBTU Software Engineering TSIS #01. Presents verified academic background (KBTU Information Systems, RFMS), completed subjects, personal hobbies (pastry baking, reading, gym, swimming), future career plans, and a GitHub contact link.

## Strict Guardrails
1. **No Fabricated Claims:** Never add unverified awards, fake GPA scores, fictional internships, or third-party testimonials.
2. **Privacy First:** Do not include last name, phone number, home address, personal email, or student ID anywhere in the DOM, comments, or metadata.
3. **Trilingual Parity:** Every user-facing text node, page `<title>`, `<meta name="description">`, and image `alt` attribute must have complete, accurate translations in `kk`, `ru`, and `en` inside `i18n.js`.
4. **Zero Paid Dependencies:** Must run purely on static hosting (InfinityFree) over HTTPS without backend databases or paid external CDNs.

## Code Conventions
- Use semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`).
- Maintain UTF-8 encoding (`<meta charset="UTF-8">`) to render Kazakh Cyrillic extensions (`Ә, Ғ, Қ, Ң, Ө, Ұ, Ү, Һ, І`) properly.
- Keep all external links safe with `target="_blank" rel="noopener noreferrer"`.

## Acceptance Criteria Checklist
- [ ] Language switcher updates `html[lang]`, page title, and all visible strings across `KK`, `RU`, and `EN`.
- [ ] Layout renders cleanly at `375px` (mobile) and `1280px` (desktop) with zero horizontal overflow.
- [ ] All images load with descriptive translated `alt` text and stripped EXIF location metadata.
- [ ] Deployed site loads over HTTPS without console errors or broken links.
