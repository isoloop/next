# next

Serves the preview site, [next.isoloop.dev](https://next.isoloop.dev): the Isoloop site, docs and examples built on the latest preview release (`x.y.z-next.N`).

There's no source here. The one workflow, *Deploy preview*, calls the deploy workflow of [isoloop/web](https://github.com/isoloop/web) with `preview: true` and a web ref, and deploys the result to this repo's GitHub Pages. It runs when a `next-v<version>-<build>` tag (`next-v0.2.0-1`) is pushed on web's `main`: web's release workflow starts it with that tag. It can also be run by hand to re-run a deploy, with web's `main` as the default ref. The decisions are in isoloop/web's [ADR 0007](https://github.com/isoloop/web/blob/main/docs/adr/0007-site-preview.md).

For the current release, see [isoloop.dev](https://isoloop.dev).
