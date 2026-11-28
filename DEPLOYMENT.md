# EMOBase deployment guide

This guide takes an empty Linux server to a working portal and species site
using the `emobase` command. Follow the five deployment steps in order.

`emobase` orchestrates three repositories:

| Repository | What it runs | Default host port |
| --- | --- | --- |
| [`emobase-infra`](https://github.com/EMOBase/emobase-infra) | MySQL and Elasticsearch for all stacks on this server | `9202` (Elasticsearch, loopback only) |
| [`emobase-portal-deploy`](https://github.com/EMOBase/emobase-portal-deploy) | Portal UI, Keycloak, genomics API/workers, JBrowse2, BLAST | `9080` |
| [`emobase-deploy`](https://github.com/EMOBase/emobase-deploy/tree/dev) | Single-species UI and Directus (`dev` branch) | `9090` |

It clones the checkouts, calls each repository's own `init.sh`, and runs their
Compose commands in the right order. Every checkout keeps its own `.env` and
secrets; the CLI never stores or copies them.

On an empty server, prepare with [What you need](#what-you-need) and
[Install the CLI](#install-the-cli), then follow
[Deploy on a server](#deploy-on-a-server).

- Only want a local development environment? Use [DEVELOPMENT.md](DEVELOPMENT.md).
- Do not want the CLI? Use the repository references in [Without the CLI](#without-the-cli).

## Before you start

### What you need

- Linux server with Docker Engine 24+ and Compose v2
- `git` and `python3` (the helper scripts use it)
- Outbound HTTPS to `ghcr.io`, Docker Hub and `quay.io`
- DNS names (or one name plus ports) for the portal and each species site
- For production, a TLS reverse proxy in front of the portal and species ports,
  forwarding `Host` and `X-Forwarded-*`. Keycloak is served by the portal at
  `/keycloak`, so it needs no separate name or port.

Check Docker:

```bash
docker version
docker compose version
```

### Install the CLI

Install the latest stable release:

```bash
curl -fsSL https://raw.githubusercontent.com/EMOBase/emobase-cli/main/install.sh | sh
emobase --version
```

The script detects Linux/macOS and `amd64`/`arm64`, verifies the checksum and
installs `emobase` in `/usr/local/bin` (using `sudo` only when needed). For a
pinned version, a per-user install, the rolling `main` build or a source build
with Go 1.25+, see
[`emobase-cli/INSTALL.md`](https://github.com/EMOBase/emobase-cli/blob/main/INSTALL.md).

## Deploy on a server

Each `create` command prompts for its values and shows the default; press Enter
to accept it. The species code is the only required argument.

Run the steps from a workspace directory you can write to; it will hold the
checkouts. Any path works.

### Step 1: Create the infrastructure

```bash
emobase create infra
```

Clones the `emobase-infra` repository into `infra/` and writes its `.env`,
including a generated MySQL root password. It asks for the shared Docker
network and the loopback Elasticsearch port. Keycloak is not part of infra.

Review the `.env` before the first start: the MySQL password and network name
are read by the other stacks. No realm, database or index is created here.

### Step 2: Set up the portal

Use [2.1](#21-run-the-portal-on-this-server) if this server runs the portal and
its Keycloak. Use [2.2](#22-use-an-existing-remote-portal) if the portal already
runs on another server and this server only hosts species.

#### 2.1 Run the portal on this server

```bash
emobase create portal
```

`emobase create portal` runs the portal `init.sh`, which reads the MySQL
password and network from the sibling `infra/` checkout. The prompts ask for the
nginx port, the public portal URL, the Keycloak admin password, and the portal
realm, client ID and seed user. The portal public URL defaults to the detected
host IP; the Keycloak public URL is derived as `<PUBLIC_SERVER>/keycloak` and is
not asked. Use `--keycloak-public-url` only for an external Keycloak.

The portal owns the Keycloak container. Start it with `docker compose up -d
--wait keycloak` in `portal/`, or let `emobase bootstrap`/`up` start it. When
Keycloak is running, the CLI creates the portal database, realm, client and seed
user. Review `PUBLIC_SERVER`, `HTTP_PORT`, `KEYCLOAK_PUBLIC_URL` and the admin
password, and pin `EMOBASE_GENOMICS_IMAGE` / `EMOBASE_PORTAL_WEB_IMAGE` to a
release tag rather than a moving branch tag.

`PUBLIC_SERVER` must be the exact URL users open, including scheme and host and
without a trailing path, because it is used for redirects and cookies. Any
domain is accepted; no allow-list entry or custom image is required.

#### 2.2 Use an existing remote portal

Do **not** run `emobase create portal` here. This server has `infra/` and
species checkouts only; the portal and its Keycloak are managed on the portal
server. All this server needs is the portal URL, which `create species` stores
as `PORTAL_SERVER`:

```bash
PORTAL_SERVER=https://portal.example.org
```

The species nginx proxies `/blast/` to that URL, so it must be reachable from
this server. Confirm the portal answers before you continue:

```bash
curl -fsS https://portal.example.org/api/genomicsservice/v1/public/versions?status=READY >/dev/null
```

The species realm is created on the portal server, as described in
[3.2](#32-on-a-species-only-server). Continue there.

### Step 3: Create the species

Use [3.1](#31-on-the-portal-server) if a portal checkout exists on this server.
Use [3.2](#32-on-a-species-only-server) on a species-only server.

#### 3.1 On the portal server

```bash
emobase create species Tcas
```

The species code is required. `create species` copies `PORTAL_SERVER` from the
sibling portal checkout and derives `PORTAL_INTERNAL_URL`. It asks for the web
UI port, the public species URL, the Directus database, and the container and
index prefixes. The public URL defaults to the detected host IP.

When a portal checkout exists, `create species` also generates a dedicated
realm (`emobase-tcas`), a client secret and the `coco` password in the species
`.env`. Keycloak does not need to be running yet: `emobase bootstrap` creates
the realm once the portal Keycloak is up. If Keycloak is already running,
`create species` creates the realm immediately.

#### 3.2 On a species-only server

There is no local portal checkout, so create the realm on the portal server
first, or in that server's Keycloak admin UI:

```bash
# on the portal server
emobase keycloak realm create --species Tcas
```

It prints the realm, client ID, client secret and `coco` password. Then create
the species on this server with those values and the remote portal URL from
[2.2](#22-use-an-existing-remote-portal):

```bash
emobase create species Tcas \
  --portal-server https://portal.example.org \
  --public-server https://tcas.example.org \
  --keycloak-realm emobase-tcas \
  --keycloak-client-id emobase-tcas-client \
  --keycloak-client-secret '<client secret>' \
  --coco-password '<seed password>'
```

A remote species does not generate a realm and never calls the Keycloak admin
API; it consumes the realm created on the portal.

The species nginx proxies `/blast/` to `PORTAL_SERVER`, so it must be reachable
from this server.

### Step 4: Bootstrap

```bash
emobase bootstrap
```

On a portal server (2.1/3.1) this runs infra → portal (start Keycloak, create
the portal realm, JBrowse2 setup, migrations, start, smoke test) → each
same-host species (create its realm from the generated credentials, create the
Directus database, initialise, start).

On a species-only server (2.2/3.2) it runs infra → the species only: create the
Directus database, initialise Directus, start the stack and smoke-test it. It
does not create a portal or a realm here; the realm already exists on the
portal.

`--dry-run` prints every command; `--only infra|portal|species|<stack>`,
`--no-pull`, `--skip-setup`, `--skip-migrations` and `--skip-smoke` narrow it. A
stack can be named by species code, checkout name or Compose project, for
example `emobase bootstrap --only Tcas`.

The portal migrations must run before the UI is used; without them the API
returns `500`.

### Step 5: Verify

```bash
emobase status
emobase doctor --live
```

Then in a browser: the portal opens and `/admin/versions` loads; sign-in works on
both sites; the species site loads genomics data from the portal; JBrowse2 opens
from a genome link; BLAST opens (it returns `502` until the first release has
built databases).

On a species-only server, the portal checks apply to the remote portal from
[2.2](#22-use-an-existing-remote-portal); `emobase status`, the species site and
the sign-in checks still run locally.

The portal never calls a species stack; the dependency only runs the other way.

## Before you go live

- [ ] `emobase doctor` reports no errors, and `doctor --live` passes
- [ ] `KEYCLOAK_PUBLIC_URL` and every site URL are final (TLS proxy in place)
- [ ] Image tags are pinned to releases, not moving branch tags
- [ ] `.env` files and the data volumes are covered by a backup plan
- [ ] JBrowse2 and BLAST work after the first release
- [ ] Sign-in works on the portal and on each species site

For updates, URL changes, more species and cleanup, see
[OPERATIONS.md](OPERATIONS.md). For backups, see [BACKUP.md](BACKUP.md).

## Without the CLI

Each repository remains independently deployable. If you prefer to run its
scripts directly, use that repository's own reference instead of this guide:

- [Infra init reference](https://github.com/EMOBase/emobase-infra/blob/main/INIT.md)
- [Portal init reference](https://github.com/EMOBase/emobase-portal-deploy/blob/main/INIT.md)
- [Species init reference](https://github.com/EMOBase/emobase-deploy/blob/dev/INIT.md)
