# fadhlidev.github.io

Personal portfolio of **Fadhli Syaifullah** — fullstack developer (Node.js, Go, Java, React).
Live at <https://fadhlidev.github.io>.

Plain HTML + CSS, no build step, no framework, no dependencies.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: hero, experience, projects, skills, writing, contact |
| `styles.css` | Theme tokens (light/dark) and layout |
| `fadhli-syaifullah-resume.pdf` | Downloadable CV |
| `og-image.jpg` | Social share card (1200x630) |
| `sitemap.xml`, `robots.txt` | SEO |
| `blog.html`, `post.html` | Redirects to <https://www.fadhlidev.web.id> |
| `.archive/` | Previous version of the site |

## Local preview

```sh
python -m http.server 8000
```

## Dark mode

Theme follows the OS by default and is overridable via the header toggle; the choice is
stored in `localStorage` under `theme` and applied before first paint to avoid a flash.

## Updating content

Edit `index.html` directly. If experience or projects change, also refresh the
`application/ld+json` block in `<head>` so structured data stays accurate.
