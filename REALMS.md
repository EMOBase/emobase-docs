# Keycloak realms

EMOBase runs one Keycloak per portal. It is not part of `emobase-infra`.

- `emobase-portal-deploy` runs the Keycloak container, served by the portal
  nginx at `/keycloak`.
- Keycloak stores its data in the `keycloak` database in `emobase-infra` MySQL.
- The portal owns the Keycloak admin credentials and creates every realm.
- Same-host species generate their realm credentials in `.env`; bootstrap
  creates the realm on the portal.
- Remote species consume a realm created explicitly on the portal.

A species `.env` has no realm mode. A realm may be used by one site or by
several; Keycloak is the source of truth for its clients and origins.

## Portal realm

`emobase create portal` writes:

```dotenv
KEYCLOAK_PUBLIC_URL=https://<portal>/keycloak
KEYCLOAK_INTERNAL_URL=http://keycloak:8080/keycloak
KEYCLOAK_REALM=emobase-portal
KEYCLOAK_CLIENT_ID=emobase-portal-client
KEYCLOAK_CLIENT_SECRET=...
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=...
COCO_USERNAME=coco
COCO_PASSWORD=...
```

When the portal Keycloak is running, the CLI creates the portal realm, client
and seed user, with `PUBLIC_SERVER` as the first origin. The admin console is at:

```text
https://<portal>/keycloak/admin/
```

Use `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD` from `portal/.env`, or the
credentials in the Keycloak admin console.

## Same-host species

When the workspace has a portal checkout, `emobase create species Tcas`
generates a dedicated realm in the species `.env`:

```dotenv
KEYCLOAK_REALM=emobase-tcas
KEYCLOAK_CLIENT_ID=emobase-tcas-client
KEYCLOAK_CLIENT_SECRET=...
COCO_USERNAME=coco
COCO_PASSWORD=...
```

Keycloak does not need to be running at that point. `emobase bootstrap` starts
the portal Keycloak and creates the realm/client/origin from those values
before it starts the species. If Keycloak is already running, `create species`
creates the realm immediately.

To use the portal realm instead, pass its realm/client/secret/`coco` values
from `portal/.env` to `create species`.

## Remote species

On a species-only server there is no local portal checkout. Run the command on
the portal host: it creates the realm, client or user when they are missing.
The command needs the portal checkout, its Keycloak container and the admin
credentials, so start infra and the portal there:

```bash
# on the portal host
emobase up --only infra
emobase up --only portal
emobase keycloak config-species Tcas \
  --origin https://tcas.example.org --print-create
```

The species argument sets the realm and client defaults. The origin is always
explicit: these commands run on the portal host and never read a local species
checkout.

```text
Realm:          emobase-tcas
Client ID:      emobase-tcas-client
Species origin: --origin <species public URL>
Coco username:  coco
```

Use the URL users actually open, for example `https://tcas.example.org`. A
same-host species created with `emobase create species` configures its own
realm and does not need these commands.

It prints what it found for the realm, client and user before asking about the
password, then creates whatever is missing. An existing client keeps its
secret; the species origin is added when missing. For an existing user it asks
whether to reset the password:

- **Yes**: enter a new password, or leave it empty to generate one, then print it.
- **No**: keep the password and print `COCO_PASSWORD=********`.

Use `--print-env` to print only the block for the species `.env`:

```dotenv
KEYCLOAK_PUBLIC_URL=https://<portal>/keycloak
KEYCLOAK_REALM=emobase-tcas
KEYCLOAK_CLIENT_ID=emobase-tcas-client
KEYCLOAK_CLIENT_SECRET=...
COCO_USERNAME=coco
COCO_PASSWORD=...
```

`config-species` is safe to rerun on an existing installation. `realm create`
remains for an explicit new realm and refuses an existing one unless
`--rotate-secret` is passed.

With `--print-create`, the command also prints a ready-to-run
`emobase create species ...` line with the generated values. Copy that line to
the species server.

Then create the species with those values:

```bash
emobase create species Tcas \
  --portal-server https://portal.example.org \
  --keycloak-realm emobase-tcas \
  --keycloak-client-id emobase-tcas-client \
  --keycloak-client-secret '<secret>' \
  --coco-password '<password>'
```

`portal/scripts/create-realm.sh` is the lower-level fallback.

### Inspecting existing realms

`config-species` is the only documented setup path; it creates what is missing
without rotating existing values. To read realm, client or user names, use the
portal Keycloak admin console. If the names differ from the species defaults,
pass them explicitly:

```bash
emobase keycloak config-species Tcas \
  --realm <realm> \
  --client-id <client-id> \
  --coco-username <user> \
  --origin https://tcas.example.org
```

Do not reset a password that a running old stack still uses; pass
`--coco-password '<value>'` to choose a known value instead.

### Share an existing realm

To let a species use a realm that already exists, for example
`emobase-portal`, add the species origin to that realm's client:

