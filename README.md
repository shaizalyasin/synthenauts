# Synthenauts live demo link

`https://shaizalyasin.github.io/synthenauts/` is the fixed address in our pitch QR code.
`index.html` forwards it to the current live demo, which runs on our laptop behind a Cloudflare
quick tunnel. The tunnel's address changes whenever it restarts, so `ours/demo_tunnel.py` in the
team repo rewrites `index.html` and pushes it each time; GitHub Pages serves the new address about a
minute later.
