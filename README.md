# becomingstronger.io

Source of https://becomingstronger.io, served by GitHub Pages. The `CNAME` file
sets the domain. DNS is on Cloudflare: `@` and `www` are DNS-only CNAME records
to `becomingstronger.github.io`. Old github.io links redirect to the new domain.

## Editing the site

`python3 tools/edit.py` starts a local click-to-edit server at
http://127.0.0.1:5026/ (or open "Site Editor" from /Applications). Pick a
page, click any text, type, Save (⌘S), then Publish; publish commits and
pushes, and GitHub Pages redeploys in about a minute. Saves splice the exact
bytes of the edited text back into the source file, so the hand-written HTML
never gets reflowed. Dynamic content (charts, the blog list) is hidden in
edit mode; edit those in the page source.
