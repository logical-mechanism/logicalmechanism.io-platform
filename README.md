# Logical Mechanism Website

Use `./webserver.sh` to run a local html web server for development.

## Publishing research

1. Save the public PDF in `research/` with a stable filename such as `paper-title.pdf`. The docs update script replaces `docs/`, so keep papers separate.
2. Run `./webserver.sh` and open `http://localhost:8000/research/paper-title.pdf` to preview it.
3. Commit the PDF and push or merge it into `main`. DigitalOcean App Platform automatically deploys the repository root.

After deployment, share `https://www.logicalmechanism.io/research/paper-title.pdf` or use `href="/research/paper-title.pdf"` on the site. Keep the filename unchanged to preserve shared links.
