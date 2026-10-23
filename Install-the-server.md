# Install the server

This guide runs the Sentinel server on one Linux host with Docker Compose. The
console is served over HTTPS through a Cloudflare Tunnel, so the host opens no
inbound ports.

Examples use `sentinel.example.com`. Replace it with your own name.

## Requirements

- Docker Engine 24 or later, with Docker Compose 2.24 or later
- About 1 GB of RAM free, and 5 GB of disk for the images and the database
- A DNS name in a zone you manage, for example on Cloudflare
- Outbound HTTPS from the host

## 1. Get the code

```bash
git clone https://github.com/alxgls21/ssphere-sentinel.git /opt/ssphere-sentinel
cd /opt/ssphere-sentinel
```

Deploy a reviewed release. Pin the commit or tag you tested, and keep it for
upgrades and rollbacks.

## 2. Create the configuration

```bash
cp .env.example .env
chmod 600 .env
```

Generate three different secrets and put them in `.env` as `DJANGO_SECRET_KEY`,
`AGENT_TOKEN_PEPPER` and `POSTGRES_PASSWORD`:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(50))'
```

Choose `AGENT_TOKEN_PEPPER` before you create any agent. Changing it later
invalidates every agent token.

Then set these values:

```dotenv
DJANGO_DEBUG=false
DJANGO_ALLOWED_HOSTS=sentinel.example.com
DJANGO_CSRF_TRUSTED_ORIGINS=https://sentinel.example.com
SENTINEL_POSTGRES=18
SENTINEL_HTTP_BIND=127.0.0.1
# First start of a new installation only. Remove it after the first start (step 6).
SENTINEL_POSTGRES_INITIALIZE=true
```

## 3. Create the tunnel

In Cloudflare Zero Trust, go to **Networks → Tunnels → Create a tunnel**, choose
**Cloudflared**, and name it. On the install page, copy only the token: the long
value after `--token`. You do not need to run the command the page shows, because
Compose runs the connector.

Store the token in its own file, so the web container never sees it:

```bash
install -m 0600 /dev/null .env.tunnel
printf 'TUNNEL_TOKEN=%s\n' '<tunnel-token>' > .env.tunnel
```

The page's **Continue** button stays disabled until a connector connects. Leave
the page open and continue with step 4. Add the public hostname in step 5.

## 4. Start the stack

Check the database volumes first. The script only reads:

```bash
scripts/postgres-preflight.sh
```

Then start everything with the tunnel overlay. Keep both `-f` options in every
Compose command for this installation, or the tunnel service is removed:

```bash
docker compose -f compose.yml -f compose.tunnel.yml up -d --build
docker compose -f compose.yml -f compose.tunnel.yml ps
```

Wait until `db`, `web`, `proxy` and `alert-engine` show `healthy`. `migrate`
shows `Exited (0)`: it applies nothing by default and that is expected.

## 5. Add the public hostname

Back in the tunnel page, the connector should now be connected. Add a public
hostname:

| Field | Value |
| --- | --- |
| Subdomain | `sentinel` |
| Domain | `example.com` |
| Type | `HTTP` |
| URL | `proxy:8080` |

Use `proxy:8080`, not `web:8000`. The proxy serves the console and forwards the
API to the web service. Cloudflare creates the DNS record.

## 6. Check the installation

```bash
curl -fsS http://127.0.0.1:8000/health/ready/
```

The answer is `{"status": "ok", "database": "ok"}`. Then open
`https://sentinel.example.com` in a browser.

Once the first start has succeeded, remove the `SENTINEL_POSTGRES_INITIALIZE` line
from `.env` and run the Compose command again. From then on, a missing database
volume stops the database instead of creating an empty one:

```bash
docker compose -f compose.yml -f compose.tunnel.yml up -d
```

## 7. Create the first administrator

```bash
docker compose -f compose.yml -f compose.tunnel.yml exec web python manage.py createsuperuser
```

Sign in at `https://sentinel.example.com` with that user name and password.

## Before you add data

Take a database backup before you add servers, agents or alert rules. The backup
commands are in the [operations reference](https://github.com/alxgls21/ssphere-sentinel/blob/main/docs/operations.md).
Keep the `.env` and `.env.tunnel` files in a separate, protected place. Without
`AGENT_TOKEN_PEPPER` every agent token has to be created again.

## Troubleshooting

- **The sign-in page says the account is locked.** The message is the same for an
  unknown user, a wrong password and a locked account, so it cannot reveal which
  user names exist. Check the user name and the password first. Wait a few minutes
  before trying again.
- **`proxy` is unhealthy.** Run `docker compose -f compose.yml -f compose.tunnel.yml logs proxy web`.
  The proxy waits for `web`, so check `web` first.
- **The public address does not answer.** Check that the connector is connected
  in the tunnel page, and that the public hostname points to `proxy:8080`.
