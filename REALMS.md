# Keycloak realms

EMOBase runs one Keycloak per portal. It is not part of `emobase-infra`.

- `emobase-portal-deploy` runs the Keycloak container, served by the portal
  nginx at `/keycloak`.
- Keycloak stores its data in the `keycloak` database in `emobase-infra` MySQL.
- The portal owns the Keycloak admin credentials and creates every realm.
- Species stacks consume an existing realm; they never create one.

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

## Create a species realm

Do this on the portal host, or in the Keycloak admin UI, before deploying the
species. With the CLI:

```bash
emobase keycloak realm create --species Tcas
```

It asks for the realm, species origin and client ID. With `--species Tcas` the
defaults are `emobase-tcas`, the species public URL (or
`https://tcas.<portal host>`), and `emobase-tcas-client`. The client secret and
`coco` password are generated and printed.

`portal/scripts/create-realm.sh` is the lower-level fallback.

The script creates the realm, a confidential client with standard flow and the
given origin, and a `coco` seed user. It prints the values the species needs:

```dotenv
KEYCLOAK_PUBLIC_URL=https://<portal>/keycloak
KEYCLOAK_REALM=emobase-tcas
KEYCLOAK_CLIENT_ID=emobase-tcas-client
KEYCLOAK_CLIENT_SECRET=...
COCO_USERNAME=coco
COCO_PASSWORD=...
```

Pass the client secret and seed password to `emobase create species` (or to the
species `init.sh`). The species `.env` stores no admin credentials.

### Share an existing realm

To let a species use a realm that already exists, for example
`emobase-portal`, add the species origin to that realm's client:

```bash
emobase keycloak realm add-origin \
  --realm emobase-portal \
  --client-id emobase-portal-client \
  --origin https://tcas.example.org
```

The client secret and seed password stay unchanged.

Then create the species with the portal realm, client, secret and seed
credentials. Using the same realm means the same user pool and login session.

## What a species stores

```dotenv
KEYCLOAK_PUBLIC_URL=https://<portal>/keycloak
KEYCLOAK_INTERNAL_URL=          # empty: use the public URL
KEYCLOAK_REALM=emobase-tcas
KEYCLOAK_CLIENT_ID=emobase-tcas-client
KEYCLOAK_CLIENT_SECRET=...
COCO_USERNAME=coco
COCO_PASSWORD=...
```

- `KEYCLOAK_PUBLIC_URL` is the browser-facing issuer; the client's redirect
  URIs must include the species origin.
- `KEYCLOAK_INTERNAL_URL` is optional. Empty is correct for a remote portal;
  Compose then uses the public URL.
- There is no realm mode and no admin credential in the species `.env`.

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
