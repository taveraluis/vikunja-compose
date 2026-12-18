# Vikunja with Docker Compose

A small self-hosted Vikunja deployment for personal tasks. The app listens on all host IPv4 interfaces; restrict network access with your firewall as appropriate. The official image provides the web app, SQLite database and built-in MCP server. Cloudflare Tunnel is managed separately; this repository does not create or run a tunnel.

## Prerequisites

- Docker Engine and Docker Compose on a host with persistent storage.
- A DNS hostname and an existing Cloudflare Tunnel whose connector can reach the Docker host.
- An independent backup location for the database, attachments, and secret.

## Configure and start

1. Clone this repository on the deployment host and enter its directory.
2. Copy `.env.example` to `.env`. Set `VIKUNJA_PUBLIC_URL` to your public HTTPS URL, including a trailing slash. Generate a secret locally with `openssl rand -hex 32` and put it in `VIKUNJA_JWT_SECRET`. Keep `.env` private and preserve the secret across restarts. Never commit or share it.
3. Prepare persistent directories. The image runs as UID 1000; ensure that user can write both paths. On a typical Linux host:

   ```sh
   mkdir -p data/db data/files
   sudo chown -R 1000:1000 data/db data/files
   docker compose up -d
   ```

4. Create your first user using the interactive password prompt (substitute your own username and email):

   ```sh
   docker compose exec -it vikunja /app/vikunja/vikunja user create --username YOUR_USERNAME --email YOU@example.com
   ```

   Public registration is disabled. Create additional users with the same command. Never put passwords in command arguments or the repository.
5. Route the public hostname in your **existing** Cloudflare Tunnel to `http://localhost:3456` if the tunnel connector runs on the same host and shares its host network. If `cloudflared` runs in a separate container, its `localhost` refers to that container: use a reachable host address or private network path to the Docker host. Port 3456 listens on all host IPv4 interfaces; host and network firewall rules determine who can reach it directly. Use the same hostname in `VIKUNJA_PUBLIC_URL`. TLS terminates at Cloudflare; protect any traffic between a remote connector and the host. Tunnel setup, credentials, DNS, and access policies are managed outside this repository.
6. Open the HTTPS URL and sign in. The app has no default user. Add your tasks in the UI.

To change the host port, set `VIKUNJA_PORT` in `.env` and update the tunnel origin to match. The port binds to all host IPv4 interfaces. If the port is already in use, choose another.

## Connect Codex with MCP

Vikunja 2.7.0 or newer includes an MCP endpoint. In Vikunja, open **Settings → MCP**, create a token with the permissions needed for task management, and follow its client instructions. Store the token outside the repository; do not paste it into an issue or commit. The endpoint is `https://YOUR_HOSTNAME/api/v2/mcp`. Codex must be able to reach the endpoint, including any Cloudflare Access authentication. Configure an HTTP MCP server in Codex with the token held in an environment variable; consult the [Codex MCP documentation](https://developers.openai.com/codex/mcp/) and [Vikunja MCP guide](https://vikunja.io/help/mcp/). A newly configured connection may require a new session.

## Operations

- `docker compose logs -f vikunja` shows logs; `docker compose down` stops the service without deleting bind-mounted data.
- The pinned image version is intentional. Review [Vikunja releases](https://vikunja.io/changelog/) and upgrade the image after taking and testing a backup.
- Back up both `data/db` and `data/files` together, plus the secret in `.env` using a secure separate secret backup. For a consistent SQLite backup, stop the service before copying them, then restart it. Test restores. Backups contain private task data.
- Email reminders and password-reset emails require separately configured SMTP; this example does not configure a mail server.
- If accessing the app through a tunnel, make sure any Cloudflare Access rules also permit the MCP client; an interactive browser login alone may not work for an MCP client.

See the [official Docker example](https://vikunja.io/docs/full-docker-example/) and [configuration reference](https://vikunja.io/docs/config-options/).
