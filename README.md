# CodeCheck AI Landing Page

Public landing page for **CodeCheck AI**.

CodeCheck AI is an early-stage product concept for improving how informatics and programming assignments are checked. The idea is to help educators and learning programs review technical work with faster feedback, more consistent evaluation, and better scalability as submission volume grows.

This repository contains the public static website used to present the project, communicate the product direction, and support early validation while the MVP is in development.

## Project status

- Landing page live
- Product concept validation in progress
- MVP in development

The site is intentionally simple and deployable as a static project.

## Stack

- `index.html`
- `styles.css`
- `script.js`

No framework, no build step, and no backend.

## What the site communicates

The landing page is designed to explain:

- what CodeCheck AI is
- who it is for
- what problem it aims to solve
- how the product concept works at a high level
- why faster and more consistent checking matters in technical education
- that the product is still early and the MVP is not fully launched yet

## Run locally

You can open `index.html` directly in a browser, but serving it locally is recommended.

Example with Python:

```bash
cd codecheck-ai-landing
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Deploy to GitHub Pages

Because the site is fully static, it can be deployed directly from the repository root.

1. Create a GitHub repository for the project.
2. Push the contents of this folder to the repository.
3. Open the repository on GitHub.
4. Go to `Settings` -> `Pages`.
5. Under `Build and deployment`, choose `Deploy from a branch`.
6. Select your main branch, usually `main`.
7. Choose the root folder: `/ (root)`.
8. Save and wait for GitHub Pages to publish the site.

The published URL will look like:

```text
https://your-username.github.io/your-repository/
```

## Notes

- This repo is for the public landing page only.
- The product itself is still in progress.
- The messaging is intentionally early-stage and does not claim fake traction, partnerships, or launch status.

## Contact

`hello@codecheck-ai.com`
