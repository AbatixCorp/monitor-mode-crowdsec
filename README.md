# monitor-mode-crowdsec

A local-first **CrowdSec monitor-only** stack: one CrowdSec engine plus the
`crowdsec-web-ui` dashboard. It is a **lab — it monitors nothing by design.**

- No acquisition targets, no nginx, no bouncer (nothing blocks anything).
- The web UI is bound to exactly one address — this host's ZeroTier IP — and
  nothing is published on `0.0.0.0` or the public internet.
- Everything not ready for real traffic lives in `local/` (gitignored).

## How it is laid out

```
docker-compose.yml   # crowdsec engine + crowdsec-web-ui, web UI bound to ZT_IP
.env.example         # tracked template — copy to .env, edit ZT_IP/ZT_PORT
local/
  policies.yaml      # gitignored — your policies (cp policies.yaml.example)
  hosts.yaml         # gitignored — your host-level config (cp hosts.yaml.example)
  web_ui_password    # gitignored — watcher secret for the web UI
  acquis.d/          # gitignored drop-in directory (mounted into the container)
                     # drop any /etc/crowdsec/acquis.d/*.yaml configs there
```

`.env` (the ZeroTier address and port) and `local/` (policies, hosts,
watcher secret) are both gitignored — editing them never dirties the repo.

## Quick start

```bash
# 1. Configure the local environment
cp .env.example .env          # edit ZT_IP / ZT_PORT / INSTANCE_NAME

# 2. Create the local operational files from the templates
cp local/policies.yaml.example  local/policies.yaml
cp local/hosts.yaml.example     local/hosts.yaml

# 3. Bring up the engine first (the web UI needs a watcher to log in)
docker compose up -d crowdsec

# 4. Register a dedicated read-only watcher and capture its password
(umask 077; set -C
 docker compose exec -T crowdsec sh -ec '
  file=$(mktemp)
  trap "rm -f $file" EXIT
  cscli machines add crowdsec-web-ui --auto -f "$file" >/dev/null
  awk "\$1 == \"password:\" {print \$2}" "$file"
 ' > local/web_ui_password)

# 5. Bring up the web UI
docker compose up -d
```

Open `http://${ZT_IP}:${ZT_PORT}/` (ZeroTier-connected clients only).

## Host-specific acquisition configs

Drop configs for `/etc/crowdsec/acquis.d/` into `local/acquis.d/`. The directory
is bind-mounted read-only into the crowdsec container and is re-read on
restart, so host-specific log sources survive container recreation. The
directory is tracked in this repo (via `.gitkeep`) but its contents are
gitignored — host-specific drop-ins never dirty the repo.

To wire a real log source in, drop a YAML file there matching your datasource
(see the CrowdSec acquisition docs for the exact schema — the built-in docker
datasource is a good fit for services running in Docker), e.g.:

```yaml
version: "1"
source: docker
mode: tail
labels:
  type: docker
container_name:
  - your-container-name
```

Then `docker compose restart crowdsec`.


## Updating policies and hosts

Edit `local/policies.yaml` and `local/hosts.yaml` to update the local
configuration. Both are **gitignored** — changes never dirty the repo.
Restart the stack after editing:

```bash
docker compose restart crowdsec crowdsec-web-ui
```

These files are **documentation for your local setup**. They are not loaded
by the stack — wire them in (or build the wiring) when you are ready to
monitor a real target.

## Stopping / tearing down

```bash
docker compose down
# Full teardown incl. volumes (data loss):
docker compose down -v
```

**Do not wire this stack to production hosts.** The watcher password is not
a production credential. The dashboard defaults to read-only + auth-enabled;
do not loosen it for local convenience.
