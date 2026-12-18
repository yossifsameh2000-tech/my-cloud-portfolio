# My Cloud Portfolio — Yossif Sameh

A personal static portfolio website hosted on **GitHub Pages** and deployed automatically through **GitHub Actions** whenever changes are pushed or merged to `main`.

## Live Site

https://yossifsameh2000-tech.github.io/my-cloud-portfolio/

## Sections

- **About Me:** Brief intro about my studies in AI and Cybersecurity at Horus University, plus core technical skills.
- **Projects:** Selected work including MA'AT, Horus University Telegram Bot, AI Code Vulnerability Scanner, and CPU Scheduling Simulator.
- **Contact:** Direct email and GitHub profile links.

## Architecture & Automatic Deployment

![Architecture Diagram](architecture.png)

Every push to `main` triggers `.github/workflows/deploy.yml`:
1. `actions/checkout@v4` pulls the repository files.
2. A CI check step (`test -f index.html`) stops the run if the main page is missing.
3. `actions/configure-pages@v5`, `actions/upload-pages-artifact@v4`, and `actions/deploy-pages@v4` publish the static site directly to GitHub Pages.

## Why GitHub Pages Instead of a VM?

1. A portfolio is static HTML and CSS, so it does not need a full Linux OS, backend runtime, or SSH maintenance.
2. GitHub manages uptime, HTTPS, and automatic publishing via GitHub Actions, saving setup time and security effort.
3. GitHub Pages is free for a public repository, whereas a cloud VM bills continuously even when nobody visits the site.

## Cost and Clean-Up Note

- **Free services used:** GitHub Pages hosting and GitHub Actions minutes are free for public repositories.
- **What could cost money:** Running an Azure Virtual Machine (billed hourly plus storage even when idle), leaving a GitHub Codespace running beyond the 120 free core-hours per month, or buying a custom domain.
- **Clean-up done:** Stopped and deleted the temporary Codespace used for earlier labs, with no paid Azure VMs or resource groups left active.

## Running Locally

Open `index.html` directly in any web browser. No build tools or external packages are required.
Verified automatic deployment via pull request.
