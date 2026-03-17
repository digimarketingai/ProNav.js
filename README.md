<div align="center">

# 🧭 ProNav.js

### The Declarative HTML Site Framework

**Build complete, professional multi-page websites with zero CSS, zero JavaScript, and one script tag.**

[![Version](https://img.shields.io/badge/version-1.1-blue.svg)](#)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](#license)
[![Size](https://img.shields.io/badge/size-~6KB_gzip-orange.svg)](#)
[![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](#)

---

</div>

## What is ProNav.js?

ProNav.js is a **single JavaScript file** that transforms simple, declarative HTML attributes into a fully styled, responsive, multi-page website — complete with navigation, animations, interactive maps, contact forms, and theming.

You write **semantic HTML with `pn=""` attributes**. ProNav handles everything else: styles, layout, responsive design, page routing, icons, maps, and transitions.

```html
<!-- This is a complete website. Seriously. -->
<!DOCTYPE html>
<html lang="en">
<head>
    <title>My Site</title>
    <script src="pronav.js"></script>
</head>
<body theme="blue">

<nav pn="nav" brand="My|Site">
    <a to="home" icon="home">Home</a>
    <a to="about" icon="user">About</a>
</nav>

<section pn="page" name="home" active>
    <div pn="hero" title="Hello World" subtitle="Built with ProNav.js"></div>
</section>

<section pn="page" name="about">
    <div pn="heading">About Us</div>
    <div pn="card">We make things simple.</div>
</section>

<div pn="footer">© 2026 My Site</div>

</body>
</html>