```bash
emobase keycloak realm add-origin \
  --realm emobase-portal \
  --client-id emobase-portal-client \
  --origin https://tcas.example.org
```

`add-origin` requires the realm to exist and keeps the client secret and seed
password unchanged. Neither command generates a client secret for an existing
realm by default.

Then create the species with the portal realm, client, secret and seed
credentials. Using the same realm means the same user pool and login session.

## Species coordinators and portal uploads

A community coordinator (coco) may need two accounts: one in the species realm
to sign in to the species site, and one in the portal realm to upload data
through the portal. Provision both with one command on the portal host:

```bash
emobase keycloak add-coordinator Tcas --email jdoe@example.org
```

The species realm defaults to `emobase-tcas`; pass `--realm` for a shared or
custom realm. The command always creates the account in both realms, using the
email as the Keycloak username in each. If both realms are the same, it creates
one account.

The email is required because emobase-genomics records the token's `email`
claim as the uploader in its audit fields. Both accounts start with the same
**temporary** password. Keycloak asks the coordinator to choose a new password
at first sign-in in each realm, so the initial value is only for delivering the
accounts. New users receive the realm default role, which is what the genomics
upload API requires; no extra Keycloak roles are granted.

Existing accounts are never reset implicitly. If the user already exists in
either realm, the command stops. Pass `--reset-password` to set a new shared
temporary password, or pass `--password '<value>'` to set a known one. `--yes`
skips the email and password prompts, so pass `--email` in unattended runs.

## What a species stores

```dotenv
KEYCLOAK_PUBLIC_URL=https://<portal>/keycloak
KEYCLOAK_INTERNAL_URL=http://host.docker.internal:<portal-port>/keycloak
KEYCLOAK_REALM=emobase-tcas
KEYCLOAK_CLIENT_ID=emobase-tcas-client
KEYCLOAK_CLIENT_SECRET=...
COCO_USERNAME=coco
COCO_PASSWORD=...
```

- `KEYCLOAK_PUBLIC_URL` is the browser-facing issuer; the client's redirect
  URIs must include the species origin.
- `KEYCLOAK_INTERNAL_URL` is the address containers use for discovery. A
  same-host `create species` derives it from the portal `HTTP_PORT` as
  `http://host.docker.internal:<port>/keycloak`; leave it empty for a remote
  portal, where Compose falls back to the public URL.
- There is no realm mode and no admin credential in the species `.env`.

### Seed password

`COCO_PASSWORD` is the permanent seed password for the realm. It is stored in
the `.env` of every checkout that uses the realm, so treat it as a secret. If
the stored value no longer works, restore it on the portal host with
`emobase credential reset <stack>`; on a species-only host without Keycloak
admin access, reset it in the Keycloak admin console.

The seed user is created with placeholder email and profile names so Keycloak
does not stop the first login at `VERIFY_PROFILE`. Sign in with the username
`coco`, not the placeholder email.

`emobase credential show` reports `temporary` while Keycloak still requires a
password change; it leaves the state blank otherwise.

## Client requirements

A species client must be:

- confidential (`Client authentication` on);
- standard flow enabled;
- allowed to redirect to `https://<species>/*` (the `/api/auth/callback/...`
  and `/ibb/directus` paths are covered by the wildcard);
- allowed as a web origin for `https://<species>`;
- assigned the `openid`, `profile`, `email` and `offline_access` scopes.

## Cleanup

Keycloak realms are not deleted by `emobase prune` or `emobase species remove`.
They are managed on the portal host.

For a realm used by one species, remove its client first, then delete the realm
only after confirming no other site uses it. Export it before deleting:

```bash
docker exec emobase-portal-keycloak /opt/keycloak/bin/kcadm.sh \
  export -r emobase-tcas --file /tmp/emobase-tcas.json
```

For a shared realm, never delete the realm; remove only the species client and
its origin. Every Keycloak realm has built-in clients (`account`, `admin-cli`,
`realm-management`, …), so “no clients” is not a valid test. Check the
remaining clients and their redirect origins, and the users/roles that would be
lost.

## Changing the Keycloak URL

`KEYCLOAK_PUBLIC_URL` is the OIDC issuer. Changing it changes the issuer for
every realm and invalidates existing sessions.

```bash
emobase domain plan  --auth https://<portal>/keycloak
emobase domain apply --auth https://<portal>/keycloak
```

`domain` must run where the portal Keycloak is reachable; it updates the portal
`.env`, the species `.env` files and the realm origins. On a remote species
host it cannot update Keycloak — run it on the portal host or use the admin
console. Old origins are left in place; remove them manually if the change is
permanent.

## Related references

- [Deployment guide](DEPLOYMENT.md)
- [Operations](OPERATIONS.md)
- [Portal init reference](https://github.com/EMOBase/emobase-portal-deploy/blob/main/INIT.md)
- [Species init reference](https://github.com/EMOBase/emobase-deploy/blob/dev/INIT.md)
