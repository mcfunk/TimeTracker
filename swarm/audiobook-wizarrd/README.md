# AudioBook Wizarrd in the swarm

[AudioBook Wizarrd](https://github.com/moritzfrey95-beep/audiobook-wizarrd) (GPL-3.0) is a self-hosted companion for
Audiobookshelf: it compares your series with the Audible catalogue, shows missing and upcoming volumes, and can search
and download through Prowlarr, SABnzbd or qBittorrent. FastAPI backend, Vue frontend, SQLite in `/data`, port 8790.

`stack.yml` runs the upstream image in Swarm for a first look, with importing into the library turned off.

## Deploy

```sh
docker node update --label-add abw=true <node>    # the node that keeps the data volume
docker stack deploy -c stack.yml abw
docker service logs -f abw_abw
```

Open `http://<any-node>:8790` and the setup wizard creates the first admin. On a headless node:
`docker exec -it $(docker ps -qf name=abw_abw) abw-admin create <name>`.

## Optional: connect Audiobookshelf / Prowlarr / SABnzbd

Keys can go into the setup wizard, or into Swarm secrets:

```sh
printf %s "<key>" | docker secret create abs_api_key -
```

Then add a top-level `secrets:` block (`abs_api_key: {external: true}`) and `secrets: [abs_api_key]` on the service.
Do the same for `prowlarr_api_key` and `sab_api_key`. To reach those services by name, attach the stack to their overlay
network (see the comment at the end of `stack.yml`).

## Differences from upstream `compose.yaml`

- Prebuilt image instead of `build:`, because Swarm can't build.
- `PUID`/`PGID` instead of `user:`, so the entrypoint takes ownership of the new volume.
- No host bind mounts (library, downloads, plugins): add them once you want ABW to import, and set `ABW_IMPORT_ENABLED=1`.
- One replica, pinned to a labelled node, because the SQLite volume is local to that node.

## Using a fork

1. Fork on GitHub (this session couldn't create a repository in the account).
2. In the fork, push a tag `vX.Y.Z` that matches `__version__` in `backend/abw/__init__.py`. Its `release.yml` then
   publishes `ghcr.io/<you>/audiobook-wizarrd:latest`.
3. Deploy with `ABW_IMAGE=ghcr.io/<you>/audiobook-wizarrd:latest docker stack deploy -c stack.yml abw` (with
   `--with-registry-auth` if the package is private).
