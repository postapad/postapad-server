# Postapad server

Run your own Postapad server so a team can edit the same notes together. This kit starts the server in Docker with HTTPS, and takes about 15 minutes. [한국어](README.ko.md)

> **Not yet tested on a real deployment.** Server 0.1.0 passes the automated tests, but nobody has yet run this kit end to end on a real host, with Caddy or with Tailscale. The steps below may have gaps. If something does not work, please [open an issue](https://github.com/postapad/postapad/issues).

Notes live as plain Markdown files in a folder on your server. Devices sign in with their own keys (no passwords), and each person gets a role per vault: owner, editor or viewer.

## What you need

- A machine with Docker and Docker Compose (a small VPS or a home server is fine).
- One of:
  - **Public HTTPS (Caddy):** a domain name pointing at the machine, with ports 80 and 443 open.
  - **Private (Tailscale):** a Tailscale account with MagicDNS and HTTPS certificates enabled, and an auth key.

## Set up with a domain (Caddy)

1. Get the kit and set your domain.

   ```sh
   git clone https://github.com/postapad/postapad-server.git
   cd postapad-server
   cp .env.example .env
   ```

   Edit `.env` and set `POSTAPAD_DOMAIN` to your domain, for example `postapad.example.com`.

2. Initialise the data volume. This creates the server's keys and `server.toml`. Use the same domain.

   ```sh
   docker compose run --rm server serve init --bind 0.0.0.0:8787 --public-url https://postapad.example.com --trusted-proxy 172.29.80.0/24
   ```

   `--trusted-proxy` names the address range of Caddy (the fixed subnet in `compose.yaml`), so the server tells your people apart by their own addresses instead of seeing everyone as Caddy. Without it one noisy device could lock out everybody. If you change the subnet in `compose.yaml`, change it here too.

   It prints the server **fingerprint**. Keep it: devices check it when they first connect.

3. Start the server.

   ```sh
   docker compose up -d
   ```

4. Check it. This should print JSON with a `fingerprint` that matches step 2.

   ```sh
   curl https://postapad.example.com/v1/info
   ```

## Set up with Tailscale

1. Get the kit, then `cp .env.example .env` and set `TS_AUTHKEY` (and `TS_HOSTNAME` if you like).
2. Initialise with your tailnet address, which looks like `https://postapad.<your-tailnet>.ts.net`:

   ```sh
   docker compose -f compose.tailscale.yaml run --rm server serve init --public-url https://postapad.your-tailnet.ts.net --trusted-proxy 127.0.0.1
   ```

   `--trusted-proxy 127.0.0.1` is right here because the server shares the Tailscale container's network and only Tailscale can reach its loopback address. Do not copy it to a setup where other programs can connect to the server from the same machine.

3. Start it: `docker compose -f compose.tailscale.yaml up -d`
4. From a device on your tailnet, open `https://postapad.your-tailnet.ts.net/v1/info`.

Only devices on your tailnet can reach the server.

## Invite people

Create an invite for a vault. The first invite for a new vault creates the vault and is for its owner, so make that one for yourself.

```sh
docker compose run --rm server serve invite --vault team-notes
```

(With Tailscale, add `-f compose.tailscale.yaml` after `compose`.)

The command prints a code like `K7M2Q-9XH4T` **once**, together with the server address and fingerprint. Send all three to the person joining. In Postapad, they choose to connect to a server and enter the address, check that the fingerprint matches, and type the code.

- A code works once and expires after 10 minutes. Add `--ttl-minutes 60` for longer (up to 7 days).
- Later invites default to the editor role. Choose another with `--role owner`, `--role editor` or `--role viewer`.
- Owners can also create invites and manage members from inside the app.

## Which websites can connect

The server answers web pages only from the Postapad app: the desktop app and the hosted web app (`https://postapad.isaack.dev`). Other websites cannot read `/v1/info` or open a connection, so they cannot probe your server. Phones and computers using Postapad are not affected. If you serve your own copy of the web app, add its address to `allowed_origins` in `server.toml` (see `server.example.toml`); the list you write replaces the default one.

## Your data and backups

Everything is in the `data` volume: `vaults/` (your notes as plain Markdown folders), `keys/` (the server's private keys), `members.json`, `invites.json` and `server.toml`. Back up the whole volume, for example while the server is stopped:

```sh
docker compose stop server
docker run --rm -v postapad-server_data:/data -v "$PWD":/backup alpine tar czf /backup/postapad-data.tar.gz -C /data .
docker compose start server
```

(The volume name starts with the folder name of the kit; `docker volume ls` shows it.) Keep the backup private: it contains the server's keys.

## Messenger inbox (optional)

The server can also run a Telegram bot, so you can send text to your notes from your phone. Add a `[bot]` table to `server.toml` (see `server.example.toml`). You need a bot token from @BotFather and the Telegram user ids that may use it (`allowed_users`). Messages are sealed to your devices, but the bot sees the plaintext when it arrives, so the text passes through your own server and Telegram. Restart the server after the change. If you would rather run the bot on its own, use the standalone kit: https://github.com/postapad/postapad-telegram

## Update

```sh
docker compose pull
docker compose up -d
```

## Troubleshooting

- **`/v1/info` does not answer or the certificate is invalid (Caddy):** check that the domain points at this machine, ports 80 and 443 are open, and `docker compose logs caddy` shows no errors.
- **"set POSTAPAD_DOMAIN in .env":** copy `.env.example` to `.env` and fill it in.
- **A device says the fingerprint does not match:** it is talking to a different server, or the data volume was replaced. Do not continue; compare with the fingerprint from `serve init`.
- **"invite rejected":** the code is wrong, expired or already used. Create a new one.
- **Too many attempts (HTTP 429 / `rate-limited`):** wait an hour, or raise `limits.invite_attempts_per_hour` in `server.toml`.
- **Everyone gets "Too many attempts" together:** the server sees all devices as one address. Check that `trusted_proxies` in `server.toml` is set as in step 2 of your variant (`docker compose run --rm server cat /data/server.toml` shows it), then restart the server.
- **Changed `server.toml`:** run `docker compose restart server`. A misspelled key stops the server with a message naming it.
- **Tailscale variant does not come up:** check `docker compose -f compose.tailscale.yaml logs tailscale`; HTTPS certificates must be enabled for your tailnet and the auth key must not be expired.
- **Permission denied on `/data`:** the server runs as a non-root user (65532). Use the named volume as shown, or `chown 65532:65532` your bind-mounted folder.

The server never logs note text, keys, invite codes or client addresses.
