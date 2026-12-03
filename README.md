# Anton Sitnikov — Engineering Portfolio

This repository hosts the bilingual portfolio website for Anton Sitnikov.

## Publish the site

1. Download the ready-to-publish archive from the project handoff.
2. In this repository, select **Add file → Upload files**.
3. Upload the archive as a single file named exactly:
   `Anton_Sitnikov_GitHub_Ready.zip`
4. Commit the upload to the `main` branch.
5. The GitHub Actions workflow in `.github/workflows/deploy.yml` will extract the site and deploy it to GitHub Pages.
6. Open **Actions** and wait for **Publish portfolio to GitHub Pages** to complete successfully.
7. The expected site address is:
   https://antonsitnikov5023-AI.github.io/anton-sitnikov-portfolio/

## Repository layout after deployment

The archive contains:
- `index.html` — bilingual portfolio page
- `style.css` — responsive styling
- `script.js` — language switcher and project galleries
- `assets/` — optimized project photographs
- `Anton_Sitnikov_CV_English.pdf` and `Anton_Sitnikov_CV_Russian.pdf` — downloadable CVs

The archive is extracted during deployment into the published site; the ZIP itself is not served as the website.

## Notes

- City Life is shown once, reflecting the continuation from YIT GROUP to ETALON GROUP.
- The English level is stated as A2–B1.
- Project photographs and project names should only be published where disclosure is permitted.
