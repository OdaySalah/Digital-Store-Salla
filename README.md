Salla Starter Theme (Minimal)
=============================
This is a minimal starter Salla Theme scaffold (HTML + Liquid + CSS) intended
as a starting point for building a real theme you can publish via Salla Partners.

Contents
- theme.liquid                : main layout
- sections/header.liquid
- sections/footer.liquid
- sections/hero.liquid
- templates/index.liquid
- templates/product.liquid
- templates/collection.liquid
- snippets/product-card.liquid
- assets/styles.css
- assets/script.js
- assets/logo.svg
- twilight.json               : theme metadata / settings (example)
- package.json                : dev metadata

How to use
1. Unzip the package, open the folder.
2. Edit files and add your assets.
3. Install Salla CLI (if not already): npm install -g @salla.dev/cli
4. For local preview (CLI may use different commands depending on version):
   salla theme:serve
   or
   salla theme preview
5. Link to GitHub and publish via Salla Partners Portal.
