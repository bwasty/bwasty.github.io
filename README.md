# bwasty.github.io

Personal website for Benjamin Wasty, built with Jekyll and hosted on GitHub Pages.

## Live Site

**https://bwasty.github.io**

## Features

- **Portfolio** — Featured projects with live demos (particle-fluids, Perennial, AUM)
- **Graphics in Rust** — Tutorials and tools for learning graphics programming (learn-opengl-rs, vulkan-tutorial-rs, gltf-viewer)
- **GitHub Stats** — Repository list with stars/forks pulled live from GitHub metadata at build time
- **Interests** — Topics and technologies I work with

## Development

```bash
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000

## Custom Domain Setup

The custom domain `benjamin.wasty.de` is currently disabled (DNS zone not configured).

To re-enable it once DNS is working:

1. Create a file named `CNAME` in the repository root with the content:
   ```
   benjamin.wasty.de
   ```

2. Configure DNS at your DNS provider:
   - Add a CNAME record: `benjamin` → `bwasty.github.io`
   - Or for the apex domain, add A records pointing to GitHub Pages IPs

3. After DNS propagates, enable HTTPS in repository Settings > Pages

## License

Content and code: MIT License

Based on [github/personal-website](https://github.com/github/personal-website).
