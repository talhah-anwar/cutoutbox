# Contributing to CutoutBox

Thanks for your interest! CutoutBox is a small, friendly project and a good
place for a first open-source contribution.

## Getting started

1. Fork this repository and clone your fork.
2. Serve the folder with any static server:
   `python3 -m http.server 8000` and open http://localhost:8000
3. Edit `index.html` or `locales.js` and refresh.

There is no build step and no dependencies to install.

## Ways to contribute

- Pick an issue labeled **good first issue** (see also ISSUES.md)
- Translate the interface into your language
- Fix bugs, improve mobile UX or accessibility
- Improve documentation or add a screenshot to the README

## Adding a language

Copy the `en` entry in `locales.js`. Use the language code as the key, write
the language name in that language and set `dir` to `ltr` or `rtl`. Translate
the messages, keeping the keys and placeholders like `{file}` unchanged.
The new language appears in both selectors automatically.

Try a sample photo, change languages in the editor and check that your edits
stay in place. Reload the page to check the language choice is remembered.

## Guidelines

- Keep it simple: vanilla HTML/CSS/JS, no build step, no new frameworks
  without discussing it in an issue first.
- Privacy is a core feature: never add analytics, trackers, or anything
  that uploads user images.
- Test your change in a real browser with a real photo before opening a PR,
  and say in the PR what you tested.
- One change per pull request, with a clear title and description.
- Be kind — see CODE_OF_CONDUCT.md.

## Reporting bugs

Open an issue with: your browser and device, what you did, what you
expected, what happened instead, and (if possible) the image that failed.
