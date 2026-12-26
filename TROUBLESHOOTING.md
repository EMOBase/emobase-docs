# Troubleshooting

Start with the CLI, then use the owning checkout's README for stack details:

```bash
emobase status
emobase doctor --live
emobase domain plan
```

For updates, URL changes and cleanup, see [OPERATIONS.md](OPERATIONS.md). For
backups before a destructive fix, see [BACKUP.md](BACKUP.md).

## Common problems

- **A stack is not running**
  - Check `emobase status`, then `cd` to that checkout and read its README for
    log commands.

- **Shared services unreachable**
  - Run `emobase doctor --live`; start infra (`emobase up --only infra`) and
    the portal, which runs Keycloak (`emobase up --only portal`).

- **Uploads fail with `dial tcp <ip>:9200: connect: connection refused` / ES restarts**
  - Usually Elasticsearch memory pressure: it was killed or restarting.
  - Check:
    ```bash
    docker stats --no-stream emobase-infra-elasticsearch
    docker inspect emobase-infra-elasticsearch \
      --format 'RestartCount={{.RestartCount}} OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}'
    docker logs emobase-infra-elasticsearch 2>&1 | grep 'exit code 137'
    ```
  - Fix: keep the default 512m heap and raise the container limit in
    `emobase-infra/.env`:
    ```dotenv
    ELASTICSEARCH_MEM_LIMIT=2g
    ELASTICSEARCH_JAVA_OPTS="-Xms512m -Xmx512m"
    ```
    The container limit also covers non-heap/direct buffers and Lucene cache;
    keep it above the heap. Raise the heap only if `heap_used` is persistently
    near `heap_max`, increasing the container limit alongside it.
  - Run `docker compose up -d elasticsearch` in `emobase-infra`, then
    re-upload files whose jobs failed during the outage.

- **Login redirect loop**
  - `PUBLIC_SERVER` must exactly match the browser URL; `KEYCLOAK_PUBLIC_URL`
    must be the URL the browser uses for Keycloak. `emobase doctor --live`
    reports mismatched origins.

- **Login POST answers `403 Cross-site POST form submissions are forbidden`**
  - The browser's `Origin` does not match the URL the web container derived
    from the forwarded headers.
  - Check that `PUBLIC_SERVER` equals the address in the address bar and that
    the TLS proxy sends `X-Forwarded-Proto: https` and preserves `Host`.
  - Fix `.env` and restart that stack. No allow-list entry or custom image is
    needed.

- **Keycloak redirects to the wrong host**
  - `emobase domain status`; `KEYCLOAK_PUBLIC_URL` must be the portal URL plus
    `/keycloak`.

- **Species login says invalid redirect URI**
  - Add the species origin to its client on the portal (or run
    `emobase domain apply` on the portal host after a URL change); see
    [REALMS.md](REALMS.md).

- **Species site has no data**
  - Portal needs a READY release; species `PORTAL_SERVER` must match the portal
    URL.

- **Diff between checkouts**
  - `emobase doctor` lists the mismatched keys; `--fix --yes` copies the
    authoritative MySQL/network values from infra. Keycloak values come from
    the portal.

- **BLAST `502`**
  - Expected until a release has built BLAST databases; check
    `/blast/searchdata.json`.

- **JBrowse2 empty**
  - The release's JBrowse2 jobs must have completed; check worker logs.

- **`setup-jbrowse2-web` fails with `HTTP 403`**
  - Update the portal checkout; setup downloads the pinned
    `JBROWSE_DOWNLOAD_URL` release instead of querying the rate-limited GitHub
    API.

- **`port is already allocated`**
  - Change `HTTP_PORT` in that checkout (`--http-port` when creating) and run
    `emobase doctor`.

- **Image pull denied**
  - `docker login ghcr.io` with `read:packages`; or make the package public.

- **Directus database missing**
  - `emobase sync`, or `emobase doctor --fix --live`.

- **Directus not initialised**
  - `emobase bootstrap --only species`.

- **Keycloak admin console**
  - `https://<portal>/keycloak/admin/`, using
    `KEYCLOAK_ADMIN`/`KEYCLOAK_ADMIN_PASSWORD` from `portal/.env`.

- **`Realm does not exist` on login**
  - Create the realm/client on the portal first; species do not create realms.
    Check `KEYCLOAK_REALM` against the portal.

- **Portal Keycloak restarts**
  - Infra MySQL must be running; the `keycloak` database is there. Check
    `docker compose logs keycloak` in the portal checkout.

- **Search returns no results after moving to shared Elasticsearch**
  - Check the species `EMOBASE_ES_INDEX_PREFIX` and
    `docker compose logs es-proxy`; indices are `<prefix>-*`.

- **Portal API `500` after first start**
  - Migrations were skipped; `emobase bootstrap --only portal` (without
    `--skip-migrations`).

- **Changed a URL after first start**
  - `emobase domain plan`, then `emobase domain apply`; the issuer change
    forces users to sign in again.

For a throwaway deployment where the URLs changed before any real data
existed, resetting is often simpler than migrating:

```bash
emobase down
# then, in each checkout: docker compose --profile '*' down -v
emobase bootstrap
```

Only do that if you can lose the data.
