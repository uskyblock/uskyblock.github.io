# uskyblock.github.io

Publishes the uSkyBlock website, https://uskyblock.org, with GitHub Pages. `https://uskyblock.github.io/` redirects
there.

The site's source is [`docs/` in the plugin repository](https://github.com/uskyblock/uSkyBlock/tree/master/docs): an
Astro site that reads the plugin's own files at build time. Edit it there; its README explains how to build and
preview it.

This repository holds only the publishing: `.github/workflows/publish.yml` checks out the plugin repository's
`master` with its full history and tags, builds `docs/`, checks its links and deploys the result. It runs on a push
to `main`, by hand, and when the plugin repository reports a change to a file the site reads (the `docs-updated`
dispatch).
