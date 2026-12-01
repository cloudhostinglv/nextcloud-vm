# nextcloud-vm

Setup files for the Nextcloud VM from CloudHosting.lv: one customer, one virtual machine,
with Nextcloud, Nextcloud Office, a database, a cache and HTTPS configured out of the box.

The installer clones this repository into `/opt/nextcloud-vm`. On the first boot,
`nextcloud-firstboot.service` runs `firstboot.sh`, which generates the internal passwords,
starts the stack, waits for Nextcloud to install itself and turns on Nextcloud Office. Then
open `https://vps-12-34.cloudhosting.lv` (your VM's hostname, see below) and log in as
`admin` with the password from your welcome email.

The first boot downloads about 2 GB of images and waits for Nextcloud's installer, so it
takes several minutes.

## What runs

Everything runs in Docker, as defined in `docker-compose.yml`:

| service | image | role |
|---|---|---|
| `app` | `nextcloud:34-apache` (34.0.6) | Nextcloud |
| `cron` | same image, `/cron.sh` | Nextcloud background jobs, every 5 minutes |
| `db` | `postgres:18` (18.7) | database |
| `redis` | `redis:8-alpine` | file locking and cache |
| `collabora` | `collabora/code:26.04.6.2.1` | Nextcloud Office (Collabora Online), served under `/office` |
| `caddy` | `caddy:2.11-alpine` | HTTPS with a Let's Encrypt certificate, renewed automatically |

Every image is pinned by digest, so the VM runs exactly the versions in this repository.
Nextcloud is on major version 34, the version that Nextcloud's own stable and production
update channels offer (December 2026). The stack started on 33; a VM installed then moves to
34 with the nightly update, one major step, as described under Updates.

## Ports

Only Caddy is reachable from the internet:

| port | use |
|---|---|
| 80 | Let's Encrypt HTTP-01 validation and the redirect to HTTPS |
| 443 | Nextcloud and Nextcloud Office |

The database, Redis, Collabora and Nextcloud's own web server sit on an internal Docker
network and publish no ports.

## Hostname

If `NC_DOMAIN` in `.env` is empty, the first boot derives the hostname from the third and
fourth octets of the VM's primary IPv4 address: an address ending in `.12.34` gives
`vps-12-34.cloudhosting.lv`. That name points at the VM, and Caddy uses it for the
certificate. Nextcloud Office runs on the same hostname, under `/office`.

## Passwords

`.env` in `/opt/nextcloud-vm` (mode 0600, not tracked by git) holds:

* `NC_ADMIN_USER` and `NC_ADMIN_PASSWORD`: written by the installer. The password is the
  one in your welcome email.
* `DB_PASSWORD`, `REDIS_PASSWORD` and `COLLABORA_ADMIN_PASSWORD`: generated on the VM by
  `firstboot.sh` on the first boot. They are not stored in this repository.

Nextcloud reads `NC_ADMIN_PASSWORD` only on the very first start, so changing it in `.env`
later has no effect. Change the admin password in Nextcloud's personal settings, or with:

```bash
docker compose exec -u www-data app php occ user:resetpassword admin
```

## Administration

There is no separate control panel for this VM. Users, apps, sharing and Office settings
are in Nextcloud itself: log in as `admin` and open Administration settings. On the VM's
shell:

```bash
cd /opt/nextcloud-vm
docker compose ps
docker compose logs -f app
journalctl -u nextcloud-firstboot.service   # what happened on the first boot

# occ, the Nextcloud admin command line
docker compose exec -u www-data app php occ status
docker compose exec -u www-data app php occ app:list
```

## Updates

`nextcloud-update.timer` runs `updater/update.sh` every night at 03:00, plus a random delay
of up to 6 hours. The script fetches `main` from this repository. If it has changed, it
resets the checkout to it, pulls the images and runs `docker compose up -d`, which recreates
the containers that changed. Because the images are pinned by digest, a VM changes version
only when a new digest is committed here.

Before updating, `update.sh` checks the incoming `docker-compose.yml` and refuses the update,
keeping the current version running, in two cases:

| change | why it is refused |
|---|---|
| Nextcloud skips a major version (33 to 35) | Nextcloud upgrades one major version at a time; `occ upgrade` refuses a jump. |
| PostgreSQL changes major version (18 to 19) | The official image does not run `pg_upgrade`, so a new major needs a dump and restore. |

A single Nextcloud major step (33 to 34) is allowed: the image runs `occ upgrade` itself
when it starts on an older installed version.

Nextcloud is upgraded by changing the image pin in this repository; the official image
disables Nextcloud's built-in web updater.

```bash
systemctl start nextcloud-update      # run the update now
journalctl -u nextcloud-update        # what the last run did, including a refusal
systemctl list-timers nextcloud-update
```

## License

The stack is built from open-source projects, each under its own license: Nextcloud Server
(AGPL-3.0), Collabora Online CODE (MPL-2.0), PostgreSQL, Redis and Caddy. The scripts and
configuration in this repository are published by CloudHosting.lv so you can see how your
VM is set up; no separate license file is included.
