# Kazi Ashraful Alam — Academic Website

A complete Quarto academic website designed for GitHub Pages.

## Requirements

Install Quarto: https://quarto.org/docs/get-started/

Optional local preview:

```bash
quarto preview
```

## Deploy

Create a public GitHub repository named:

```text
ujnarx.github.io
```

Then:

```bash
git init
git add .
git commit -m "Initial website"
git branch -M main
git remote add origin https://github.com/ujnarx/ujnarx.github.io.git
git push -u origin main
```

The included GitHub Actions workflow renders the Quarto site and publishes it to `gh-pages`.

In GitHub:

Settings → Pages → Source → Deploy from a branch → `gh-pages` / root

## Required personalization

Replace:

- `YOUR_EMAIL@example.com`
- Google Scholar URL
- ORCID URL
- `cv/Kazi_Ashraful_Alam_CV.pdf`

The publication metadata has been checked against public scholarly records, but you should still add your preferred final paper links and any missing publications.

## Notes

The `notes/` pages are intentionally included as a starting point for future technical essays.


## Important Quarto HTML note

The custom homepage is intentionally written as one continuous raw-HTML block (without blank lines between HTML blocks). Pandoc/Quarto can otherwise terminate raw HTML blocks at blank lines and reinterpret subsequent tags as Markdown, producing literal HTML text in the rendered page.

## Updating to newer versions


Step 1: Preview Your Changes Locally (Optional but Recommended)

Before sending changes to the live internet, you can test them on your own computer. Open your terminal in your project folder and run:

```bash
quarto preview
```

Step 2: Save Your Raw Code to GitHub (Backup)

Once your changes look good, you should save the updated source code (your .qmd and .css files) to your main branch so you don't lose your work. Run these three commands:

```bash
git add .
git commit -m "Updated teaching page and tweaked CSS"
git push
```

Step 3: Publish the Live Website

Now that your raw code is backed up, tell Quarto to generate the new HTML and push it to the live internet. Run:

```bash
quarto publish gh-pages
```