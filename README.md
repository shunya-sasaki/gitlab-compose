# GitLab Compose

![GitLab](https://img.shields.io/badge/GitLab-fc6d26?logo=gitlab&labelColor=gray&logoColor=white)

Docker Compose configuration for GitLab, a self-hosted Git service.

## 📦 Requirements

- Docker

## ⚙️ Setup

SSH for GitLab is passed through the host's sshd on port 22.
The host user `gitlab` is used for this.

### Create user for gitlab

Create a new user named `gitlab`:

```sh
sudo adduser gitlab
```

Add the user `gitlab` to the `docker` group to allow it to run Docker commands:

```sh
sudo usermod -aG docker gitlab
```

> [!WARNING]
> Members of the `docker` group are effectively root on the host.

### Add gitlab shims on the host

_/usr/local/bin/gitlab-keys_

```sh
#!/bin/sh
# Called by sshd as AuthorizedKeysCommand. Args: %u %k
exec docker exec -i -u git gitlab \
    /opt/gitlab/embedded/service/gitlab-shell/bin/gitlab-shell-authorized-keys-check \
    gitlab "$1" "$2"
```

_/usr/local/bin/gitlab-shell_

```sh
#!/bin/sh
# Login shell for the host 'gitlab' user; runs the forced command inside the container.
exec docker exec -i -u git \
    --env SSH_ORIGINAL_COMMAND="$SSH_ORIGINAL_COMMAND" \
    gitlab sh "$@"
```

Set the `gitlab` user login shell to the gitlab shim:

```sh
sudo usermod -s /usr/local/bin/gitlab-shell gitlab
```

Run the following command to make the shims executable:

```sh
sudo chmod 755 /usr/local/bin/gitlab-keys /usr/local/bin/gitlab-shell
```

### SSH passthrough setup

_/etc/ssh/sshd_config_

```diff
+ Match User gitlab
+     AuthorizedKeysCommandUser gitlab
+     AuthorizedKeysCommand /usr/local/bin/gitlab-keys %u %k
+     AuthorizedKeysFile none
+     PasswordAuthentication no
+     PermitTTY no
+     X11Forwarding no
+     AllowAgentForwarding no
+     AllowTcpForwarding no
```

Validate the config and reload sshd:

```sh
sudo sshd -t && sudo systemctl reload ssh
```

### Test SSH

After adding your public key in GitLab (**User settings > SSH Keys**):

```sh
ssh -T gitlab@<SSH_DOMAIN>
# Welcome to GitLab, @<username>!
```

Clone URLs look like `gitlab@<SSH_DOMAIN>:<group>/<repo>.git`.

### Fist login

You have to login as `root` at first.
To get the initial root passward, run the following command at host machine.

```sh
docker compose exec app cat /etc/gitlab/initial_root_password
```

## 🚀 Usage

## 📚 Reference

## 📄 License

MIT License
