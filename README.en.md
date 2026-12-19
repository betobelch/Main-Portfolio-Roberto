<div align="center">

# Portfolio (previous version)

**My first personal portfolio: a single page with light and dark themes, skills, projects, experience and a contact form.**

[![Live demo](https://img.shields.io/badge/demo-live-8B5CF6?style=flat-square)](https://betobelch.github.io/Main-Portfolio-Roberto/)
[![Current portfolio](https://img.shields.io/badge/current%20portfolio-Bit%20%26%20Tra%C3%A7o-111111?style=flat-square)](https://any.bittracos.workers.dev)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

[🇧🇷 Português](README.md) · 🇺🇸 English

</div>

> **This is the previous version of my portfolio (2025).** My current portfolio is
> [Bit & Traço](https://any.bittracos.workers.dev), with its code in [betobelch/Bit-Tra-o](https://github.com/betobelch/Bit-Tra-o).
> This repository stays as a record of how my work has evolved.

![Portfolio home page in light theme, with the headline "Olá, eu sou Desenvolvedor Roberto", View Projects and Get in Touch buttons and the previous-version notice](docs/captura.png)

## The problem

Early in my career I needed a single place to show who I am, what I can do and the projects I had published, with an
easy way for recruiters and clients to get in touch.

## The solution

A single-page website in plain HTML, CSS and JavaScript (in Portuguese):

- **Introduction** with a typing effect on the headline.
- **About me**, **skills** (front end, back end, databases, tools, mobile and design) and **experience**.
- **Projects** with links to the demo and the code: [Barbie Dream Stay](https://github.com/betobelch/Barbie-Dream-Stay), [Floricultura](https://github.com/betobelch/Floricultura-Site) and [RetroZone 2000](https://github.com/betobelch/retrozone-2000).
- **Light and dark themes**, remembered by the browser.
- **Contact form** that sends messages through Formspree, with no back end of its own.
- **Responsive layout** with a mobile menu and smooth scrolling.

## Tech stack

HTML, CSS custom properties for both themes, vanilla JavaScript and `localStorage`, and [Formspree](https://formspree.io)
for the form.

## Results

- **Live** at [betobelch.github.io/Main-Portfolio-Roberto](https://betobelch.github.io/Main-Portfolio-Roberto/), with no console errors and no broken links (the favicon pointed to a folder that did not exist and was fixed).
- **No horizontal scrolling** on mobile, checked at 390 px.
- It became the foundation for my current portfolio: Bit & Traço kept the single-page idea with projects and contact, and added case studies with problem, solution and results.

## Running locally

Open `index.html` in a browser. No dependencies.

## Project structure

```
index.html          single page
src/
  CSS/styles.css    styles and light and dark themes
  JS/script.js      theme, menu, typing effect, scrolling and form
  assets/img/       project screenshots and favicon
docs/               screenshot
```

## License

[MIT](LICENSE).

---

<div align="center">

Made by **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>
