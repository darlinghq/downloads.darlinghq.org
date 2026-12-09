# downloads.darlinghq.org

A static file browser for Darling's public OCI Object Storage bucket
(`darlinghq`, namespace `frkl6trjljgg`, `eu-frankfurt-1`). The page lists the
bucket from the browser (the bucket API sends CORS headers) and links every
file straight to `objectstorage.eu-frankfurt-1.oraclecloud.com`, so this site
serves only `index.html`.

Pushing to `main` deploys to GitHub Pages via `.github/workflows/pages.yml`.

If a folder contains a `README.md` (or `README.markdown`, `README`,
`README.txt`), it is fetched and shown below the listing. Markdown is rendered
by a small built-in renderer that escapes all raw HTML and only keeps
http(s), mailto and relative links; relative links resolve against the
current folder (`sub/` opens a folder, `file.tar.xz` downloads).
