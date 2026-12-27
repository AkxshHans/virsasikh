VIRSA SIKH HISTORY MUSEUM

Open:    unzip the folder, then double-click index.html.
Host:    upload everything in this folder. index.html must be at the top level.
         No build step is needed. Works on Vercel, Netlify, Cloudflare or cPanel.

Edit (all in index.html):
  PICS   the pictures, their sizes and descriptions
  COLS   the six rooms and their 48 stories
  TIME   the timeline
  hello@virsa.example is a sample email address. Replace it.

js/offline-images.js holds copies of the pictures for opening the site by
double-click. A hosted site never loads it. If you change a picture in the
images folder, the hosted site shows it, but this file keeps the old copy.
