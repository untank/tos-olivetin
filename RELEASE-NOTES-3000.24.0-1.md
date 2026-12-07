# OliveTin 3000.24.0-1 for TOS 7

TOS 7 Docker application package (four files) for
[OliveTin](https://olivetin.app/), an open-source web command panel that
turns shell commands and scripts into web buttons.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `olivetin_x86_64.tar.gz` | `a7c8d42bfb2330220178d43ccb23c403df3b0d63ca8d19264dfaf568ffe7812a` |
| aarch64 | `olivetin_aarch64.tar.gz` | `bb065475a4c80ee551f55597a589bfea8a922a034a16c8b2226607ec3cc00894` |

## Details

- Upstream image: `jamesread/olivetin:3000.24.0` (Docker Hub,
  `linux/amd64` and `linux/arm64`), manifest list digest
  `sha256:fc4c6cc4df8875393a66fc44a25eb1eb681f195f13a034fb9c60376a21035652`
- `application_type`: `docker`; `compose_project`: `olivetin`; `depend`: `["DockerEngine"]`
- Web UI: host `18103` → container `1337`
- Container user: `1000:1000` (non-root)
- Data: `/Volume1/DockerAppData/olivetin/config` → `/config`

## First start and authentication

On the first start the package generates a random administrator password,
enables forced login (`authRequireGuestsToLogin`) and writes a starter
`config.yaml` with one harmless `Hello world` action. The password is stored
at:

```text
/Volume1/DockerAppData/olivetin/config/initial_admin_password
```

The file is mode `0600`, owned by UID 1000. Read it over SSH and sign in as
`admin` at `http://<NAS>:18103/login`. Guests cannot view or run anything
while forced login is enabled.

OliveTin executes shell commands defined in `config.yaml`. Only add trusted
scripts and keep access to port `18103` restricted. The web UI is plain HTTP,
use a TLS reverse proxy before exposing it to the internet.

## Validation

- x86_64: full lifecycle validation with the final package. First start
  generated the admin password and forced-login config, the web UI and
  `/readyz` returned HTTP 200, the process ran as UID 1000, admin login
  returned `{"success":true}`, the `Hello world` action ran with exit code 0,
  and a guest action request was rejected with HTTP 403 `login is required`.
  Stop/start and container recreation were checked, and the configuration and
  admin password were retained.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream OliveTin is licensed under **AGPL-3.0**. Source:
<https://github.com/OliveTin/OliveTin>. The full license text is included in
this repository as `LICENSE`. This package distributes only the integration
files for TOS 7 and does not modify the upstream application.
