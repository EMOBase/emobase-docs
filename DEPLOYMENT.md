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
  forwarding `Host` and `X-Forwarded-*`.

Check Docker:

```bash
docker version
docker compose version
```

### Install the CLI

Install the latest stable release:

```bash
curl -fsSL https://raw.githubusercontent.com/EMOBase/emobase-cli/main/install.sh | sh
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

### Step 2: Set up the portal and Keycloak

Use 2.1 if this server runs the portal and its Keycloak. Use 2.2 if the portal
runs on another server.

#### 2.1 Run the portal on this server

```bash
emobase create portal
```

It needs the sibling `infra/` checkout and asks for the nginx port, public
portal URL, Keycloak admin password, and realm/client/seed user. The Keycloak
URL is derived as `<PUBLIC_SERVER>/keycloak`; pass `--keycloak-public-url` only
for an external Keycloak.

`PUBLIC_SERVER` must be the exact URL users open, without a trailing path.
`emobase bootstrap` or `emobase up` starts Keycloak and creates the portal
database, realm, client and seed user.

#### 2.2 Create the species realm on a remote portal

On the portal server:

```bash
emobase keycloak config-species Tcas --print-create
```

Enter the species origin when prompted. Keep the printed realm, client, secret
and `coco` password for Step 3.

Before creating the species here, confirm this server can reach the portal:

```bash
curl -fsS https://portal.example.org/api/genomicsservice/v1/public/versions?status=READY >/dev/null
```

### Step 3: Create the species

```bash
emobase create species Tcas
```

With a local portal checkout, this generates the realm, client, secret and
`coco` password in the species `.env`. Keycloak does not need to be running yet;
`emobase bootstrap` creates the realm.

On a species-only server, run the `emobase create species` command printed in
2.2. It includes the portal URL, realm and credentials. If you did not keep it,
the equivalent is:

```bash
emobase create species Tcas \
  --portal-server https://portal.example.org \
  --public-server https://tcas.example.org \
  --keycloak-realm emobase-tcas \
  --keycloak-client-id emobase-tcas-client \
  --keycloak-client-secret '<client secret>' \
  --coco-password '<seed password>'
```

A remote species consumes the realm and does not call the Keycloak admin API.

### Step 4: Bootstrap

```bash
emobase bootstrap
```

On a portal server (2.1) this runs infra → portal (start Keycloak, create
the portal realm, JBrowse2 setup, migrations, start, smoke test) → each
same-host species (create its realm from the generated credentials, create the
Directus database, initialise, start).

On a species-only server (2.2) it runs infra → the species only: create the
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
[2.2](#22-create-the-species-realm-on-a-remote-portal); `emobase status`, the
species site and the sign-in checks still run locally.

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
