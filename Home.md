# Welcome to the Debug Diaries Wiki

This wiki is where I jot down extra details, tips and trivia that don't fit in the main README. Think of it as the director's commentary to the museum.

## How the automation works

Behind the scenes, GitHub Actions runs a pipeline that builds every folder in `activities/`. The `build-all.mjs` script looks at each folder; if it finds a `package.json` with a `build` script it runs it, otherwise it just copies the files. Then `make-index.mjs` generates the index page and writes it to `public/index.html`. The deploy step publishes the `public` folder to GitHub Pages.

If you're curious, have a look at `.github/workflows/pages.yml` in the repo.

## Tips for adding exercises

- Keep folder names short and descriptive; they become part of the URL and the page title.
- Use lowercase and dashes instead of spaces.
- If you're building with a tool like Vite or React, set up a `build` script in your `package.json` and make sure it writes to a `dist` folder.
- For static pages, an `index.html` is all you need.

## Fun stuff

Occasionally I hide jokes or easter eggs in the code or commit messages. If you spot them, feel free to open an issue and claim your bragging rights.
