# bettervibe-redirect

A single-purpose GitHub Pages site that redirects the legacy domain
**bettervibe.org** to the current brand domain **[unvibe.org](https://unvibe.org)**.

The org rebranded from `bettervibe` to `unvibe`. The homepage repo's GitHub Pages
custom domain moved to `unvibe.org`, which left `bettervibe.org` unclaimed (a 404).
This repo re-claims `bettervibe.org` (via the `CNAME` file) and serves a
client-side redirect that preserves the requested path, query, and hash.

- `index.html` / `404.html` — identical redirect stubs. `404.html` is what
  actually catches every path, since GitHub Pages serves it for any unknown URL.
- `CNAME` — binds this Pages site to `bettervibe.org`.

DNS for `bettervibe.org` (apex A → GitHub Pages IPs, `www` CNAME) lives in the
`gitops` repo and needs no change — this repo only re-claims the Host at the
HTTP layer.
