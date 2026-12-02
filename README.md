# Week 7 Site Template: STARTER

STAT08008 Web Analytics. Author: James.Fennell

This is a minimal 4-page static site (Home, Product, Category, Blog) for
the Week 7 GA4 deployment lab. Each page's <head> section has a TODO
placeholder marking exactly where the gtag.js snippet belongs.

## What to do

1. Create a free GA4 property and obtain your Measurement ID (see the
   Week07_Deployment_and_Lab_Guide document).
2. Add the gtag.js snippet to the TODO block in EVERY page's <head>
   (index.html, product.html, category.html, blog.html). All four pages
   need the snippet, not only the homepage, so navigation between pages
   is tracked correctly.
3. Deploy via GitHub Pages (default) or run locally (fallback); see the
   lab guide for both sets of steps.
4. Verify events firing in Realtime and DebugView.

No build step is required. This is plain HTML/CSS, openable directly in
a browser or served by any static file server.
