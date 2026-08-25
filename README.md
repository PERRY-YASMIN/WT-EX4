# Experiment 4: Advanced CSS3 Features

**Web Technology Lab — Semester 5**

A modern, interactive **Tech News Aggregator (TechPulse)** web application designed and built with semantic **HTML5** and **advanced CSS3 properties and selectors**.

---

## 📌 Aim & Objective
To design and implement an interactive web page (**Tech News Aggregator — TechPulse**) utilizing advanced **CSS3** features—specifically `border-radius` (rounded corners), `border-image`, multiple background layers (`background-image`), interactive and validation pseudo-classes (`:hover`, `:focus`, `:required`, `:valid`, `:invalid`), the adjacent sibling combinator (`A + B`), and structural pseudo-classes (`:nth-child(odd/even)`)—to deliver enhanced UI styling, interactive feedback, and responsive presentation.

---

## 🚀 CSS3 Concepts & Features Demonstrated

1. **Rounded Corners (`border-radius`)**
   - Applies clean, curved borders to cards, hero containers, inputs, category badges, and action buttons.
2. **Border Images (`border-image`)**
   - Renders a multi-color gradient border frame (`linear-gradient(...) 20 stretch`) around spotlight article cards.
3. **Multiple Backgrounds (`background-image`)**
   - Stacks multiple comma-separated background layers (semi-transparent linear gradient + high-resolution background image) with `background-size: cover` for enhanced legibility.
4. **Interactive & State Pseudo-Classes**
   - **`:hover`**: Smooth transitions, elevations, and shadow lifts on cursor hover.
   - **`:focus`**: Highlights active input fields with an accent glow and outline ring.
   - **`:required`**: Marks mandatory form fields with a yellow left accent border.
   - **`:valid` / `:invalid`**: Real-time client-side visual validation feedback (green for valid email syntax; red for invalid).
5. **Adjacent Sibling Combinator (`A + B`)**
   - Automatically selects and styles lead paragraphs directly following `<h2>` headings (`h2 + p`) while leaving subsequent paragraphs standard.
6. **Structural Pseudo-Classes (`:nth-child(odd/even)`)**
   - Implements automated alternating "zebra" striping across news table rows and demonstration lists without manual CSS classes.

---

## 📂 File Structure

- [`index.html`](./index.html): Semantic HTML5 markup containing Hero, About, Categories, Spotlight Story, Latest Articles, Sibling Test Box, News Table, CSS Concepts Demo Cards, and Newsletter Form.
- [`style.css`](./style.css): Complete CSS3 stylesheet featuring advanced properties, flexbox, grid, and responsive media queries.
- [`Record Template.docx`](./Record%20Template.docx): Lab record documentation template.

---

## 💻 Tech Stack
- **HTML5** (Semantic elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<table>`, `<form>`, `<footer>`)
- **CSS3** (Border Radius, Border Images, Multiple Backgrounds, Pseudo-Classes, Combinators, Flexbox, Grid, Media Queries)
