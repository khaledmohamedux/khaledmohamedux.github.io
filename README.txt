KHALED MOHAMED · PORTFOLIO SITE
===============================

A one-page static site. No build step, no framework, no external requests:
open index.html in a browser and it works, or drop the whole folder on any
free static host.


WHAT IS IN THE FOLDER
---------------------
index.html                 the page
styles.css                 all the styling
assets/favicon.svg         the small browser-tab mark
assets/fonts/              Inter (Latin) and IBM Plex Sans Arabic, self-hosted
assets/img/                the three case study preview images (WebP)
assets/pdf/                the three case study PDFs the cards link to
README.txt                 this file


HOW TO PUBLISH IT
-----------------
Any static host works, because every path is relative:

  Netlify Drop   drag this whole folder onto https://app.netlify.com/drop
  Vercel         `vercel` in this folder, or import the folder in the dashboard
  GitHub Pages   push the folder, then Settings > Pages > deploy from branch
  Cloudflare     Pages > Create > direct upload

The site must be uploaded as a folder with index.html at its root, not as the
zip file.


THE CONTACT DETAILS
-------------------
Both are in index.html, in the <ul class="contact__lines"> block near the
bottom of the page, one line each:

  WhatsApp   https://wa.me/201201699430   shown as +20 120 169 9430
  Email      mailto:khaledboost6@gmail.com

To remove either one, delete its whole <li>...</li> line. Nothing else on the
page refers to them, and the header's "Get in touch" button only jumps to the
contact section, so the page still works with one or both gone.


CHANGING A CASE STUDY
---------------------
Replace the file in assets/pdf/ and keep the same filename, or edit the href
on that card in index.html. If the page count or the file size changes, the
text on the card ("Case study PDF · 2 pages · 8.1 MB") is written by hand in
index.html and needs the same edit.

The card images in assets/img/ are 1000 px wide WebP exports of the same case
study sheets. To swap one, export the new sheet at 1000 px wide, keep the same
filename, and leave the width/height attributes in index.html alone.


NOTES
-----
The Dubizzle PDF is 8.1 MB because of the screenshots inside it; the other two
are 1.2 MB and 600 KB. They are linked, never embedded, so the page itself
loads at roughly 640 KB including both fonts and all three preview images.

The page is set in Inter for Latin text and IBM Plex Sans Arabic for the Arabic
wordmark, the same two families the case study sheets use.
