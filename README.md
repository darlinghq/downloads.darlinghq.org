# downloads.darlinghq.org

A static file browser for Darling's public OCI Object Storage bucket
(`darlinghq`, namespace `frkl6trjljgg`, `eu-frankfurt-1`). The page lists the
bucket from the browser (the bucket API sends CORS headers) and links every
file straight to `objectstorage.eu-frankfurt-1.oraclecloud.com`, so this site
serves only `index.html`.

Pushing to `main` deploys to GitHub Pages via `.github/workflows/pages.yml`.
