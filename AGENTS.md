# Agent SSH Setup

You are an AI coding agent. When the user asks you to get SSH access to a Linux server, follow these steps yourself, end to end. Do **not** ask the user to copy or paste a public key anywhere.

Only run this against a server the user explicitly owns or has authorized you to access.

## 1. Collect inputs

Ask only for what you do not already have:

| Value | Default |
|---|---|
| `HOST` (IP or hostname) | required |
| `USER` (remote username) | required |
| `PORT` | `22` |
| `ALIAS` (local SSH config name) | `myserver` |
| First-connection auth | password, an existing working key path, or already logged in on the server |

Never commit a password or private key. Keep keys in the local `~/.ssh/` directory.

## 2. Create a dedicated key

```bash
mkdir -p "$HOME/.ssh" && chmod 700 "$HOME/.ssh"
KEY="$HOME/.ssh/id_ed25519_agent"
[ -f "$KEY" ] || ssh-keygen -t ed25519 -f "$KEY" -N "" -C "agent@$(hostname)"
chmod 600 "$KEY"
```

Use this agent key rather than overwriting or reusing a personal key.

## 3. Install the public key on the server yourself

Pick the case that matches the auth the user gave you.

### A. User gave a password for the first login

Use `sshpass` with the password in an environment variable (not on the command line, not on disk):

```bash
if ! command -v sshpass >/dev/null; then
  sudo apt-get update && sudo apt-get install -y sshpass
fi

export SSHPASS='<password from user>'
sshpass -e ssh-copy-id -i "$KEY.pub" -o StrictHostKeyChecking=accept-new -p "$PORT" "$USER@$HOST"
unset SSHPASS
```

If the password is wrong or password login is disabled, the command fails so you can report the exact error. Do not try to bypass authentication.

### B. You have an existing working key

Replace `$EXISTING_KEY` with its path:

```bash
cat "$KEY.pub" | ssh -i "$EXISTING_KEY" -p "$PORT" -o StrictHostKeyChecking=accept-new "$USER@$HOST" \
  'K=$(cat); umask 077; mkdir -p ~/.ssh; grep -qxF "$K" ~/.ssh/authorized_keys 2>/dev/null || printf "%s\n" "$K" >> ~/.ssh/authorized_keys'
```

### C. You already have a shell on the server

If you are running on the server itself as the target user, just append the key locally; as root, install it for `$USER`:

```bash
if [ "$(id -u)" -eq 0 ]; then
  H=$(getent passwd "$USER" | cut -d: -f6)
  install -d -m 700 -o "$USER" -g "$USER" "$H/.ssh"
  grep -qxF "$(cat "$KEY.pub")" "$H/.ssh/authorized_keys" 2>/dev/null || cat "$KEY.pub" >> "$H/.ssh/authorized_keys"
  chown "$USER:$USER" "$H/.ssh/authorized_keys" && chmod 600 "$H/.ssh/authorized_keys"
else
  umask 077; mkdir -p ~/.ssh
  grep -qxF "$(cat "$KEY.pub")" ~/.ssh/authorized_keys 2>/dev/null || cat "$KEY.pub" >> ~/.ssh/authorized_keys
fi
```

## 4. Configure the local SSH alias

Append this block to `~/.ssh/config` only if `Host $ALIAS` is not already present:

```sshconfig
Host myserver
  HostName <HOST>
  Port <PORT>
  User <USER>
  IdentityFile ~/.ssh/id_ed25519_agent
  IdentitiesOnly yes
  ServerAliveInterval 30
```

Then lock down permissions:

```bash
chmod 600 "$HOME/.ssh/config"
```

## 5. Verify non-interactive access

```bash
ssh -o BatchMode=yes -o ConnectTimeout=10 "$ALIAS" 'echo SSH_OK && whoami && hostname'
```

You are done when it prints `SSH_OK`. From then on use:

```bash
ssh "$ALIAS" '<command>'
```

If verification fails:

- `Permission denied (publickey)` — the key was not installed for the right user, or the server disallows public-key auth. Show the user the exact error and the relevant server config lines from `/etc/ssh/sshd_config` (and `/etc/ssh/sshd_config.d/*.conf`); do not edit `sshd_config` or restart SSH without explicit permission.
- Host key changed/warning — stop and ask the user. Do not disable host key checking.
- Timeout/refused — report the error; check `HOST`/`PORT` with the user.

## Rules

- Never write passwords, private keys, or tokens into a repo, commit, log, or world-readable file.
- `unset SSHPASS` immediately after use; never echo the password.
- Do not modify server security settings, firewalls, or `sshd_config` unless the user explicitly asks.
- Keep the private key local in `~/.ssh/`; never send it to the server or to the user.

## Note for Windows agents

`sshpass` is Linux-only. If the agent itself runs on Windows, run the steps in WSL, or use the OpenSSH client and have the user add the key through an existing working login.
