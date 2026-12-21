# AGENTS.md — prototypowanie/pay-prototyp3d-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-prototyp3d-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/prototyp3d.pl/pay-prototyp3d-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
