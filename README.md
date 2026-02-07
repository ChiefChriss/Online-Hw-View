# Homework Viewer

A simple static website to view all your CS 3340 homework assignments in one place—no more opening dozens of Word documents.

## Deploy to Netlify

1. **Option A: Drag & Drop**
   - Go to [app.netlify.com](https://app.netlify.com)
   - Drag and drop this entire folder into the deploy area

2. **Option B: Git**
   - Push this repo to GitHub/GitLab/Bitbucket
   - Connect the repo to Netlify
   - Netlify will auto-detect it as a static site (no build command needed)

## Local

Open `index.html` in a browser, or run a simple server:

```bash
npx serve .
```

Then visit the URL shown (e.g. http://localhost:3000).

## Structure

- `index.html` – Homepage with links to all homework
- `pages/` – Individual homework pages
- `styles.css` – Shared styling
