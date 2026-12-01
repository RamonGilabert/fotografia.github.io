# Fotografia

Photographs from travels and experiences, by Ramon Gilabert.

**Website:** https://gilabert.photography/

This repository publishes only the photography gallery. The shared source lives in [ramongilabert.github.io](https://github.com/RamonGilabert/ramongilabert.github.io), which also publishes https://gilabert.design/fotografia/.

## Updating both sites

Make gallery changes in the shared source repository and publish them to its `master` branch. Then update `source.json` here to that exact commit SHA.

The **Publish photography** workflow validates that source, exports the standalone gallery, commits the resulting files into this repository's `public/`, and deploys GitHub Pages. It runs after updates to `source.json` or its workflow, and can also be run manually. Both sites use the same gallery implementation and photographs.

The export changes only the hosting root, canonical and sharing URLs, and the homepage credit. Photography opens at `/`, photographs have permanent `/N` URLs, and print inquiries go to `ramon@gilabert.design`.

GitHub Pages uses **GitHub Actions** and the custom domain **gilabert.photography**.
