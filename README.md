# SSDLC Project Blog

Automated Jekyll blog deployed to GitHub Pages via GitHub Actions.

- **Live site:** https://bogo02.github.io/SSDLC-blog/
- **Workflow:** `.github/workflows/deploy.yml` (`build-and-check` -> `deploy` on pushes to `main`)

## Basic Security Hygiene
- Static artifact deployment with no backend or database.
- No hardcoded secrets or credentials in the repository.
- Known non-blocking CI annotations (such as Node.js 20 action deprecation warnings) are tracked for future cleanup.
