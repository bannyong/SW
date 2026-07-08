[README.md](https://github.com/user-attachments/files/29813321/README.md)
# S&W × Informatica MDM — Discovery Presentation

Informatica MDM discovery presentation site for Smith & Williamson, built for deployment via GitHub Pages.

## Pages

| File | Audience | Description |
|------|----------|-------------|
| `index.html` | Navigation hub | Landing page with S&W branding and links to both decks |
| `customer.html` | S&W technical team | 8-slide customer-facing presentation (3456×1994px optimized) |
| `internal.html` | Informatica/SFDC account team | Speaker notes, discovery quotes, objection handling |

## Deploying to GitHub Pages

1. Push this repo to GitHub (ensure the default branch is `main`)
2. Go to **Settings → Pages**
3. Under **Source**, select **GitHub Actions**
4. Push a commit to `main` — the workflow at `.github/workflows/deploy.yml` will build and deploy automatically
5. Your site will be live at `https://<your-org>.github.io/<repo-name>/`

## Viewing Locally

Open any HTML file directly in a browser — no build step required. All CSS, JS, and SVGs are self-contained inline.

For best results, view at **3456 × 1994px** (or zoom out to fit your screen — the presentations scale correctly with browser zoom).

## Navigation

- Arrow keys (← →) or on-screen buttons to navigate between slides
- Dot indicators show current slide position and are clickable
