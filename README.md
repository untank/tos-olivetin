# OliveTin for TOS 7 · Docker application

TOS 7 Docker application package for [OliveTin](https://olivetin.app/)
(package version `3000.24.0-1`), running the upstream
`jamesread/olivetin:3000.24.0` image. Docker Engine is required.

OliveTin is an open-source web command panel. It turns shell commands,
scripts and automation tasks into buttons that can be triggered from a
browser or API. This package runs a single non-root container, serves the web
UI on host port `18103`, and keeps its configuration under
`DockerAppData/olivetin/config`.

## Package

```text
olivetin_<arch>.tar.gz
├── config.ini
├── olivetin.lang
├── olivetin.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `olivetin`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18103`, protocol `http`
- Web: host `18103` → container `1337`
- Data: `/Volume1/DockerAppData/olivetin/config`
- Container user: `1000:1000` (non-root)

## First start

The first start generates a random administrator password and enables forced
login (`authRequireGuestsToLogin`). The password is written to:

```text
/Volume1/DockerAppData/olivetin/config/initial_admin_password
```

The file is mode `0600`, owned by UID 1000. Read it over SSH, sign in as
`admin` at `http://<NAS>:18103/login`, then keep the password safe. Guests
cannot view or run anything until they sign in.

The generated `config.yaml` contains one harmless `Hello world` action and
the admin user. Add your own actions, scripts and dashboards by editing:

```text
/Volume1/DockerAppData/olivetin/config/config.yaml
```

## Changing the admin password

OliveTin stores only Argon2id password hashes. To generate a new hash:

```bash
curl -sS -H 'Content-Type: application/json' \
  -d '{"password":"your-new-password"}' \
  http://<NAS>:18103/api/PasswordHash
```

Replace the `password:` value for the `admin` user in `config.yaml` with the
returned hash, then restart the container. Keep a backup of the file before
editing.

## Security

OliveTin executes shell commands defined in its configuration. Treat
`config.yaml` as executable code:

- Only add scripts and commands you trust.
- Forced login is enabled by default. Keep it enabled.
- Restrict access to port `18103` to trusted networks or a firewall.
- The web UI is plain HTTP. Put it behind a TLS-terminating reverse proxy
  before exposing it to the internet.
- The container runs as UID 1000 and does not use the Docker socket. Actions
  can only use tools available inside the container.

## Data and backup

Back up `/Volume1/DockerAppData/olivetin/config`. It contains `config.yaml`,
the generated admin password file, sessions and any custom web UI files.
Recreating the container keeps this directory.

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Validation

- x86_64: full lifecycle validation with the final package. First start,
  random admin password generation, forced login, login page, action
  execution, non-root process, stop/start, container recreation and
  configuration/password retention were checked.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream OliveTin is licensed under **AGPL-3.0**. The full license text is in
`LICENSE`. Source code: <https://github.com/OliveTin/OliveTin>. This
repository distributes only the integration files for TOS 7 and does not
modify the upstream application.
