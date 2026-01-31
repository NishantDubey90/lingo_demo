# Lingo.dev Localization Demo

This project demonstrates automated localization using Lingo.dev and GitHub Actions.

## Problem
Manually translating application text is slow and error-prone.

## Solution
We integrated Lingo.dev into CI so translations are generated automatically on every code change.

## How it works
1. English strings are stored in `messages.en.json`
2. GitHub Actions runs Lingo.dev
3. Translated files are generated and committed automatically

## Tech Stack
- Lingo.dev
- GitHub Actions (CI/CD)
- JSON localization files

## Demo
Check the Actions tab to see localization run automatically.
