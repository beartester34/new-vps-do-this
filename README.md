# New VPS? Do this.

For beginners setting up a fresh Ubuntu 24.04 LTS or 26.04 LTS VPS, by hand, from top to bottom.
Reduce unnecessary exposure before installing applications; [honeynet context](https://github.com/beartester34/bearbuilds-honeynet).
This is a starting baseline, not a guarantee or a compliance audit; existing production servers and gateways need a separate plan.

## Before you start

- Take a provider snapshot and actually open its web console. This is your rescue path if SSH stops working.
- Keep your current SSH session open throughout access changes. Do not change the SSH port in this guide.
- In that original session, keep a root shell before touching accounts, SSH or provider passwordless-sudo rules:

```bash
# VPS; no placeholders. If already root, skip sudo -i.
sudo -i
# Check: this must print 0; keep this root shell open.
id -u
```

- Commands run on the VPS unless labelled COMPUTER. Read and run one command at a time; stop on unexpected errors.
- Replace every `<PLACEHOLDER>` with your own value, keeping shell quotes. Never paste literal angle brackets.
- `<YOUR_USER>` is a new lowercase login; `<SSH_PORT>` is the existing listener; `<VPS_HOST>` is your server address.
- Before any edit, inspect the named file/directory. If our proposed filename already exists, read it first; do not blindly replace it or a symlink.
- Backups below use fresh root-only directories and `.bak` names. Keep their printed paths private; remove old backups only after reviewing recovery needs and disk space.
- `sudo nano FILE` opens an editor: save with Ctrl+O, Enter, then Ctrl+X. Do not change files managed by another tool without understanding that tool.
- Have a passphrase-protected SSH key on your COMPUTER. Never copy its private file to the VPS. If you need a key, choose an unused path first; refuse any overwrite prompt:

```bash
# COMPUTER; <YOUR_KEY_FILE> is a NEW private-key path, not an existing key.
ssh-keygen -t ed25519 -f '<YOUR_KEY_FILE>'
# Check: note the public-key fingerprint, not the private key contents.
ssh-keygen -lf '<YOUR_KEY_FILE>.pub'
```

Use your computer's SSH terminal and the provider console side by side. Verify the server's SSH host-key fingerprint through the trusted console before accepting it on your computer.

## 1. Update + unattended-upgrades

Wait for first-boot provisioning/package work to finish; never delete APT lock files. Confirm the release, space and package sources, then review upgrade prompts rather than blindly accepting removals.

```bash
# VPS; no placeholders. nano and curl are used later.
cat /etc/os-release
df -h / /boot
apt-cache policy
backup=$(sudo mktemp -d /root/vps-updates.XXXXXX)
sudo cp -a /etc/apt "$backup/apt.bak"
printf 'Backup: %s\n' "$backup"
sudo apt update
sudo apt upgrade
sudo apt install unattended-upgrades nano curl
sudo dpkg-reconfigure -plow unattended-upgrades
# Check: dry run must finish successfully with Ubuntu security origins allowed.
sudo unattended-upgrade --dry-run --debug
```

Choose Yes for automatic stable updates. Leave unattended reboots off unless deliberately planned; inspect `/etc/apt/apt.conf.d/20auto-upgrades` and `50unattended-upgrades` before changing their defaults.

```bash
# VPS; no placeholders. Check periodic settings, timers and reboot requirements.
apt-config dump | grep -E 'APT::Periodic::(Update-Package-Lists|Unattended-Upgrade)'
systemctl list-timers apt-daily.timer apt-daily-upgrade.timer
# Check: inspect the reboot flag's presence and restart affected services when needed.
ls -l /var/run/reboot-required*
```

“No such file” for that flag means no reboot request, not proof every process is current. If required, record `/proc/sys/kernel/random/boot_id`, reboot from the provider console, reconnect and compare it; then reopen your root rescue shell. Test application health after restarts.
Read: [Canonical automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/).

## 2. Ubuntu Pro free tier

Ubuntu Pro has a free personal tier, subject to [Canonical's terms](https://canonical.com/legal/ubuntu-pro/personal). Check eligibility for your cloud deployment; do not assume every VPS qualifies. If ineligible, record the coverage gap and keep ordinary security updates on.

```bash
# VPS; no placeholders. Install the client if missing; inspect before attaching.
sudo apt install ubuntu-pro-client
# Check: if already attached, keep that attachment and skip the next block.
pro status --all
```

If eligible and unattached, use your dashboard token below. A token on a command line can appear in history/process arguments; the safer alternative is `sudo pro attach` and its browser flow, instead of the token command. Do not publish tokens or attach codes.

```bash
# VPS; <YOUR_TOKEN> is your private subscription token. Choose ONE attach method.
backup=$(sudo mktemp -d /root/vps-pro.XXXXXX)
sudo cp -a /etc/apt "$backup/apt.bak"
sudo cp -a /etc/ubuntu-advantage "$backup/ubuntu-advantage.bak"
printf 'Backup: %s\n' "$backup"
sudo pro attach '<YOUR_TOKEN>'
# Check: inspect the actual subscription and each service, not just attach's exit code.
pro status --all
```

Attach may already enable ESM/Livepatch. Run the next command ONLY for a service whose status is `disabled`, whose entitlement is `yes`, and which is available on this machine; skip `enabled`, `n/a` and unsupported services. Entitlement alone does not prove kernel support.

```bash
# VPS; <DISABLED_AVAILABLE_SERVICE> is esm-apps, esm-infra OR livepatch, after review.
sudo pro enable '<DISABLED_AVAILABLE_SERVICE>'
# Check: that service must now show enabled; do not re-enable it on a later pass.
pro status --all
```

After attaching/enabling coverage, repeat `sudo apt update`, `sudo apt upgrade` and step 1's unattended-upgrade dry run to apply newly available patches. For enabled Livepatch, check the running kernel with `sudo canonical-livepatch status --verbose`; record unsupported kernels rather than claiming coverage. Livepatch does not replace all reboots or application restarts.
Read: [Pro attach](https://documentation.ubuntu.com/pro-client/en/latest/howtoguides/how_to_attach/), [status columns](https://documentation.ubuntu.com/pro-client/en/latest/references/commands/), [Livepatch](https://documentation.ubuntu.com/pro-client/en/latest/howtoguides/enable_livepatch/).

## 3. New sudo user + sudo hardening

Keep the original root shell open. Ubuntu switched the default sudo implementation to sudo-rs in 25.10, including 26.04; images can differ. Keep every installed provider patched; do not switch providers just to copy a setting.

```bash
# VPS; no placeholders. Inspect the provider and CVE-2025-32463 patch plan.
sudo --version
readlink -f /usr/bin/sudo
apt-cache policy sudo sudo-rs
sudo pro fix --dry-run CVE-2025-32463
# Check: existing sudoers syntax must pass before any policy changes.
sudo visudo -c
```

Compare installed packages with [Canonical's CVE advisory](https://ubuntu.com/security/CVE-2025-32463): the Ubuntu 24.04 sudo fix is `1.9.15p5-3ubuntu5.24.04.1` or newer. Ubuntu backports fixes, so a lower upstream-looking version is not proof of vulnerability; that sudo.ws version is not a sudo-rs test. Stop and resolve any remaining fix required by the dry run before continuing.

Create the account only if it does not already exist; otherwise inspect it instead. Set a strong local password when `adduser` asks: it will be used for sudo, not password SSH.

```bash
# VPS; <YOUR_USER> is the new administrator, not an application account.
backup=$(sudo mktemp -d /root/vps-account.XXXXXX)
sudo cp -a /etc/passwd /etc/group /etc/shadow /etc/gshadow "$backup/"
printf 'Backup: %s\n' "$backup"
sudo adduser '<YOUR_USER>'
sudo usermod -aG sudo '<YOUR_USER>'
# Check: the intended account/home and sudo group must appear.
id '<YOUR_USER>'
```

Test the replacement account locally from the root shell first. The root shell remains underneath this temporary user shell; after the check, type `exit` ONCE to return to it.

```bash
# VPS; <YOUR_USER> is the account just created. Run the sudo lines after su opens its shell.
su - '<YOUR_USER>'
sudo -k
sudo -v
# Check: must print 0; before hardening, a provider rule might still skip the password.
sudo id -u
```

Back in the retained root shell, inspect `/etc/sudoers` and `/etc/sudoers.d/`. Keep the password-protected `%sudo` grant. If a provider rule grants blanket `NOPASSWD: ALL`, back it up and edit only that rule with `visudo`; do not delete the entire directory. Do this only after the replacement account elevated successfully above.

```bash
# VPS; <PROVIDER_SUDOERS_FILE> is the exact existing rule file you reviewed; skip if absent.
backup=$(sudo mktemp -d /root/vps-sudoers.XXXXXX)
sudo cp -a /etc/sudoers "$backup/sudoers.bak"
sudo cp -a /etc/sudoers.d "$backup/sudoers.d.bak"
printf 'Backup: %s\n' "$backup"
sudo visudo -f '<PROVIDER_SUDOERS_FILE>'
# Check: all policy files must parse; keep the root shell for recovery.
sudo visudo -c
```

For a short sudo password cache, use `visudo` to add `Defaults timestamp_timeout=5` to the file below. Check that the proposed names are unused first. A dot in `.pending` keeps it out of sudoers' included directory; activate only after validation.

```bash
# VPS; no placeholders. Enter ONLY the Defaults line described above.
backup=$(sudo mktemp -d /root/vps-sudo-cache.XXXXXX)
sudo cp -a /etc/sudoers.d "$backup/sudoers.d.bak"
printf 'Backup: %s\n' "$backup"
sudo visudo -f /etc/sudoers.d/vps-cache.pending
sudo visudo -c -f /etc/sudoers.d/vps-cache.pending
sudo chmod 0440 /etc/sudoers.d/vps-cache.pending
sudo mv /etc/sudoers.d/vps-cache.pending /etc/sudoers.d/zz-vps-cache
# Check: validate the complete active policy, not just the snippet.
sudo visudo -c
```

Repeat the temporary `su` test: after `sudo -k`, `sudo -v` MUST ask for the new user's password, and `sudo id -u` must print `0`. If not, fix effective grants from the retained root shell. Use the journal for sudo logs; do not copy unsupported sudo.ws logging options into sudo-rs.
Read: [Canonical provider differences](https://documentation.ubuntu.com/server/reference/other-tools/sudo-rs/).

## 4. SSH keys only

First install your PUBLIC key. On your COMPUTER, read `<YOUR_KEY_FILE>.pub`; paste its entire single line in `authorized_keys` below, not the private key. This example assumes the new account's home is `/home/<YOUR_USER>`; use the actual home if different.

```bash
# VPS; <YOUR_USER> is the new user. Inspect its home/.ssh before editing.
backup=$(sudo mktemp -d /root/vps-keys.XXXXXX)
sudo cp -a '/home/<YOUR_USER>' "$backup/home.bak"
printf 'Backup: %s\n' "$backup"
sudo install -d -m 0700 -o '<YOUR_USER>' -g '<YOUR_USER>' '/home/<YOUR_USER>/.ssh'
sudo nano '/home/<YOUR_USER>/.ssh/authorized_keys'
sudo chown '<YOUR_USER>:<YOUR_USER>' '/home/<YOUR_USER>/.ssh/authorized_keys'
sudo chmod 0600 '/home/<YOUR_USER>/.ssh/authorized_keys'
# Check: the installed public key's fingerprint must match your computer's key.
sudo ssh-keygen -lf '/home/<YOUR_USER>/.ssh/authorized_keys'
```

Open a SECOND terminal on your COMPUTER, leaving the original/root session open. `<YOUR_KEY_FILE>` stays on your computer. A local key-passphrase prompt is fine; an account-password fallback is not.

```bash
# COMPUTER; replace <YOUR_KEY_FILE>, <SSH_PORT>, <YOUR_USER> and <VPS_HOST>.
# Check: this must open a genuinely new key-only login, not reuse an old connection.
ssh -o ControlPath=none -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no -i '<YOUR_KEY_FILE>' -p '<SSH_PORT>' '<YOUR_USER>@<VPS_HOST>'
```

In that second session, repeat `sudo -k`, `sudo -v`, `sudo id -u`: require a sudo password prompt and output `0`. STOP if either login or sudo fails; do not reload SSH yet.

Return to the original root shell. Inspect `/etc/ssh/sshd_config` and its drop-ins first. Ubuntu normally includes `sshd_config.d/*.conf` near the top; first values and `Match` rules can override your intent. Do not alter the port/socket listener or copy obsolete cipher lists.

```bash
# VPS; no placeholders. Ensure both proposed filenames are unused before writing.
backup=$(sudo mktemp -d /root/vps-ssh.XXXXXX)
sudo cp -a /etc/ssh "$backup/ssh.bak"
printf 'Backup: %s\n' "$backup"
printf '%s\n' 'PubkeyAuthentication yes' 'AuthenticationMethods publickey' 'PermitRootLogin no' 'PasswordAuthentication no' 'KbdInteractiveAuthentication no' | sudo tee /etc/ssh/sshd_config.d/00-vps-keys.pending >/dev/null
sudo sshd -t -f /etc/ssh/sshd_config.d/00-vps-keys.pending
sudo chmod 0644 /etc/ssh/sshd_config.d/00-vps-keys.pending
sudo mv /etc/ssh/sshd_config.d/00-vps-keys.pending /etc/ssh/sshd_config.d/00-vps-keys.conf
# Check: full configuration must pass with the new drop-in installed, BEFORE reloading.
sudo sshd -t
```

```bash
# VPS; <YOUR_USER> is the new login; <YOUR_CLIENT_IP>/<YOUR_CLIENT_HOST> describe the client (address if no hostname).
# Check: require publickey yes, authenticationmethods publickey, root no, password no, keyboard-interactive no.
sudo sshd -T -C 'user=<YOUR_USER>,addr=<YOUR_CLIENT_IP>,host=<YOUR_CLIENT_HOST>' | grep -E '^(pubkeyauthentication|authenticationmethods|permitrootlogin|passwordauthentication|kbdinteractiveauthentication) '
# Check: root's applicable Match rules must also leave permitrootlogin no.
sudo sshd -T -C 'user=root,addr=<YOUR_CLIENT_IP>,host=<YOUR_CLIENT_HOST>' | grep '^permitrootlogin '
```

If anything differs or inspection fails, stop and resolve conflicting settings; syntax alone is not enough. Only after these checks AND the second-terminal login above succeed:

```bash
# VPS; no placeholders. Reload authentication settings, not the listener/port.
sudo systemctl reload ssh.service
# Check: active is necessary; repeat the COMPUTER login command for actual reachability.
systemctl is-active ssh.service
```

Open another fresh key-only connection and repeat the sudo test after reload, before closing ANY rescue session. If it fails, use the open root shell or provider console: move only the new `.conf` out of the include directory (or restore the specific previous file from `ssh.bak`), run `sudo sshd -t`, then reload and retest.
Read: [Canonical OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/), [effective settings](https://man.openbsd.org/sshd).

## 5. Firewall: allow SSH FIRST

Proceed only after the post-reload key login works. Keep root/console access. At the provider's cloud firewall, allow your actual SSH listener before enabling a deny policy; verify it is attached to this VPS and covers IPv4/IPv6. Save/export its old rules. Restrict SSH sources only if your address is stable and recovery works.

```bash
# VPS; <SSH_PORT> is the CURRENT listening TCP port, not a planned replacement.
sudo apt install ufw
sudo ss -lntp
sudo ufw show added
backup=$(sudo mktemp -d /root/vps-firewall.XXXXXX)
sudo cp -a /etc/ufw "$backup/etc-ufw.bak"
sudo cp -a /etc/default/ufw "$backup/default-ufw.bak"
printf 'Backup: %s\n' "$backup"
sudo nano /etc/default/ufw
# Keep IPV6=yes. Review existing rules; stop on inspection errors or conflicting rules.
sudo ufw insert 1 allow '<SSH_PORT>/tcp' comment 'Administrator SSH'
sudo ufw default deny incoming
sudo ufw default allow outgoing
# Check: BEFORE enabling, the allow for the actual SSH port must be listed.
sudo ufw show added
```

Enable only after that check. For an intentional public website, use `sudo ufw allow 80/tcp` and `sudo ufw allow 443/tcp` and allow those ports in the cloud firewall; for a Cloudflare-only origin use step 9's restricted rules instead. Keep the firewall backup before either change. Do not open application/admin ports.

```bash
# VPS; no placeholders. Do not reset an existing ruleset.
sudo ufw enable
# Check: require active status and the intended IPv4/IPv6 rules, then test a NEW SSH login.
sudo ufw status verbose
```

From outside, test every intentionally public service and verify other listeners are unreachable on both assigned address families. If locked out, use the provider console to repair SSH rules; `sudo ufw disable` is emergency recovery, not a finished configuration. Cloud rules must be repaired separately.
Read: [Canonical firewall guide](https://documentation.ubuntu.com/server/how-to/security/firewalls/).

## 6. Brute-force blocking: fail2ban

Do this only AFTER the new key login, SSH reload and firewall tests pass. Use fail2ban here; do not stack it with an unreviewed CrowdSec firewall bouncer. Inspect `/etc/fail2ban/jail.d/` and existing `.local` files before adding this SSH jail.

```bash
# VPS; <SSH_PORT> is the verified listener. No extra public ports are needed.
sudo apt install fail2ban python3-systemd
backup=$(sudo mktemp -d /root/vps-blocking.XXXXXX)
sudo cp -a /etc/fail2ban "$backup/fail2ban.bak"
sudo cp -a /etc/ufw "$backup/etc-ufw.bak"
sudo cp -a /etc/default/ufw "$backup/default-ufw.bak"
printf 'Backup: %s\n' "$backup"
printf '%s\n' '[sshd]' 'enabled = true' 'backend = systemd' 'port = <SSH_PORT>' 'maxretry = 5' 'findtime = 10m' 'bantime = 1h' | sudo tee /etc/fail2ban/jail.d/zz-vps-ssh.local >/dev/null
sudo fail2ban-client -t
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
# Check: sshd jail must be running and show its journal match (the log-selection expression).
sudo fail2ban-client status sshd
```

From a disposable external source you control, not your only admin connection, trigger a controlled failed-login test; inspect the ban/action and confirm that source is blocked. A running service or ban counter alone does not prove enforcement.
If you ban yourself, log in through the PROVIDER CONSOLE and remove your actual connecting address:

```bash
# VPS CONSOLE; <YOUR_BANNED_IP> is the banned client address, not the VPS address.
sudo fail2ban-client set sshd unbanip '<YOUR_BANNED_IP>'
# Check: your address must no longer be banned; retry a fresh key login from your computer.
sudo fail2ban-client status sshd
```

Read: [fail2ban jail settings](https://github.com/fail2ban/fail2ban/blob/master/config/jail.conf), [client commands](https://github.com/fail2ban/fail2ban/blob/master/man/fail2ban-client.1).

## 7. Keep AI/admin services private

Never publicly expose the Docker API, Redis, Ollama, MCP tool servers, n8n's editor, Elasticsearch or similar control panels. Give each service its own unprivileged account and application authentication; Docker-group/socket access is effectively root. Separate intentional public webhooks from admin interfaces.

Docker-published ports can BYPASS UFW. Use no published port for container-only access, or bind the HOST publication to `127.0.0.1`. In an existing Compose file, replace a broad mapping with `"127.0.0.1:<HOST_PORT>:<CONTAINER_PORT>"`; keep the application's actual ports, volumes and other settings. Do not add host networking or disable Docker's firewall management to work around a problem.

```bash
# VPS with Docker Compose; <COMPOSE_FILE> is the actual existing file; <SERVICE> the intended service.
backup=$(sudo mktemp -d /root/vps-compose.XXXXXX)
sudo cp -a '<COMPOSE_FILE>' "$backup/compose.bak"
printf 'Backup: %s\n' "$backup"
sudo nano '<COMPOSE_FILE>'
sudo docker compose -f '<COMPOSE_FILE>' config --quiet
sudo docker compose -f '<COMPOSE_FILE>' up -d '<SERVICE>'
# Check: inspect the real publication, not just the file you edited.
sudo docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

For non-container services, back up the product's config before changing its listener; use its own configuration guide. A host loopback bind differs from a process bind inside a bridged container. Keep Docker updated; routed networks and older releases have loopback-publication caveats.

Use [Tailscale](https://tailscale.com/kb/1017/install) or [WireGuard](https://www.wireguard.com/quickstart/) with restricted peers/rules, or [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) with Access for admin hostnames. A VPN needs a tested private listener/proxy route; it cannot directly reach a service bound only to host loopback. A tunnel alone is NOT user authorization.

```bash
# VPS; no placeholders. Inspect IPv4/IPv6 listeners; test outside the VPS too.
# Check: each admin service must be private; audit reverse proxies/tunnels for alternate public paths.
sudo ss -lntup
```

Read: [Docker/UFW behavior](https://docs.docker.com/engine/network/packet-filtering-firewalls/), [port publishing](https://docs.docker.com/engine/network/port-publishing/).

## 8. WordPress/web basics

Skip if there is no website; do not install a web server just for this step. Back up the database/content before upgrades. Keep the web server, PHP/runtime, WordPress core, plugins and themes supported and updated; remove unused extensions and never use untrusted “nulled” packages.

Use unique passwords, individual admin accounts and MFA. Keep `.env`, `.git`, dumps, archives and private configuration out of the web root or explicitly denied. Protect WordPress admin/login with an appropriate private-access policy or application-aware limits; disable XML-RPC only if unused. Do not apply world-writable permissions or make all code writable by the web worker.

For an EXISTING Nginx site only, inspect its server block; add `location = /.env { return 404; }`, `location ^~ /.git/ { return 404; }` and `location = /wp-config.php { return 404; }` inside it. Move other secrets out of the web root too; these paths are not an exhaustive deny policy. Keep the existing PHP handler. Apache users must use Apache's equivalent controls, not Nginx syntax.

```bash
# VPS with Nginx; <SITE_CONFIG> is its real existing site file, not a directory.
backup=$(sudo mktemp -d /root/vps-web.XXXXXX)
sudo cp -aL '<SITE_CONFIG>' "$backup/site.bak"
printf 'Backup: %s\n' "$backup"
sudo nano '<SITE_CONFIG>'
sudo nginx -t
sudo systemctl reload nginx
# Check: full syntax must remain valid; separately check the live website.
sudo nginx -t
```

```bash
# COMPUTER; <PUBLIC_DOMAIN> is your site. Repeat for /.git/config and /wp-config.php.
# Check: require 403/404, not 200 or a redirect; do not print a potentially secret body.
curl --silent --show-error --output /dev/null --write-out '%{http_code}\n' --max-time 20 'https://<PUBLIC_DOMAIN>/.env'
```

Test the normal page, login, uploads and required webhooks too. If a secret was exposed, rotate it; hiding the file is not enough.
Read: [WordPress hardening](https://developer.wordpress.org/advanced-administration/security/hardening/), [Nginx location matching](https://nginx.org/en/docs/http/ngx_http_core_module.html#location).

## 9. Cloudflare in front

Skip if you are not using Cloudflare. Otherwise enable the DNS proxy for each intended web hostname and use Full (strict) origin TLS. Confirm the app works through the proxy before restricting its origin. Back up the actual web-server/TLS configuration before editing it, and save/export cloud firewall rules.

Choose ONE origin path:

- Public origin: allow web ingress ONLY from [Cloudflare's current published IPv4/IPv6 ranges](https://www.cloudflare.com/ips/) at both cloud and host/container layers. Add the narrow rules first, then remove ALL broad web allows; preserve SSH. Review both families and any necessary integrations; maintain the range list and certificate renewal.
- Tunnel: use a named production tunnel to a private local service; close public web ingress in both layers after testing it. Protect admin hostnames with Access. Keep connector credentials private; retain independent SSH/console recovery. AOP below is for public origins, not Tunnel.

For a public UFW-filtered origin, repeat the following for EVERY current published range. `<CF_RANGE>` is one real CIDR from that page; do not paste a guessed list. This does not filter a Docker-published listener by itself.

```bash
# VPS; <CF_RANGE> is one official IPv4 OR IPv6 CIDR. Repeat for all ranges.
backup=$(sudo mktemp -d /root/vps-origin-firewall.XXXXXX)
sudo cp -a /etc/ufw "$backup/etc-ufw.bak"
sudo cp -a /etc/default/ufw "$backup/default-ufw.bak"
printf 'Backup: %s\n' "$backup"
sudo ufw allow proto tcp from '<CF_RANGE>' to any port 80,443
# Check: inspect the added rules; add the same source restrictions in the cloud firewall.
sudo ufw status numbered
```

Now delete the old broad web allows in both firewalls, one at a time. For UFW use `sudo ufw delete <RULE_NUMBER>` with the current listing; numbers change after deletion, so list again each time. Check with `sudo ufw status numbered`: a leftover “Anywhere” web allow defeats the restriction. For Tunnel remove obsolete public web allows entirely. Never delete the SSH recovery rule.

Cloudflare ranges are shared, so they do not identify YOUR account. If using Authenticated Origin Pulls, require YOUR OWN zone-level or per-hostname client certificate and configure the origin to trust only its dedicated issuing CA/certificate; the shared global AOP certificate is NOT account-bound authentication. Do not confuse the origin's server certificate with this client certificate. Follow the linked setup for your web server; test that a missing or untrusted client certificate is rejected from an allowed test path. If custom AOP is unavailable, use Tunnel or another account-bound mechanism, not a false claim of account isolation.

Run these from an OUTSIDE network that is not allowed to reach the origin. `<ORIGIN_IPV4>`/`<ORIGIN_IPV6>` are the actual origin addresses, not Cloudflare addresses. Replace angle brackets but KEEP the square brackets around IPv6. Test every assigned origin address; if no IPv6 exists, record that rather than claiming an IPv6 test passed.

```bash
# COMPUTER; <PUBLIC_DOMAIN> is your proxied hostname; this checks the working proxy path.
# Check: require valid TLS and the expected application response, not just any HTTP status.
curl --noproxy '*' --head --show-error --max-time 20 'https://<PUBLIC_DOMAIN>/'
```

```bash
# COMPUTER; <PUBLIC_DOMAIN> and <ORIGIN_IPV4> refer to YOUR authorized test target.
# Check: direct IPv4 must be refused/time out under network lockdown, never serve the app.
curl --noproxy '*' -4 --verbose --head --connect-timeout 5 --max-time 20 --resolve '<PUBLIC_DOMAIN>:443:<ORIGIN_IPV4>' 'https://<PUBLIC_DOMAIN>/'
```

```bash
# COMPUTER with IPv6; <PUBLIC_DOMAIN> is your proxied hostname; keep [ ] around <ORIGIN_IPV6>.
# Check: direct IPv6 must be refused/time out under network lockdown, never serve the app.
curl --noproxy '*' -6 --verbose --head --connect-timeout 5 --max-time 20 --resolve '<PUBLIC_DOMAIN>:443:[<ORIGIN_IPV6>]' 'https://<PUBLIC_DOMAIN>/'
```

These preserve hostname/SNI while bypassing DNS. A TLS trust error alone is NOT a firewall pass: TCP reached the origin. For an Origin CA certificate, repeat using `--cacert '<ORIGIN_CA_FILE>'` with the trusted CA; never use `-k`. AOP-only rejection must be a deliberate client-certificate failure, not an unrelated server-certificate error. Confirm with origin logs and repeat the normal proxied request. Review available WAF rules without assuming they patch vulnerable plugins.
Read: [origin restrictions](https://developers.cloudflare.com/fundamentals/concepts/cloudflare-ip-addresses/), [AOP levels/setup](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/), [Tunnel](https://developers.cloudflare.com/tunnel/), [curl](https://curl.se/docs/manpage.html).

## 10. Kernel/sysctl + remove unused services + AppArmor

Keep Ubuntu's networking defaults unless you understand the workload: do not blindly disable IPv6, forwarding or router advertisements. This small OPTIONAL drop-in restricts kernel-address/log exposure and can affect debugging; skip conflicting managed settings rather than overwrite them. Use this ONE file for this guide's sysctls.

```bash
# VPS; no placeholders. Inspect /etc/sysctl.d/ first and record old runtime values.
sysctl kernel.kptr_restrict kernel.dmesg_restrict
backup=$(sudo mktemp -d /root/vps-sysctl.XXXXXX)
sudo cp -a /etc/sysctl.d "$backup/sysctl.d.bak"
printf 'Backup: %s\n' "$backup"
printf '%s\n' 'kernel.kptr_restrict = 2' 'kernel.dmesg_restrict = 1' | sudo tee /etc/sysctl.d/60-vps-baseline.conf >/dev/null
sudo sysctl -p /etc/sysctl.d/60-vps-baseline.conf
# Check: require 2 and 1 respectively; repeat after the next planned reboot.
sysctl kernel.kptr_restrict kernel.dmesg_restrict
```

If reverting, restore/remove only this file AND restore the recorded runtime values; removing a drop-in alone does not undo active settings. Later drop-ins can override it, so reboot verification matters.

```bash
# VPS; no placeholders. Inventory before disabling/removing anything.
systemctl list-unit-files --type=service --state=enabled
systemctl list-sockets --all --no-pager
sudo ss -lntup
# Check: AppArmor must be enabled; review which actual applications have enforcing profiles.
sudo aa-status
```

For each genuinely unused service, review dependencies and any activating socket/timer; retain SSH, networking, time sync, cloud provisioning, logging and backup components. Start with a reversible disable, not a generic purge list.

```bash
# VPS; <UNUSED_UNIT> is an inventoried service, socket or timer; repeat for its activators.
sudo systemctl disable --now '<UNUSED_UNIT>'
# Check: require inactive and disabled; then ensure its listener is gone with ss above.
systemctl is-active '<UNUSED_UNIT>'; systemctl is-enabled '<UNUSED_UNIT>'
```

Those state queries return nonzero for inactive/disabled: expected here only. Before package removal, review `sudo apt -s remove '<UNUSED_PACKAGE>'`; save its config and approve only justified removals. Keep AppArmor enabled; fix a specific profile rather than disabling confinement globally.
Read: [kernel settings](https://docs.kernel.org/admin-guide/sysctl/kernel.html), [Canonical AppArmor](https://documentation.ubuntu.com/server/how-to/security/apparmor/).

## 11. Logs and login alerts

Keep persistent logs within your disk budget; protect them because they may contain personal data. Inspect journald's existing config/drop-ins first. This example budgets journal storage, not every application's logs; do not make routine copies of the entire journal as config backups.

```bash
# VPS; no placeholders. Review capacity before choosing these example budgets.
backup=$(sudo mktemp -d /root/vps-journal.XXXXXX)
sudo cp -a /etc/systemd "$backup/systemd.bak"
printf 'Backup: %s\n' "$backup"
sudo install -d -m 0755 /etc/systemd/journald.conf.d
printf '%s\n' '[Journal]' 'Storage=persistent' 'SystemMaxUse=200M' 'SystemKeepFree=500M' | sudo tee /etc/systemd/journald.conf.d/60-vps-logs.conf >/dev/null
sudo systemctl restart systemd-journald
sudo journalctl --flush
# Check: require an active journal service and inspect persistent storage usage.
systemctl is-active systemd-journald; sudo journalctl --disk-usage
```

After a planned reboot, `sudo journalctl --list-boots` must still show the previous boot; otherwise persistence is not proved. Review effective overrides with `systemd-analyze cat-config systemd/journald.conf`.

Forward SSH/sudo logs to an OFF-BOX receiver you control, using its maintained journal agent; back up the agent's existing config before edits. For example, [Alloy's journal source](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.journal/) can feed a logging backend with [Grafana alerts](https://grafana.com/docs/grafana/latest/alerting/). Receiver URLs, credentials and agent setup depend on your chosen service; do not expose a logging dashboard publicly.

In that receiver, create an alert for a new `Accepted publickey` SSH event and route it to a monitored notification channel. Test delivery with another successful key login; then tune expected-login noise without hiding unknown logins. Also alert on sudo-policy changes, failed/missed updates and backups, low disk and stopped services. Local logs alone are not alerts.

```bash
# VPS; no placeholders. Open a new key login first, then find its event.
# Check: match your test login here AND receive its real notification off-box.
sudo journalctl -u ssh.service --since '10 minutes ago' --no-pager --grep='Accepted publickey'
```

Do not tick this step until the notification actually arrives; an agent's running status is insufficient.
Read: [journald settings](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html).

## 12. Backups off the box: restic + test a restore

Use encrypted storage OUTSIDE this VPS, preferably in a separate account/failure domain. A snapshot on the same provider is not your only backup. Keep recovery passwords/credentials elsewhere too; encryption does not stop an attacker deleting backups, so use storage-side append-only/retention controls where supported.

Choose a backend and configure its authentication for root using [restic's repository instructions](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html). `<OFF_BOX_REPOSITORY>` is a backend locator WITHOUT embedded passwords/tokens, never a local directory. For SFTP verify the storage server's host key through a trusted channel; do not disable host-key checking.

```bash
# VPS; <OFF_BOX_REPOSITORY> is a new remote repository. Init only ONCE; otherwise list it.
sudo apt install restic
sudo restic --repo '<OFF_BOX_REPOSITORY>' init
# Check: open the intended repository; a new one has no snapshots yet.
sudo restic --repo '<OFF_BOX_REPOSITORY>' snapshots
```

Enter the encryption password at restic's prompt and store it in your password manager. Inventory configurations, home directories, uploads, volumes and databases. Use the database's own consistent export procedure BEFORE backing up; copying a live database directory is not a valid substitute. Ensure `<DB_EXPORT_DIR>` contains a successful current export; omit it only if no database exists.

```bash
# VPS; <OFF_BOX_REPOSITORY> is your remote repo; <APP_DATA_DIR>/<DB_EXPORT_DIR> are reviewed existing data/export paths.
sudo restic --repo '<OFF_BOX_REPOSITORY>' backup /etc /home '<APP_DATA_DIR>' '<DB_EXPORT_DIR>'
# Check: require backup exit status 0, then record its exact snapshot ID and included paths.
sudo restic --repo '<OFF_BOX_REPOSITORY>' snapshots
```

Treat partial/unreadable-file results as failure. Restore that EXACT snapshot to a fresh protected directory, never over the live system. Ensure enough space; restored secrets need the same protection as originals.

```bash
# VPS/test host; <OFF_BOX_REPOSITORY> is your remote repo; <SNAPSHOT_ID> is the recorded snapshot, not latest.
restore=$(sudo mktemp -d /root/vps-restore.XXXXXX)
sudo restic --repo '<OFF_BOX_REPOSITORY>' check --read-data
sudo restic --repo '<OFF_BOX_REPOSITORY>' restore '<SNAPSHOT_ID>' --target "$restore"
printf 'Restore: %s\n' "$restore"
# Check: compare a restored file; this is only a starting check, not a full recovery test.
sudo cmp /etc/passwd "$restore/etc/passwd"
```

Also compare required application data, import the database and start the restored app in an isolated test environment with outbound mail/webhooks disabled. Test recovery using credentials available WITHOUT this VPS. Protect and later remove the test restore after review.

Schedule the proven backup with a systemd timer, without a shell helper. First create a ROOT-ONLY password file, then manually enter the same repository password in it; this is sensitive and must not go in Git. Inspect `/etc/restic` first; if it already exists, back it up rather than reuse these create-new commands.

```bash
# VPS; no placeholders. For a NEW /etc/restic directory/password file only.
sudo install -d -m 0700 /etc/restic
backup=$(sudo mktemp -d /root/vps-restic-config.XXXXXX)
sudo cp -a /etc/restic "$backup/restic.bak"
printf 'Backup: %s\n' "$backup"
sudo install -m 0600 /dev/null /etc/restic/password
sudo nano /etc/restic/password
# Check: require root ownership and 600; never display the password.
sudo stat -c '%U:%G %a %n' /etc/restic/password
```

For the timer example, keep all placeholder paths free of spaces, percent signs and quotes; otherwise use systemd's documented quoting/escaping. Backend credentials must be available noninteractively to root, not only in your current shell. A database export also needs its own successful schedule BEFORE this job; do not schedule stale exports.

```bash
# VPS; <OFF_BOX_REPOSITORY> is the remote repo; <APP_DATA_DIR>/<DB_EXPORT_DIR> are data/export paths; unit names must be unused.
backup=$(sudo mktemp -d /root/vps-backup-timer.XXXXXX)
sudo cp -a /etc/systemd/system "$backup/system.bak"
printf 'Backup: %s\n' "$backup"
printf '%s\n' '[Unit]' 'Description=Off-box restic backup' '[Service]' 'Type=oneshot' 'ExecStart=/usr/bin/restic --repo <OFF_BOX_REPOSITORY> --password-file /etc/restic/password backup /etc /home <APP_DATA_DIR> <DB_EXPORT_DIR>' | sudo tee /etc/systemd/system/vps-backup.service >/dev/null
printf '%s\n' '[Unit]' 'Description=Daily off-box backup' '[Timer]' 'OnCalendar=daily' 'Persistent=true' '[Install]' 'WantedBy=timers.target' | sudo tee /etc/systemd/system/vps-backup.timer >/dev/null
sudo systemd-analyze verify /etc/systemd/system/vps-backup.service /etc/systemd/system/vps-backup.timer
sudo systemctl daemon-reload
sudo systemctl start vps-backup.service
# Check: the test run must show Result=success and ExecMainStatus=0; review logs on failure.
sudo systemctl show vps-backup.service -p Result -p ExecMainStatus
```

```bash
# VPS; no placeholders. Enable only after the service's test snapshot is verified off-box.
sudo systemctl enable --now vps-backup.timer
# Check: require a next scheduled run, then inspect a real timer-run snapshot after it fires.
systemctl list-timers vps-backup.timer
```

Set storage retention deliberately; inspect `restic forget --dry-run` before any deletion, and keep deletion credentials off the VPS where practical. Schedule repository/data checks and repeat isolated restores. Configure the receiver from step 11 to alert on failed AND missing backup runs; a timer alone is not monitored recovery.
Read: [backup](https://restic.readthedocs.io/en/stable/040_backup.html), [restore](https://restic.readthedocs.io/en/stable/050_restore.html), [repository checks](https://restic.readthedocs.io/en/stable/045_working_with_repos.html), [systemd timers](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html).

## Checklist

Tick only after observing the result; record a reason for anything not applicable, and keep evidence private.

| Done | Check |
|---|---|
| [ ] | Console/snapshot recovery works; root rescue shell stays open through access changes. |
| [ ] | Updates/dry run succeed; security timers and required restarts/reboot checked. |
| [ ] | Pro eligibility and actual ESM/Livepatch states reviewed, or coverage gap recorded. |
| [ ] | Sudo providers patched; new user elevates with a password; policy validates. |
| [ ] | Fresh key-only login and sudo work before AND after SSH reload. |
| [ ] | Host/cloud firewalls allow SSH first; outside IPv4/IPv6 tests match intended exposure. |
| [ ] | SSH blocking enforces a test ban; console unban and fresh login work. |
| [ ] | Admin services, Docker publications and alternate proxy/tunnel paths are private. |
| [ ] | Website maintained; secrets rejected; login, uploads and integrations still work. |
| [ ] | Cloudflare proxy works; origin bypass rejected on every assigned address; account-bound origin authentication checked. |
| [ ] | Sysctls persist if chosen; service inventory and AppArmor confinement reviewed. |
| [ ] | Previous-boot logs retained; real login notification received off-box. |
| [ ] | Off-box backup, isolated app/database restore, schedule, retention and missed/failure alerts tested. |

## Credits / further reading

- [imthenachoman: How To Secure A Linux Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server)
- [dev-sec hardening collection](https://github.com/dev-sec/ansible-collection-hardening)
- [CIS Ubuntu Linux Benchmarks](https://www.cisecurity.org/benchmark/ubuntu_linux) — further reading, not a compliance claim.
- [Canonical Ubuntu Server documentation](https://documentation.ubuntu.com/server/) and the official references linked above.

Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — Bear Builds; see [LICENSE](LICENSE).
