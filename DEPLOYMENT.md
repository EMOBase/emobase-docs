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

The steps below are the same for one server that runs the portal and species,
and for a species-only server (skip step 2).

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

### Step 2: Create the portal (skip on a species-only server)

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

`PUBLIC_SERVER` must be the exact URL users open: scheme, host (and a
non-standard port if used), with no path. `init.sh` strips a trailing slash, but
it cannot correct a path such as `/portal`. The value is used for redirects and
cookies. Any domain is accepted; no allow-list entry or custom image is
required.

### Step 3: Create the species

The species stack **consumes** a Keycloak realm; it never creates one. Create
the realm and client on the portal first, then plug the returned credentials
into the species checkout.

#### 1. Create a realm for the species on the portal

For a realm used only by this species:

```bash
cd portal
./scripts/create-realm.sh \
  --realm emobase-tcas \
  --origin https://tcas.example.org \
  --client-id emobase-tcas-client
```

`--origin` must be the exact browser origin of the species site (scheme and
host, no path). It becomes the client's redirect and web origin. The script
creates the realm, a confidential client and a `coco` seed user, and prints:

```text
Client secret: <KEYCLOAK_CLIENT_SECRET>
Seed user:     coco / <COCO_PASSWORD>
```

Keep both values for the next step.

To reuse the portal realm instead of a new one, add the species origin to the
existing `emobase-portal-client`, keeping its current secret and seed password:

```bash
./scripts/create-realm.sh \
  --realm emobase-portal \
  --origin https://tcas.example.org \
  --client-id emobase-portal-client \
  --client-secret "$(grep '^KEYCLOAK_CLIENT_SECRET=' .env | cut -d= -f2-)" \
  --coco-username "$(grep '^COCO_USERNAME=' .env | cut -d= -f2-)" \
  --coco-password "$(grep '^COCO_PASSWORD=' .env | cut -d= -f2-)" \
  --keep-password
```

Then use the portal realm, client, secret and `coco` password for the species.

#### 2. Create the species with the realm credentials

```bash
cd ..
emobase create species Tcas \
  --public-server https://tcas.example.org \
  --keycloak-realm emobase-tcas \
  --keycloak-client-id emobase-tcas-client \
  --keycloak-client-secret '<client secret>' \
  --coco-username coco \
  --coco-password '<seed password>'
```

The species code is required. `create species` copies `PORTAL_SERVER` from the
sibling portal checkout and derives `PORTAL_INTERNAL_URL`; it asks for the web
UI port, the public species URL, the Directus database, and the container and
index prefixes. The public URL defaults to the detected host IP.

- The browser-facing Keycloak URL defaults to the portal's
  `KEYCLOAK_PUBLIC_URL`. Pass `--keycloak-public-url` only for an external
  Keycloak.
- `KEYCLOAK_INTERNAL_URL` stays empty, so containers use the portal URL.
- The realm, client secret and seed password are **not** generated by the
  species stack. A missing value is an error.

On a species-only server there is no sibling portal, so pass
`--portal-server https://portal.example.org` and the Keycloak values created on
the portal. The species nginx proxies `/blast/` to the portal, so
`PORTAL_SERVER` must be reachable from this server.

### Step 4: Bootstrap

```bash
emobase bootstrap
```

Runs infra → portal (start Keycloak, create the portal realm, JBrowse2 setup,
migrations, start, smoke test) → each species (Directus database, initialise,
start). `--dry-run` prints every command; `--only
infra|portal|species|<stack>`, `--no-pull`,
`--skip-setup`, `--skip-migrations` and `--skip-smoke` narrow it. A stack can be
named by species code, checkout name or Compose project, for example
`emobase bootstrap --only Tcas`.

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

On a species-only server, confirm the remote portal answers:

```bash
curl -fsS https://portal.example.org/api/genomicsservice/v1/public/versions?status=READY >/dev/null
```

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
