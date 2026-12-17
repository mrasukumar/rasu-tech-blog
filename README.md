# Rasu | Platform Notes

A lightweight, dependency-free Hugo blog. Custom layouts, no external theme or runtime services. Starter text is editable; review the author bio and first post before making them public.

## Publish to GitHub Pages

1. Sign in at github.com, create a public repository named YOUR-USERNAME.github.io (replace YOUR-USERNAME with your GitHub username), with no initial README.
2. Extract this ZIP, preserving the hidden .github directory. Open a terminal in the extracted rasu-tech-blog folder.
3. Edit the baseURL in hugo.toml to https://YOUR-USERNAME.github.io/. The workflow also derives this from Pages configuration.
4. Run:

    git init -b main
    git add .
    git commit -m "Initial technical blog"
    git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
    git push -u origin main

5. Open the repository's Settings > Pages. Set Source to GitHub Actions.
6. Open Actions > Build and deploy blog > Run workflow, select main, and run. Wait for the successful deployment; then visit https://YOUR-USERNAME.github.io/.

## Publish an article

Create a Markdown file in content/posts/ such as my-first-article.md:

    ---
    title: 'My first article'
    date: 2026-12-17
    description: 'A short summary'
    topics: ['Kubernetes']
    draft: false
    ---
    ## Introduction

    Write the article here.

Commit and push to main, or edit the file using GitHub's web editor and commit. A new deployment starts automatically. Use draft: true for unpublished work. Public repositories expose source including drafts, so do not commit confidential content.

Place images in static/images and reference them with relative URLs or Hugo page bundles. For local preview, install Hugo and run hugo server -D, then visit http://localhost:1313.

## Custom domain (optional)

Configure your purchased domain in Settings > Pages and set its DNS records using GitHub's official documentation. Do not add a domain you do not control.

Reference: https://docs.github.com/en/pages
