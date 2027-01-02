---
layout: post
title: "CI/CD Pipeline Basics for Static Blogs"
date: 2026-12-20 10:00:00 +0000
categories: ssdlc cicd
---

Automating builds in GitHub Actions removes manual uploads and keeps deployments reproducible from `main`.

- Build and verify artifacts in CI before publishing to GitHub Pages.
- Keep `GITHUB_TOKEN` permissions scoped to what the workflow actually needs.
- Check workflow logs after pushes so silent regressions do not slip through.
