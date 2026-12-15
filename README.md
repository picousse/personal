# Pieter Coussement — personal website

My personal site: bio, experience, skills and occasional blog posts.

Built with [Hugo](https://gohugo.io) and the
[Wowchemy / HugoBlox Academic theme](https://wowchemy.com) (Bootstrap-based,
installed as a Hugo module), deployed on Netlify.

## Local development

Requires [Hugo extended](https://gohugo.io/getting-started/installing/)
(>= 0.126) and [Go](https://go.dev) (for Hugo modules).

```bash
hugo server --disableFastRender   # dev server with live reload
hugo --gc --minify                # production build into public/
```

Theme code lives in the Hugo module cache (`hugo mod get/ tidy` to update
`github.com/HugoBlox/hugo-blox-builder/modules/blox-bootstrap/v5`).

## Content

- `content/home/` — homepage widgets (about, skills, experience, posts).
  Widgets prefixed with `.` are deactivated examples kept for reference.
- `content/authors/Pieter/` — my profile (bio, avatar, social links).
- `content/post/` — blog posts.
- `config/_default/` — site configuration (`config.toml`, `params.toml`,
  `menus.toml`, `languages.toml`).
- `data/themes/pc_theme.toml` — color theme.

New post:

```bash
hugo new --kind post post/my-article-name
```

## Deployment

Netlify builds `master` on push (see `netlify.toml`); a GitHub Actions
workflow (`.github/workflows/build.yml`) runs the same build on every PR.

## License

The site content is mine. The underlying theme is MIT licensed
(see `LICENSE.md`, copyright George Cushen / Wowchemy).
