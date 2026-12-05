# Dr. Kamini Singh: academic website

Static site for GitHub Pages. No build step is needed.

## Publish
1. Create a public repository named `<your-username>.github.io`.
2. Upload every file in this folder (all files sit at the top level).
3. Open **Settings → Pages**, set the source to **Deploy from a branch**, and choose `main` / root.
4. After a minute or two the site is live at `https://<your-username>.github.io`.

## Edit
- Each page is a plain `.html` file. Text highlighted in yellow (`<span class="fill">…</span>`) is a placeholder: replace it with your own details and remove the span.
- Colours and fonts are in `style.css`.
- Put your CV at `cv.pdf`.

## Collaboration form
The form on `collaborations.html` works without any setup: on submit it opens the visitor's email app with a prefilled message to kamini.singh@ntu.edu.sg.

To receive submissions directly instead (no email app needed):
1. Create a free form at https://formspree.io and copy its endpoint (looks like `https://formspree.io/f/abcdwxyz`).
2. In `collaborations.html`, find `const FORM_ENDPOINT = "";` and paste the endpoint between the quotes.

## Visitor counter (GoatCounter)
1. Sign up free at https://www.goatcounter.com and pick a code, e.g. `kaminisingh` (your dashboard will be https://kaminisingh.goatcounter.com).
2. Send the code to Claude, or paste this line just before `</head>` in every .html file:
   `<script data-goatcounter="https://YOURCODE.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>`
3. Open your dashboard to see visits, pages, countries and where visitors came from.
