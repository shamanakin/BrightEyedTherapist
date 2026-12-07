# BrightEyedTherapist Deployment Guide for Windows

This document describes how to deploy BrightEyedTherapist from the local production mirror on Windows to the live DreamHost site.

## Server details

| Item | Value |
|------|--------|
| **SSH/SCP host** | `<DREAMHOST_SSH_HOST>` |
| **SSH user** | `<DREAMHOST_USER>` |
| **Remote site root** | `~/brighteyedtherapist.com/` |
| **PHP error log** | `~/brighteyedtherapist.com/api/logs/php-errors.log` |

Credentials are not stored in this repo. Use the credentials vault.

## Prerequisites

- PowerShell
- OpenSSH available (`ssh`, `scp`)
- Optional: WinSCP for alternate workflows
- An SSH key authorized on the DreamHost account (preferred), or the interactive password prompt when `ssh` or `scp` asks

## Safety rules

1. Deploy from the BET project root only.
2. Prefer targeted file deploys over full-site deploys.
3. Never overwrite server-only `api/config.local.php`.
4. Do not rename `api/config.server.example.php` on the server.
5. If Composer dependencies changed, run `composer install` on the server after upload.

## SSH key login (preferred)

Use a key so deploys never need a password in a file or a command.

1. If you do not already have a key, create one (press Enter for the default path; set a passphrase if you want):

```powershell
ssh-keygen -t ed25519
```

2. Authorize the public key on the server, either:
   - Paste the contents of your `.pub` file into the DreamHost panel (SSH Keys). This is the easiest option on Windows.
   - Or, from a machine that has `ssh-copy-id`:

```powershell
ssh-copy-id <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>
```

3. Connect as usual:

```powershell
ssh <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>
```

If a key is not set up yet, run `ssh` or `scp` and type the password at the interactive prompt. Do not put the password in a file, a variable, or an `echo` / `SSH_ASKPASS` helper.

## Standard deployment flow

1. Identify changed files.
2. Upload only those files with `scp`.
3. If needed, SSH into the server for post-deploy commands.
4. Verify the changed flow and inspect logs.
5. Purge Cloudflare cache if assets appear stale.

## Targeted deploys

Run these from the BET project root.

### Upload one root file

```powershell
scp -o StrictHostKeyChecking=no ".\index.html" <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/
```

### Upload one JavaScript file

```powershell
scp -o StrictHostKeyChecking=no ".\auth.js" <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/
```

### Upload one API file

```powershell
scp -o StrictHostKeyChecking=no ".\api\auth\logout.php" <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/api/auth/
```

### Upload multiple root files

```powershell
scp -o StrictHostKeyChecking=no ".\index.html", ".\privacy.html", ".\terms.html" <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/
```

### Upload multiple API files

```powershell
scp -o StrictHostKeyChecking=no ".\api\utils.php", ".\api\emdr\create_session.php", ".\api\emdr\end_session.php" <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/api/emdr/
```

### Upload a dotfile explicitly

```powershell
scp -o StrictHostKeyChecking=no ".\.htaccess" <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/
```

## Full deploy

Use this only when many files changed.

```powershell
scp -o StrictHostKeyChecking=no -r .\api, .\assets, .\games, .\admin, *.html, *.css, *.js <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/
```

Then upload dotfiles separately if needed:

```powershell
scp -o StrictHostKeyChecking=no ".\.htaccess" <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/
scp -o StrictHostKeyChecking=no ".\.gitignore" <DREAMHOST_USER>@<DREAMHOST_SSH_HOST>:~/brighteyedtherapist.com/
```

## Server-only steps

- `api/config.local.php`: maintain on server only
- `vendor/`: install or refresh via Composer when dependencies change

### Install Composer dependencies

```powershell
ssh <DREAMHOST_USER>@<DREAMHOST_SSH_HOST> "cd ~/brighteyedtherapist.com && composer install --no-dev --optimize-autoloader"
```

## Verification

### Check site health

Open:

```text
https://brighteyedtherapist.com/api/health.php
```

### Tail PHP logs

```powershell
ssh <DREAMHOST_USER>@<DREAMHOST_SSH_HOST> "tail -50 ~/brighteyedtherapist.com/api/logs/php-errors.log"
```

### Manual smoke checks

- Homepage loads
- Login / logout works
- Account page loads
- Free EMDR share flow works if touched
- Paid upgrade flow works if touched
- Viewer pages work if touched

## WinSCP fallback

If preferred, use WinSCP interactively with the same host and credentials. Existing scripted WinSCP automation in `adminvault` is decoder-specific and should not be assumed to target BET unless you create a BET-specific config for it.

## Troubleshooting

| Issue | What to check |
|-------|----------------|
| `Permission denied` | Verify SSH user, key or interactive prompt, and remote host |
| Timeout or reset | Retry once, then check DreamHost status |
| Stale assets | Purge Cloudflare cache and hard refresh |
| PHP errors after deploy | Tail the PHP log immediately |
| Missing config | Recreate `api/config.local.php` on server from the vault |
