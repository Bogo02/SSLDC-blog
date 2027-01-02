---
layout: post
title: "Static Site Security Notes"
date: 2026-12-27 10:00:00 +0000
categories: ssdlc security
---

A static blog avoids server-side databases and runtime exploits, but supply-chain and repository hygiene still matter.

- Never commit tokens, API keys, or `.env` files to the repository.
- Review action annotations (such as deprecated Node.js runtimes) and plan upgrades.
- Keep links relative to the project base path so assets resolve cleanly.
