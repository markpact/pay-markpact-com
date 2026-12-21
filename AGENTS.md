# AGENTS.md — markpact/pay-markpact-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-markpact-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/markpact.com/pay-markpact-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
