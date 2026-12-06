# webdev3
Maintainer: ***Michael Hofmair***

##Description 
This repository is Intended to provide my preferred env for developing Webapplications
##Usage 
### as Submodule:
#### Get repository: 
git submodule add git@github.com:mhofma1r/webdev3.git .env
#### init submodule:
git submodule update --init --recursive    

## CHOW development agent

Open the host terminal menu from `.envChow` to start or stop services, launch
Codex, and manage its SSH identity.

```sh
./env-tui
```

**Start services** reuses existing containers. **Stop services** leaves them
available to start again. Start services and provision or import the key
before choosing **Open Codex**. Use the rebuild command below when you need
to apply image changes.

**Rotate SSH key** stages a new Ed25519 key. Add the displayed public key to
CHOW as a second deploy key with write access and confirm in the menu. A
dry-run push with the staged key must succeed before it replaces the active
identity. If the check fails or you defer activation, select **Rotate SSH key**
again to reuse the staged key. After activation, remove the old key from
CHOW in GitLab using the fingerprint shown in the menu.

Run the setup from `.envChow` on the Docker host as the account with UID 1000.
**Before replacing the current web container**, run this command to preserve its
enrolled CHOW SSH identity. If the stack was started with `docker compose -p`,
export the same name as `COMPOSE_PROJECT_NAME` first.

```sh
./ssh-manager --from-web
```

Use `./ssh-manager` for a fresh Ed25519 key. Add the printed public key in
CHOW's GitLab repository settings as a [project deploy key with write access](https://docs.gitlab.com/user/project/deploy_keys/#create-a-project-deploy-key).
Keep direct pushes to protected branches restricted.

The script preserves an existing identity and prints its public key on repeat
runs. It stores the private key in
`${XDG_STATE_HOME:-$HOME/.local/state}/chow-dev/ssh`, outside the checkout. Export
`CHOW_AGENT_SSH_DIR` before both setup and Compose to use a different absolute
directory, for example on a host with separate CHOW checkouts. Back up the
directory as a credential if the Docker host will be replaced.

```sh
docker compose up -d --build web
docker compose run --rm agent
```

The agent shares the web container's network so local previews stay on
`localhost`. Its read-only SSH mount is separate from Apache and the image.
The agent routes CHOW's origin through the pinned SSH host. The existing
`codex-data` and database bind mounts persist across rebuilds.

Use the following read-only check after enrolling a new key.

```sh
docker compose run --rm agent git -C /projectroot ls-remote origin refs/heads/dev
```

If GitLab rotates its SSH host key, verify the new Ed25519 fingerprint against
the [instance configuration](https://gitlab.hofmair.net/help/instance_configuration)
before updating `web/.conf/chow-known-hosts` and rebuilding.
