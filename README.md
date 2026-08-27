# Archived Static Portfolio — portfolio.raghavdhingra.com

Static HTML snapshot of [Raghav Dhingra](https://portfolio.raghavdhingra.com)'s personal portfolio site. This archive preserves the original markup, assets, and images for reference or static hosting.

Originally exported from the [OS_2_Server](https://github.com/raghavdhingra/OS_2_Server) repository.

## Pages

| File | Description |
|------|-------------|
| `index.html` | Home — about, skills, experience, and contact |
| `projects.html` | Project showcase |
| `blogs.html` | Blog listing |
| `mail.html` | Email contact page |
| `phone.html` | Phone contact page |
| `404.html` | Not found page |
| `500.html` | Server error page |

## Structure

```
├── index.html          # Main portfolio page
├── projects.html
├── blogs.html
├── mail.html
├── phone.html
├── 404.html
├── 500.html
├── assets/             # CSS, resume, profile images, and cached WP assets
└── images/             # Project and portfolio images
```

## Local preview

Serve the directory with any static file server, then open `index.html`:

```bash
# Python
python3 -m http.server 8080

# Node (npx)
npx serve .
```

Then visit `http://localhost:8080`.

## Deployment

This is a plain static site — no build step required. Deploy the repository root to any static host (GitHub Pages, Netlify, Vercel, S3, etc.) with `index.html` as the entry point.

## License

Personal portfolio content © Raghav Dhingra. Third-party assets (WordPress theme, fonts, libraries) retain their respective licenses.
