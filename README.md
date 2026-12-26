# Tijani Uthman, book editor website

A static website: no build step, no installs.

## Folder layout
- Root: the HTML pages, `styles.css`, `site.js`, `contact.js`, `robots.txt`, `sitemap.xml`, `llms.txt`
- `assets/images/`: page images and sample previews
- `assets/pdf/`: the 18 formatting samples and the 10 editing case studies
- `assets/video/`: the client video review
- `content/blog/`: blog posts (edited through the CMS)

## Deploy on GitHub, then Vercel
GitHub's web upload accepts at most 100 files at a time, so upload in two steps:
1. Unzip both zips into the SAME folder. Drag everything EXCEPT the `assets` folder into GitHub (about 36 files, including the hidden `.github` folder) and commit.
2. Drag the `assets` folder into GitHub (93 files) and commit.
3. In Vercel, import the repository. Framework: Other. Build command: empty. Output directory: empty.

## Check after deploying
Open these on your live site. If all load, nothing was missed:
- /assets/pdf/format-the-collector.pdf
- /assets/images/fm-the-collector.jpg
- /formatting.html (all 18 cards show a page image)

## Blog and CMS
Sign in at https://app.pagescms.org with GitHub, pick this repository and edit "Blog posts". The blog pages rebuild automatically within about a minute.

## Before launch
Replace `https://YOUR-DOMAIN.com` with your real domain in all files, then submit `sitemap.xml` in Google Search Console.
