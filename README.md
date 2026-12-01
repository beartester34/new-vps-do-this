# New Linux VPS? Do this.

**Secure a fresh Ubuntu VPS in about an hour, step by step.**

[![Ubuntu 24.04 | 26.04](https://img.shields.io/badge/Ubuntu-24.04_%7C_26.04-E95420?style=flat-square&logo=ubuntu&logoColor=white)](#before-you-start) [![Debian 12 | 13](https://img.shields.io/badge/Debian-12_%7C_13-A81D33?style=flat-square&logo=debian&logoColor=white)](#pick-your-distro) [![Rocky / Alma 9 | 10](https://img.shields.io/badge/Rocky_%2F_Alma-9_%7C_10-10B981?style=flat-square)](#other-distros-rocky--alma-linux-910) [![License CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-2563EB?style=flat-square)](LICENSE) [![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24710498-1682D4?style=flat-square)](https://doi.org/10.5281/zenodo.24710498) [![Based on real attack data](https://img.shields.io/badge/Based_on-real_attack_data-0F766E?style=flat-square)](https://github.com/beartester34/bearbuilds-honeynet)

For beginners setting up a fresh Ubuntu 24.04 LTS or 26.04 LTS VPS, by hand, from top to bottom.
Reduce unnecessary exposure before installing applications; [honeynet context](https://github.com/beartester34/bearbuilds-honeynet).
This is a starting baseline, not a guarantee or a compliance audit; existing production servers and gateways need a separate plan.

## Pick your distro

Ubuntu 24.04/26.04 remains the main path. Debian 12 **bookworm** and 13 **trixie** follow the same sequence with the 🐧 notes; do not mix repositories between distributions or releases.

| Distro | Supported | Notes |
|---|---|---|
| Ubuntu | 24.04 LTS / 26.04 LTS | Full guide; the commands below are the main path. |
| Debian | 12 (bookworm) / 13 (trixie) | Full guide with the Debian notes; skip Ubuntu Pro. |
| Rocky / Alma Linux | 9 / 10 | Use the [Other distros table](#other-distros-rocky--alma-linux-910), not the APT/UFW/AppArmor commands verbatim. |

## At a glance

| # | Step | What it stops | Time | Risk if you skip |
|---:|---|---|---|---|
| 1 | [Updates + automatic patches](#1-update--unattended-upgrades) | Known bugs left unpatched | 10 min | 🔴 high |
| 2 | [Ubuntu Pro coverage](#2-ubuntu-pro-free-tier) | Overlooked patch-coverage gaps | 5 min | 🟠 medium |
| 3 | [New sudo user](#3-new-sudo-user--sudo-hardening) | Routine use of root and password-free admin access | 10 min | 🔴 high |
| 4 | [SSH keys only](#4-ssh-keys-only) | Password logins and direct root SSH | 15 min | 🔴 high |
| 5 | [Firewall: SSH first](#5-firewall-allow-ssh-first) | Unwanted access to listening services | 5 min | 🔴 high |
| 6 | [Fail2ban](#6-brute-force-blocking-fail2ban) | Repeated failed SSH login attempts | 5 min | 🟠 medium |
| 7 | [Private admin services](#7-keep-aiadmin-services-private) | Public access to tools and control panels | 10 min | 🔴 high |
| 8 | [Website basics](#8-wordpressweb-basics) | Exposed secrets and neglected web software | 15+ min | 🔴 high |
| 9 | [Cloudflare + origin protection](#9-cloudflare-in-front) | Direct access around the web proxy | 20+ min | 🔴 high |
| 10 | [Kernel, services + AppArmor](#10-kernelsysctl--remove-unused-services--apparmor) | Unneeded services and missing confinement | 10+ min | 🟠 medium |
| 11 | [Logs + login alerts](#11-logs-and-login-alerts) | Log loss and unnoticed logins | 15+ min | 🟠 medium |
| 12 | [Off-box backups + restore](#12-backups-off-the-box-restic--test-a-restore) | Data loss without a tested recovery path | 30+ min | 🔴 high |

**Do now:** [Day 1 baseline · steps 1–7](#day-1-baseline) → **When adding services:** [Next · steps 8–12](#next) → **Keep a record:** [Checklist](#checklist).

Time is a suggested hands-on budget, not a measured runtime. Downloads, reboots, troubleshooting and restore tests can take longer; do not rush a safety check to meet it. Risk labels apply when the step is relevant to your server, not as a score or guarantee.

[Before you start](#before-you-start) · [Glossary](#glossary) · [Credits / further reading](#credits--further-reading)

---

## Before you start

> [!WARNING]
> Take a provider snapshot and actually open its web console. This is your rescue path if SSH stops working.
>
> Keep your current SSH session open throughout access changes. Do not change the SSH port in this guide.
>
> In that original session, keep a root shell before touching accounts, SSH or provider passwordless-sudo rules:

<details>
<summary>🐧 Debian: minimal-image bootstrap, only if sudo or adduser is missing</summary>

Use the provider's **root console**, not newly enabled password-root SSH. If both packages are already present, skip this block. Inspect existing files first; keep this console/root shell open. The first-boot wait is only for an interactive console, never a cloud-init `bootcmd`/`runcmd` script.

```bash
# DEBIAN ROOT CONSOLE; no placeholders. Do not use sudo before it is installed.
if command -v cloud-init >/dev/null 2>&1; then
    cloud-init status --wait
fi
# STOP on provisioning errors; do not continue to APT until they are resolved.
backup=$(mktemp -d /root/vps-debian-bootstrap.XXXXXX)
cp -a /etc/apt "$backup/apt.bak"
if [ -e /etc/sudoers ]; then cp -a /etc/sudoers "$backup/sudoers.bak"; fi
if [ -d /etc/sudoers.d ]; then cp -a /etc/sudoers.d "$backup/sudoers.d.bak"; fi
printf 'Backup: %s\n' "$backup"
apt update
apt install sudo adduser
# Check: sudo policy must parse; create/test the named administrator in step 3.
visudo -c
```

**✅ Check:** Provisioning completed, `sudo`/`adduser` are installed and the policy parses. Continue with the shared root-shell check below; being root does not yet prove the new user's sudo path.

</details>

```bash
# VPS; no placeholders. If already root, skip sudo -i.
sudo -i
# Check: this must print 0; keep this root shell open.
id -u
```

> [!IMPORTANT]
> Commands run on the VPS unless labelled COMPUTER. Read and run one command at a time; stop on unexpected errors.
>
> Replace every `<PLACEHOLDER>` with your own value, keeping shell quotes. Never paste literal angle brackets.

- `<YOUR_USER>` is a new lowercase login; `<SSH_PORT>` is the existing listener; `<VPS_HOST>` is your server address.
- Before any edit, inspect the named file/directory. If our proposed filename already exists, read it first; do not blindly replace it or a symlink.
- Backups below use fresh root-only directories and `.bak` names. Keep their printed paths private; remove old backups only after reviewing recovery needs and disk space.

> [!TIP]
> `sudo nano FILE` opens an editor: save with Ctrl+O, Enter, then Ctrl+X. Do not change files managed by another tool without understanding that tool.

Have a passphrase-protected SSH key on your COMPUTER. Never copy its private file to the VPS. If you need a key, choose an unused path first; refuse any overwrite prompt:

```bash
# COMPUTER; <YOUR_KEY_FILE> is a NEW private-key path, not an existing key.
ssh-keygen -t ed25519 -f '<YOUR_KEY_FILE>'
# Check: note the public-key fingerprint, not the private key contents.
ssh-keygen -lf '<YOUR_KEY_FILE>.pub'
```

Use your computer's SSH terminal and the provider console side by side. Verify the server's SSH host-key fingerprint through the trusted console before accepting it on your computer.

---

<a name="day-1-baseline"></a>

## Day 1 baseline — steps 1–7, do now

Work from top to bottom. Keep the original root shell and provider console available through every access change.

### 1. Update + unattended-upgrades

**Why:** Apply security fixes now and keep future security updates running automatically.

Wait for first-boot provisioning/package work to finish; never delete APT lock files. Confirm the release, space and package sources, then review upgrade prompts rather than blindly accepting removals.

<details>
<summary>🐧 Debian: cloud-init and security-update origins</summary>

On a cloud image with `cloud-init` installed, run `sudo cloud-init status --wait` from your interactive session before package/account edits; stop on errors and retain its provisioning/network components. A minimal image without it needs no installation just for this guide. Review cloud-managed SSH/sudo files rather than fighting provisioning overrides.

Use the APT/install/reconfigure commands below on Debian too, but the dry run must allow **Debian security origins**, not Ubuntu's. Review `Unattended-Upgrade::Origins-Pattern` in the packaged `50unattended-upgrades`: retain the Debian defaults, including `origin=Debian`, `label=Debian-Security` and `codename=${distro_codename}-security` (`bookworm-security` or `trixie-security`). Do not paste Ubuntu `Allowed-Origins` or select an unpinned `stable` suite that could follow a different release. The shared `/etc/apt` backup covers any reviewed changes.

```bash
# DEBIAN VPS; no placeholders. Read-only inspection, after installing/reconfiguring below.
apt-cache policy
apt-config dump | grep -E 'Unattended-Upgrade::(Origins-Pattern|Allowed-Origins)'
# Check: successful dry run must include the installed release's Debian security origin.
sudo unattended-upgrade --dry-run --debug
```

**✅ Check:** Provisioning is finished and the effective policy includes this Debian release's security archive. Review package/architecture coverage against Debian's security/LTS documentation; automation does not extend support.

</details>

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

🐧 **Debian:** `/var/run/reboot-required` is not a reliable Debian-wide reboot indicator. Review kernel/library upgrades and affected processes; plan and verify the necessary console reboot/restarts even when the flag is absent. Do not treat Ubuntu Livepatch as a Debian restart plan. **✅ Check:** Running services/kernel reflect the installed fixes after the planned maintenance.

**✅ Check:** The security-update dry run succeeds, timers are reviewed, and any required restarts or reboot are checked.

Read: [Canonical automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/).

### 2. Ubuntu Pro free tier

🐧 **Debian:** **Ubuntu Pro is Ubuntu-only: skip this entire step**, including `ubuntu-pro-client`, `pro attach`, `pro fix` and Livepatch commands. Debian security updates use its security/LTS repositories and step 1's `unattended-upgrades`, not a Pro subscription. **✅ Check:** Debian security origins and the unattended-upgrade dry run passed; mark Pro not applicable.

**Why:** Review the security coverage actually available to this machine, rather than assuming every service is covered.

Ubuntu Pro has a free personal tier, subject to [Canonical's terms](https://canonical.com/legal/ubuntu-pro/personal). Check eligibility for your cloud deployment; do not assume every VPS qualifies. If ineligible, record the coverage gap and keep ordinary security updates on.

```bash
# VPS; no placeholders. Install the client if missing; inspect before attaching.
sudo apt install ubuntu-pro-client
# Check: if already attached, keep that attachment and skip the next block.
pro status --all
```

> [!NOTE]
> If eligible and unattached, use your dashboard token below. A token on a command line can appear in history/process arguments; the safer alternative is `sudo pro attach` and its browser flow, instead of the token command. Do not publish tokens or attach codes.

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

**✅ Check:** Eligibility and actual ESM/Livepatch states are reviewed; record any coverage gap instead of claiming protection.

Read: [Pro attach](https://documentation.ubuntu.com/pro-client/en/latest/howtoguides/how_to_attach/), [status columns](https://documentation.ubuntu.com/pro-client/en/latest/references/commands/), [Livepatch](https://documentation.ubuntu.com/pro-client/en/latest/howtoguides/enable_livepatch/).

### 3. New sudo user + sudo hardening

**Why:** Use a named administrator with a tested password-protected sudo path, not routine root access.

> [!WARNING]
> Keep the original root shell open. Ubuntu switched the default sudo implementation to sudo-rs in 25.10, including 26.04; images can differ. Keep every installed provider patched; do not switch providers just to copy a setting.

**Inspect the installed provider.**

<details>
<summary>🐧 Debian: replace ONLY the Ubuntu provider/CVE inspection below</summary>

Use the **`sudo` package** on Debian 12/13; minimal images may need the root-console bootstrap above for `sudo` and `adduser`. Debian 13 also offers `sudo-rs`, but Ubuntu's default-provider switch is not a Debian default. Inspect what is actually installed; do not switch providers for this guide.

```bash
# DEBIAN VPS; no placeholders. Read-only alternative to the next Ubuntu inspection block.
sudo --version
readlink -f /usr/bin/sudo
apt-cache policy sudo sudo-rs
# Check: validate the installed provider's effective policy before account changes.
sudo visudo -c
```

No `sudo-rs` candidate on Debian 12 is expected. Compare Debian packages with the [Debian CVE tracker](https://security-tracker.debian.org/tracker/CVE-2025-32463), not Ubuntu's fixed-version string; apply Debian updates. **Do not run the next Ubuntu inspection block or its Ubuntu-only `pro fix` advice.** Rejoin at **Create and test the replacement account**: the `sudo` group, `adduser`, policy backups/`visudo` and password tests are the same. Keep the original root shell.

**✅ Check:** Debian's installed provider is updated, policy syntax passes, and the shared fresh-login/password-required sudo tests pass before removing provider grants.

</details>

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

**Create and test the replacement account.**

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

**Review provider grants, then shorten the password cache.**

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

**✅ Check:** Installed sudo providers are patched, the full policy validates, and the new user must enter a password to elevate.

Read: [Canonical provider differences](https://documentation.ubuntu.com/server/reference/other-tools/sudo-rs/).

### 4. SSH keys only

**Why:** Remove password and direct root SSH logins; see the [honeynet context](https://github.com/beartester34/bearbuilds-honeynet).

**Install the public key.**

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

> [!WARNING]
> Open a SECOND terminal on your COMPUTER, leaving the original/root session open. `<YOUR_KEY_FILE>` stays on your computer. A local key-passphrase prompt is fine; an account-password fallback is not.

```bash
# COMPUTER; replace <YOUR_KEY_FILE>, <SSH_PORT>, <YOUR_USER> and <VPS_HOST>.
# Check: this must open a genuinely new key-only login, not reuse an old connection.
ssh -o ControlPath=none -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no -i '<YOUR_KEY_FILE>' -p '<SSH_PORT>' '<YOUR_USER>@<VPS_HOST>'
```

> [!WARNING]
> In that second session, repeat `sudo -k`, `sudo -v`, `sudo id -u`: require a sudo password prompt and output `0`. STOP if either login or sudo fails; do not reload SSH yet.

**Validate the configuration before reloading.**

Return to the original root shell. Inspect `/etc/ssh/sshd_config` and its drop-ins first. Ubuntu normally includes `sshd_config.d/*.conf` near the top; first values and `Match` rules can override your intent. Do not alter the port/socket listener or copy obsolete cipher lists.

🐧 **Debian:** The server package is `openssh-server`, the service is **`ssh.service`** (not Rocky's `sshd.service`), and the drop-in path is the same `/etc/ssh/sshd_config.d/`. Use the shared `/etc/ssh` backup, syntax/effective-config checks and `reload ssh.service` below. Confirm the main file's `Include` and any cloud-init drop-ins; do not assume your snippet wins. **✅ Check:** A fresh key login and password-protected sudo work before and after the reload, with rescue sessions still open.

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

> [!WARNING]
> Open another fresh key-only connection and repeat the sudo test after reload, before closing ANY rescue session. If it fails, use the open root shell or provider console: move only the new `.conf` out of the include directory (or restore the specific previous file from `ssh.bak`), run `sudo sshd -t`, then reload and retest.

**✅ Check:** Fresh key-only login and password-protected sudo both work before **and** after the SSH reload.

Read: [Canonical OpenSSH](https://documentation.ubuntu.com/server/how-to/security/openssh-server/), [effective settings](https://man.openbsd.org/sshd).

### 5. Firewall: allow SSH FIRST

**Why:** Limit which services are reachable from outside; see the [honeynet context](https://github.com/beartester34/bearbuilds-honeynet).

> [!WARNING]
> Proceed only after the post-reload key login works. Keep root/console access. At the provider's cloud firewall, allow your actual SSH listener before enabling a deny policy; verify it is attached to this VPS and covers IPv4/IPv6. Save/export its old rules. Restrict SSH sources only if your address is stable and recovery works.

🐧 **Debian:** UFW is **not guaranteed preinstalled**. Keep the `sudo apt install ufw` below, then use the same UFW backups/SSH-first rules; do not run UFW alongside another unmanaged host firewall. **✅ Check:** UFW is installed and active, and a new outside SSH login works on every assigned address family after enabling it.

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

> [!WARNING]
> Enable only after that check. For an intentional public website, use `sudo ufw allow 80/tcp` and `sudo ufw allow 443/tcp` and allow those ports in the cloud firewall; for a Cloudflare-only origin use step 9's restricted rules instead. Keep the firewall backup before either change. Do not open application/admin ports.

```bash
# VPS; no placeholders. Do not reset an existing ruleset.
sudo ufw enable
# Check: require active status and the intended IPv4/IPv6 rules, then test a NEW SSH login.
sudo ufw status verbose
```

From outside, test every intentionally public service and verify other listeners are unreachable on both assigned address families. If locked out, use the provider console to repair SSH rules; `sudo ufw disable` is emergency recovery, not a finished configuration. Cloud rules must be repaired separately.

**✅ Check:** UFW is active, cloud and host rules preserve SSH, and new SSH plus outside IPv4/IPv6 service tests match the intended exposure.

Read: [Canonical firewall guide](https://documentation.ubuntu.com/server/how-to/security/firewalls/).

### 6. Brute-force blocking: fail2ban

**Why:** Block sources making repeated failed SSH logins; see the [honeynet context](https://github.com/beartester34/bearbuilds-honeynet).

Do this only AFTER the new key login, SSH reload and firewall tests pass. Use fail2ban here; do not stack it with an unreviewed CrowdSec firewall bouncer. Inspect `/etc/fail2ban/jail.d/` and existing `.local` files before adding this SSH jail.

🐧 **Debian:** The same `fail2ban python3-systemd` packages and `backend = systemd` jail apply; minimal Debian images may have no `/var/log/auth.log`, so keep the journal backend instead of substituting a missing log file. Retain the shared backups and console unban path. **✅ Check:** The SSH journal match and a controlled external ban prove enforcement, not just successful package installation.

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

**✅ Check:** A controlled external test proves a ban is enforced; console recovery and a fresh administrator login work.

Read: [fail2ban jail settings](https://github.com/fail2ban/fail2ban/blob/master/config/jail.conf), [client commands](https://github.com/fail2ban/fail2ban/blob/master/man/fail2ban-client.1).

### 7. Keep AI/admin services private

**Why:** Keep tool APIs and admin panels off the public internet; see the [honeynet context](https://github.com/beartester34/bearbuilds-honeynet).

Never publicly expose the Docker API, Redis, Ollama, MCP tool servers, n8n's editor, Elasticsearch or similar control panels. Give each service its own unprivileged account and application authentication; Docker-group/socket access is effectively root. Separate intentional public webhooks from admin interfaces.

> [!IMPORTANT]
> Docker-published ports can BYPASS UFW. Use no published port for container-only access, or bind the HOST publication to `127.0.0.1`. In an existing Compose file, replace a broad mapping with `"127.0.0.1:<HOST_PORT>:<CONTAINER_PORT>"`; keep the application's actual ports, volumes and other settings. Do not add host networking or disable Docker's firewall management to work around a problem.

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

**✅ Check:** Admin listeners and Docker publications are private, with no alternate public route through a reverse proxy or tunnel.

Read: [Docker/UFW behavior](https://docs.docker.com/engine/network/packet-filtering-firewalls/), [port publishing](https://docs.docker.com/engine/network/port-publishing/).

**Day 1 checkpoint:** Record the results in the [checklist](#checklist). Do not count a running service as a passed reachability or recovery test.

---

<a name="next"></a>

## Next — steps 8–12, when you add websites/Cloudflare/backups

Continue in order as you add services. Website and Cloudflare work is conditional; the checks below still need real evidence before you mark them done.

### 8. WordPress/web basics

**Why:** Keep website software maintained and secrets out of public responses.

> [!NOTE]
> Skip if there is no website; do not install a web server just for this step. Back up the database/content before upgrades. Keep the web server, PHP/runtime, WordPress core, plugins and themes supported and updated; remove unused extensions and never use untrusted “nulled” packages.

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

> [!IMPORTANT]
> Test the normal page, login, uploads and required webhooks too. If a secret was exposed, rotate it; hiding the file is not enough.

**✅ Check:** Secret paths return 403/404, not redirects or successful responses; normal pages, login, uploads and required integrations still work.

Read: [WordPress hardening](https://developer.wordpress.org/advanced-administration/security/hardening/), [Nginx location matching](https://nginx.org/en/docs/http/ngx_http_core_module.html#location).

### 9. Cloudflare in front

**Why:** Keep the proxy path working while rejecting direct access that bypasses it.

Skip if you are not using Cloudflare. Otherwise enable the DNS proxy for each intended web hostname and use Full (strict) origin TLS. Confirm the app works through the proxy before restricting its origin. Back up the actual web-server/TLS configuration before editing it, and save/export cloud firewall rules.

**Choose ONE origin path:**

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

> [!WARNING]
> Now delete the old broad web allows in both firewalls, one at a time. For UFW use `sudo ufw delete <RULE_NUMBER>` with the current listing; numbers change after deletion, so list again each time. Check with `sudo ufw status numbered`: a leftover “Anywhere” web allow defeats the restriction. For Tunnel remove obsolete public web allows entirely. Never delete the SSH recovery rule.

Cloudflare ranges are shared, so they do not identify YOUR account. If using Authenticated Origin Pulls, require YOUR OWN zone-level or per-hostname client certificate and configure the origin to trust only its dedicated issuing CA/certificate; the shared global AOP certificate is NOT account-bound authentication. Do not confuse the origin's server certificate with this client certificate. Follow the linked setup for your web server; test that a missing or untrusted client certificate is rejected from an allowed test path. If custom AOP is unavailable, use Tunnel or another account-bound mechanism, not a false claim of account isolation.

**Test both paths from outside.**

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

> [!IMPORTANT]
> These preserve hostname/SNI while bypassing DNS. A TLS trust error alone is NOT a firewall pass: TCP reached the origin. For an Origin CA certificate, repeat using `--cacert '<ORIGIN_CA_FILE>'` with the trusted CA; never use `-k`. AOP-only rejection must be a deliberate client-certificate failure, not an unrelated server-certificate error. Confirm with origin logs and repeat the normal proxied request. Review available WAF rules without assuming they patch vulnerable plugins.

**✅ Check:** The proxy serves the expected app over valid TLS; direct access fails on every assigned origin address, and account-bound origin authentication is tested.

Read: [origin restrictions](https://developers.cloudflare.com/fundamentals/concepts/cloudflare-ip-addresses/), [AOP levels/setup](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/), [Tunnel](https://developers.cloudflare.com/tunnel/), [curl](https://curl.se/docs/manpage.html).

### 10. Kernel/sysctl + remove unused services + AppArmor

**Why:** Review unused services and application confinement without blindly changing Ubuntu's networking defaults.

**Optional: kernel drop-in.**

Keep Ubuntu's networking defaults unless you understand the workload: do not blindly disable IPv6, forwarding or router advertisements. This small OPTIONAL drop-in restricts kernel-address/log exposure and can affect debugging; skip conflicting managed settings rather than overwrite them. Use this ONE file for this guide's sysctls.

<details>
<summary>Show commands</summary>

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

</details>

If reverting, restore/remove only this file AND restore the recorded runtime values; removing a drop-in alone does not undo active settings. Later drop-ins can override it, so reboot verification matters.

**Inventory services and check AppArmor.**

<details>
<summary>🐧 Debian: install AppArmor inspection tools if missing</summary>

AppArmor is enabled by default on standard Debian 12/13 installations, but provider/minimal kernels and installed profiles can differ. Inspect existing profiles before package changes; installing tools alone does not prove kernel support or application confinement. Keep Debian's networking defaults for the optional sysctl section too.

```bash
# DEBIAN VPS; no placeholders. Preserve any existing local profiles before installation.
backup=$(sudo mktemp -d /root/vps-debian-apparmor.XXXXXX)
if [ -d /etc/apparmor.d ]; then sudo cp -a /etc/apparmor.d "$backup/apparmor.d.bak"; fi
printf 'Backup: %s\n' "$backup"
sudo apt install apparmor apparmor-utils
# Check: require Y, then inspect enforcing profiles for the actual applications.
cat /sys/module/apparmor/parameters/enabled
sudo aa-status
```

If disabled/unsupported, stop and use Debian's bootloader/kernel guidance with separate backups and console recovery; do not blindly paste boot flags. Keep AppArmor enabled and review enforcing versus complain/unconfined processes. **✅ Check:** Kernel support is active and the applications you rely on have reviewed enforcing profiles, not merely installed utilities.

</details>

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

**✅ Check:** Any chosen sysctls survive a planned reboot, unused listeners are gone, and actual AppArmor enforcement is reviewed.

Read: [kernel settings](https://docs.kernel.org/admin-guide/sysctl/kernel.html), [Canonical AppArmor](https://documentation.ubuntu.com/server/how-to/security/apparmor/).

### 11. Logs and login alerts

**Why:** Retain useful evidence and receive a real notification when a new SSH key login occurs.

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

> [!IMPORTANT]
> Do not tick this step until the notification actually arrives; an agent's running status is insufficient.

**✅ Check:** Previous-boot logs remain available, and the test key login produces a received off-box notification.

Read: [journald settings](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html).

### 12. Backups off the box: restic + test a restore

**Why:** Recover from a lost or compromised VPS using encrypted off-box backups you have actually restored.

**Create the remote repository and back up reviewed data.**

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

**Restore the exact snapshot before relying on it.**

> [!WARNING]
> Treat partial/unreadable-file results as failure. Restore that EXACT snapshot to a fresh protected directory, never over the live system. Ensure enough space; restored secrets need the same protection as originals.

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

**Prepare credentials for scheduled backups.**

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

**Advanced: configure and test the backup timer.**

For the timer example, keep all placeholder paths free of spaces, percent signs and quotes; otherwise use systemd's documented quoting/escaping. Backend credentials must be available noninteractively to root, not only in your current shell. A database export also needs its own successful schedule BEFORE this job; do not schedule stale exports.

<details>
<summary>Show commands</summary>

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

</details>

Set storage retention deliberately; inspect `restic forget --dry-run` before any deletion, and keep deletion credentials off the VPS where practical. Schedule repository/data checks and repeat isolated restores. Configure the receiver from step 11 to alert on failed AND missing backup runs; a timer alone is not monitored recovery.

**✅ Check:** The exact snapshot restores into a working isolated app/database; scheduled off-box backups, retention and failed/missed-run alerts are tested.

Read: [backup](https://restic.readthedocs.io/en/stable/040_backup.html), [restore](https://restic.readthedocs.io/en/stable/050_restore.html), [repository checks](https://restic.readthedocs.io/en/stable/045_working_with_repos.html), [systemd timers](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html).

---

## Other distros (Rocky / Alma Linux 9–10)

This is a **translation table**, not an extra script to run after the Ubuntu path. Use the numbered steps' reasoning, placeholders and reachability/recovery tests, substituting the entries below. Commands target the distributions' standard `dnf` tooling on 9/10, not an optional DNF5 migration. Run one command at a time; a semicolon is not permission to continue after an error.

> [!WARNING]
> Keep the provider snapshot/console and original root shell. Before **each** change, use a fresh root-only backup directory as in the matching main step, copying the row's named files/directories with `sudo cp -a` before editing. Include account databases before user changes; export cloud rules. Replace `<YOUR_USER>`, `<SSH_PORT>` and `<ZONE>` with the tested administrator, current listener and zone actually governing its interface/source. Never change SSH ports here. If sudo is absent, bootstrap its package from the retained root console, not by opening password-root SSH.

| Step | Ubuntu/Debian | Rocky/Alma |
|---|---|---|
| 1 · Packages | `apt update` / `apt upgrade` / `apt install` | Back up `/etc/dnf` and `/etc/yum.repos.d`; review `sudo dnf update` and install needed tools with `sudo dnf install nano`. No APT commands here. **✅ Check:** Review `dnf list --updates`, restart affected services and verify the running kernel after a planned console reboot. |
| 1 · Automatic security updates | `unattended-upgrades` | `sudo dnf install dnf-automatic`; back up `/etc/dnf/automatic.conf`, then use `sudo nano /etc/dnf/automatic.conf` to set `upgrade_type = security` under `[commands]`; review its reboot policy and leave automatic reboots off unless planned. `sudo systemctl enable --now dnf-automatic-install.timer` installs updates on standard 9/10 (download/notify timers do not). **✅ Check:** `systemctl status dnf-automatic-install.timer`; inspect actual update-run logs/results and alert on failed/missed runs. Security-only coverage depends on the enabled repositories' advisory metadata. |
| 2 · Pro | Ubuntu only; Debian skips | Skip Ubuntu Pro, `pro fix` and Canonical Livepatch. Use distro-supported updates; do not infer that optional live patching covers this kernel. **✅ Check:** Record actual repository/support coverage and required restarts instead of a Pro status. |
| 3 · Sudo/user | `sudo` package and `sudo` group | `sudo dnf install sudo`; back up `/etc/passwd`, `/etc/group`, `/etc/shadow`, `/etc/gshadow`, `/etc/sudoers` and `/etc/sudoers.d`. For a **new** account only: `sudo useradd -m '<YOUR_USER>'`; `sudo passwd '<YOUR_USER>'`; `sudo usermod --append -G wheel '<YOUR_USER>'`. With `sudo visudo`, verify the password-required `%wheel ALL=(ALL) ALL` grant, not its `NOPASSWD` alternative; retain step 3's tested cache/policy procedure. **✅ Check:** `sudo visudo -c`; a fresh user login must require its own password after `sudo -k` / `sudo -v`, then `sudo whoami` prints `root`. |
| 4 · SSH drop-ins | `/etc/ssh/sshd_config.d/`; `ssh.service` | Same drop-in directory and first-value/`Match` checks; back up all of `/etc/ssh` before using step 4's authentication snippet. Inspect cloud/provider files and keep system crypto policies; FIPS-enabled hosts need a supported key type instead of blindly using Ed25519. Only after the new key/sudo login and effective settings pass: `sudo sshd -t` then `sudo systemctl reload sshd.service`. **✅ Check:** `systemctl is-active sshd.service` plus a fresh key-only login/sudo test before closing rescue sessions. |
| 5 · Firewall, SSH FIRST | UFW | `sudo dnf install firewalld`; back up `/etc/firewalld`. `sudo firewall-cmd --state` must report running; if inactive, **stop** and stage/start it from the provider console using the official guide, not an unprepared remote enable. `sudo firewall-cmd --get-active-zones` identifies the relevant `<ZONE>`; review `sudo firewall-cmd --zone='<ZONE>' --list-all` and its `--permanent` equivalent. Allow the **current** SSH port in both scopes: `sudo firewall-cmd --zone='<ZONE>' --add-port='<SSH_PORT>/tcp'`; `sudo firewall-cmd --permanent --zone='<ZONE>' --add-port='<SSH_PORT>/tcp'`. No reload is needed for that paired addition. Review/remove unwanted allows in both scopes; a trusted/ACCEPT zone or leftover broad services is not lockdown. After a fresh SSH test succeeds, `sudo systemctl enable firewalld` preserves startup without restarting it. **✅ Check:** `systemctl is-enabled firewalld` must show enabled; list both rulesets and test outside IPv4/IPv6 exposure again, including after a planned reboot. Keep the cloud SSH allow and never reset blindly. |
| 6 · Fail2ban / CrowdSec | APT packages; systemd-journal SSH jail | Back up `/etc/yum.repos.d` before enabling repositories: `sudo dnf install dnf-plugins-core`; `sudo dnf config-manager --set-enabled crb`; `sudo dnf install epel-release`; then `sudo dnf install fail2ban fail2ban-firewalld fail2ban-systemd`. Back up `/etc/fail2ban` and `/etc/firewalld` before configuring step 6's SSH jail; omit its UFW-specific backup paths. Inspect the firewalld action and journal backend supplied by these packages before enabling/restarting. **Do not assume CrowdSec is an EPEL package** or stack its bouncer with this path. **✅ Check:** `sudo fail2ban-client -t` and `sudo fail2ban-client status sshd`, then the same controlled ban/console-unban and fresh-login tests. |
| 7 · Docker/private services | Docker publications can bypass UFW | Docker also integrates with firewalld using its own `docker` zone and forwarding policy: **a firewalld host-port rule is not proof a published container port is private**. Preserve the Compose backup and loopback-only `127.0.0.1:<HOST_PORT>:<CONTAINER_PORT>` publication from step 7; do not disable Docker firewall management or SELinux to fix it. **✅ Check:** Inspect real publications and test externally on IPv4/IPv6, including alternate proxy/tunnel routes. |
| 8–9 · Website/origin | Back up actual web config; UFW source rules if relevant | Use the installed web server's real paths, not an assumed Debian site layout. Back up its config/TLS files and `/etc/firewalld`; translate origin restrictions into source-limited firewalld rich rules in **runtime and permanent** configurations for every current Cloudflare IPv4/IPv6 range. Remove all broad web service/port allows only after the narrow rules work; preserve SSH and do not assume this filters Docker publications. **✅ Check:** Keep every step 8/9 secret-path, normal-site, proxy/direct-origin and account-bound authentication test. |
| 10 · Confinement/services | AppArmor; optional reviewed sysctls | **Keep SELinux enforcing**, not AppArmor installation commands. `getenforce`; `sestatus`. Fix specific labels/policy with distro guidance, not a global disable or permissive workaround. Back up `/etc/selinux/config` and any local policy before an intentional change; a disabled image needs a planned relabel/recovery procedure, not blind enablement. Back up `/etc/sysctl.d` if using the optional shared drop-in. **✅ Check:** Runtime/configured SELinux modes are enforcing, actual service confinement is reviewed, and any selected sysctls survive a planned reboot. |
| 11 · Logs/alerts | Persistent journald; `ssh.service` login events | Keep step 11's `/etc/systemd` backup, retention settings and off-box notification test; substitute `sudo journalctl -u sshd.service --since '10 minutes ago' --no-pager --grep='Accepted publickey'`. **✅ Check:** The previous boot remains available and a fresh key login produces a received off-box alert, not just a local event. |
| 12 · Backups | `apt install restic`; restore and timer checks | With reviewed EPEL/CRB enabled as above: `sudo dnf install restic`. Keep the same protected config/unit backups, credential placeholders and exact-snapshot isolated restore procedure. **✅ Check:** A restored app/database works and scheduled off-box snapshots plus missed/failure alerts are verified; installing a package is not a restore test. |

Official command references and EPEL package metadata are listed in [Credits](#credits--further-reading). Container package checks establish availability, **not** booted-system SSH/firewall/SELinux/timer behavior; perform the live checks on your own VPS before ticking anything.

---

## Checklist

Copy this task list into an issue or your own notes. Complete the Day 1 items first, then the relevant Next items.

Tick only after observing the result; record a reason for anything not applicable, and keep evidence private.

- [ ] Console/snapshot recovery works; root rescue shell stays open through access changes.
- [ ] Updates/dry run succeed; security timers and required restarts/reboot checked.
- [ ] Ubuntu: Pro eligibility and actual ESM/Livepatch states reviewed, or coverage gap recorded; other distros: Pro marked not applicable and distro support reviewed.
- [ ] Sudo providers patched; new user elevates with a password; policy validates.
- [ ] Fresh key-only login and sudo work before AND after SSH reload.
- [ ] Host/cloud firewalls allow SSH first; outside IPv4/IPv6 tests match intended exposure.
- [ ] SSH blocking enforces a test ban; console unban and fresh login work.
- [ ] Admin services, Docker publications and alternate proxy/tunnel paths are private.
- [ ] Website maintained; secrets rejected; login, uploads and integrations still work.
- [ ] Cloudflare proxy works; origin bypass rejected on every assigned address; account-bound origin authentication checked.
- [ ] Sysctls persist if chosen; service inventory and AppArmor (Ubuntu/Debian) or enforcing SELinux (Rocky/Alma) confinement reviewed.
- [ ] Previous-boot logs retained; real login notification received off-box.
- [ ] Off-box backup, isolated app/database restore, schedule, retention and missed/failure alerts tested.

## Glossary

| Term | Plain English |
|---|---|
| Drop-in | A small configuration file read alongside a main configuration; ordering and overrides matter. |
| CIDR | A compact way to write a range of IP addresses, used here for firewall source rules. |
| Origin | Your actual web server behind Cloudflare, rather than the proxy visitors connect to. |
| [ESM](https://documentation.ubuntu.com/pro-client/en/latest/explanations/about_esm/) | Expanded Security Maintenance: Ubuntu Pro's additional package security coverage. Check actual eligibility and service state. |
| [Livepatch](https://documentation.ubuntu.com/pro-client/en/latest/howtoguides/enable_livepatch/) | Security patches for a supported running kernel without rebooting for those patches; not a replacement for all reboots. |
| [sudo-rs](https://documentation.ubuntu.com/server/reference/other-tools/sudo-rs/) | A Rust-based implementation of sudo. Its supported settings differ from sudo.ws; inspect what your image actually uses. |

## Credits / further reading

- [imthenachoman: How To Secure A Linux Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server)
- [dev-sec hardening collection](https://github.com/dev-sec/ansible-collection-hardening)
- [CIS Ubuntu Linux Benchmarks](https://www.cisecurity.org/benchmark/ubuntu_linux) — further reading, not a compliance claim.
- [Canonical Ubuntu Server documentation](https://documentation.ubuntu.com/server/) and the official references linked above.
- Debian: [sudo and administrator groups](https://wiki.debian.org/sudo), [SSH](https://wiki.debian.org/SSH), [systemd service names](https://wiki.debian.org/systemd/), [unattended upgrades](https://wiki.debian.org/UnattendedUpgrades), [AppArmor](https://wiki.debian.org/AppArmor/HowToUse) and [security/LTS coverage](https://wiki.debian.org/LTS/Using). Use Debian advisories/package versions, not Ubuntu's Pro output.
- Cloud images: [Debian Cloud](https://wiki.debian.org/Cloud) and [wait for cloud-init](https://cloudinit.readthedocs.io/en/latest/howto/wait_for_cloud_init.html); wait for provisioning without removing its components.
- Rocky commands: [DNF/package management](https://docs.rockylinux.org/books/admin_guide/13-softwares/), [accounts/useradd](https://docs.rockylinux.org/books/admin_guide/06-users/) and [backup/copy commands](https://docs.rockylinux.org/books/admin_guide/03-commands/); Red Hat's [password-required wheel/sudo access](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-sudo-access_configuring-basic-system-settings).
- Automatic updates: [Rocky dnf-automatic installation](https://docs.rockylinux.org/guides/security/dnf_automatic/), Red Hat's [EL9 timer modes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/htmlsingle/managing_software_with_the_dnf_tool/index) and [EL10 security-update install timer](https://docs.redhat.com/en/documentation/Red_Hat_Enterprise_Linux/10/html/risk_reduction_and_recovery_operations/managing-and-monitoring-security-updates). Use the install timer deliberately, not a download-only timer.
- Rocky/Alma networking and confinement: [Rocky firewalld](https://docs.rockylinux.org/guides/security/firewalld-beginners/), [Red Hat firewalld/rich rules](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_firewalls_and_packet_filters/using-and-configuring-firewalld_firewall-packet-filters), [Red Hat SSH drop-ins/reload and FIPS key caveat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/securing_networks/using-secure-communications-between-two-systems-with-openssh), [SSH configuration testing](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/automating_system_administration_by_using_rhel_system_roles/configuring-the-openssh-server-and-client-by-using-rhel-system-roles), [Rocky SELinux](https://docs.rockylinux.org/guides/security/learning_selinux/) and [Docker/firewalld integration](https://docs.docker.com/engine/network/packet-filtering-firewalls/).
- SSH journal unit: [Red Hat's login-event verification](https://docs.redhat.com/en/documentation/red_hat_satellite/6.19/html/managing_hosts/configuring-and-setting-up-remote-jobs); use `journalctl -u sshd` on Rocky/Alma, not Debian's `ssh` unit.
- EPEL/CRB: [AlmaLinux extra repositories](https://wiki.almalinux.org/repos/Extras), [Rocky repository IDs](https://docs.rockylinux.org/teams/rel_eng/repo/) and Fedora's official EPEL metadata for [fail2ban](https://packages.fedoraproject.org/pkgs/fail2ban/fail2ban/), [firewalld integration](https://packages.fedoraproject.org/pkgs/fail2ban/fail2ban-firewalld/), [journal integration](https://packages.fedoraproject.org/pkgs/fail2ban/fail2ban-systemd/) and [restic](https://packages.fedoraproject.org/pkgs/restic/restic/). Repository additions require a trust/coverage review, not blind third-party installs.

Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — Bear Builds; see [LICENSE](LICENSE).

made by Sunny Raghvendra Singh (Bear Builds)

[Back to the overview ↑](#at-a-glance)
