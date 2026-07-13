# Debian VPS Hardening Guide for a Public SaaS Platform

A repeatable, lockout-safe baseline for preparing a new Debian VPS before installing a public SaaS application that may store customer documents or other sensitive business data.

This guide uses:

- Debian 12 or Debian 13
- OpenSSH with public-key authentication
- Tailscale as the private administrative network
- nftables as the host firewall
- Tailscale's normal netfilter mode
- systemd for service management
- AppArmor, auditd, persistent journald, and unattended security updates

The design keeps HTTP and HTTPS public while making SSH reachable only through Tailscale.

> [!IMPORTANT]
> Keep the VPS provider's browser, serial, or recovery console available until you have completed the reboot test. Keep at least one known-working SSH session open while changing SSH or firewall settings.

> [!WARNING]
> Do not use `flush ruleset` on a server running Tailscale in its normal netfilter mode. It deletes Tailscale's dynamically managed iptables-nft/nftables tables and can interrupt connectivity.

---

## 1. Target architecture

```text
Internet
   |
   +-- TCP 80/443 --> Provider firewall --> Host firewall --> Reverse proxy
   |
   +-- TCP 22 blocked publicly

Administrator device
   |
   +-- Tailscale encrypted network --> tailscale0 --> OpenSSH --> admin user

Application
   |
   +-- Unprivileged service account
   +-- Database bound to localhost/private interface only
   +-- Customer files stored outside the public webroot
   +-- Encrypted off-server backups
```

### Expected public exposure

| Port | Exposure | Purpose |
|---:|---|---|
| 22/TCP | Tailscale only | Administrative SSH |
| 80/TCP | Public | HTTP redirect and certificate validation |
| 443/TCP | Public | Production HTTPS |
| 3306/TCP | Not public | MariaDB/MySQL |
| 5432/TCP | Not public | PostgreSQL |
| 6379/TCP | Not public | Redis |

---

## 2. Define your values

Use values appropriate for each VPS:

```text
ADMIN_USER=ccadmin
SERVER_HOSTNAME=saas-prod-01
PUBLIC_IP=203.0.113.10
TAILSCALE_NAME=saas-prod-01
APP_USER=saasapp
APP_NAME=saasapp
```

The examples below use `ccadmin` and `saasapp`. Replace them where required.

---

## 3. Secure the hosting-provider account

Before configuring Debian:

1. Enable MFA on the hosting-provider account.
2. Remove unused provider API keys.
3. Enable account and console-login notifications where available.
4. Confirm that the browser/serial/recovery console works.
5. Record the correct public IPv4 and IPv6 addresses.
6. Take an initial clean snapshot.
7. Temporarily allow TCP 22 only from your current trusted public IP when the provider supports source restrictions.

Initial provider firewall:

```text
TCP 22   Trusted administrator public IP only
TCP 80   Anywhere, or leave closed until the reverse proxy is installed
TCP 443  Anywhere, or leave closed until the reverse proxy is installed
All other inbound traffic denied
```

Do not remove public TCP 22 until Tailscale-based SSH has been tested from a fresh terminal and after a reboot.

---

## 4. First login and system inspection

Connect using the correct public IP:

```bash
ssh root@PUBLIC_IP
```

Confirm the operating system and network configuration:

```bash
cat /etc/os-release
hostnamectl
ip -br address
ip route
ss -tulpn
systemctl --failed
```

Set a descriptive hostname:

```bash
hostnamectl set-hostname saas-prod-01
```

Update the system:

```bash
apt update
apt full-upgrade -y
```

Install the baseline packages:

```bash
apt install -y \
    sudo \
    openssh-server \
    nftables \
    unattended-upgrades \
    needrestart \
    debian-security-support \
    apparmor \
    apparmor-utils \
    auditd \
    ca-certificates \
    curl
```

Enable OpenSSH:

```bash
systemctl enable --now ssh
systemctl status ssh --no-pager
ss -lntp | grep ':22'
```

Reboot after the initial upgrade:

```bash
reboot
```

Reconnect through the public IP while public SSH is still temporarily permitted:

```bash
ssh root@PUBLIC_IP
```

---

## 5. Create the administrative user

Create a non-root administrator:

```bash
adduser ccadmin
usermod -aG sudo ccadmin
id ccadmin
```

The output from `id ccadmin` should include the `sudo` group.

### Create an SSH key on the administrator workstation

Check for an existing Ed25519 public key:

```bash
ls ~/.ssh/*.pub 2>/dev/null
```

Create one when needed:

```bash
ssh-keygen -t ed25519 -a 100
```

Use a strong passphrase for the private key.

Copy the key to the VPS:

```bash
ssh-copy-id ccadmin@PUBLIC_IP
```

If `ssh-copy-id` is unavailable, display the public key locally:

```bash
cat ~/.ssh/id_ed25519.pub
```

Then create the server-side file as root:

```bash
install -d -m 700 -o ccadmin -g ccadmin /home/ccadmin/.ssh
nano /home/ccadmin/.ssh/authorized_keys
chown ccadmin:ccadmin /home/ccadmin/.ssh/authorized_keys
chmod 600 /home/ccadmin/.ssh/authorized_keys
```

### Mandatory test

Keep the root session open. Open a new terminal and test:

```bash
ssh ccadmin@PUBLIC_IP
sudo whoami
```

The result must be:

```text
root
```

Do not disable root or password authentication until this test succeeds.

---

## 6. Install and connect Tailscale

Download the official installer before running it so it can be inspected:

```bash
curl -fsSL https://tailscale.com/install.sh -o /tmp/tailscale-install.sh
less /tmp/tailscale-install.sh
sudo sh /tmp/tailscale-install.sh
rm /tmp/tailscale-install.sh
```

Enable the daemon:

```bash
sudo systemctl enable --now tailscaled
sudo systemctl status tailscaled --no-pager
```

Connect the VPS to the tailnet:

```bash
sudo tailscale up --hostname=saas-prod-01
```

Open the displayed authorization URL and approve the server.

Verify:

```bash
tailscale status
tailscale ip -4
ip -br address show tailscale0
```

Install Tailscale on the administrator workstation, sign in to the same tailnet, and test:

```bash
tailscale ping saas-prod-01
ssh ccadmin@saas-prod-01
```

The Tailscale IPv4 address can also be used directly:

```bash
ssh ccadmin@100.x.y.z
```

Confirm sudo access:

```bash
sudo whoami
```

This guide uses normal OpenSSH over Tailscale. It does **not** enable Tailscale SSH. Tailscale SSH is a separate authentication and authorization model and should only be enabled intentionally with a reviewed tailnet policy.

---

## 7. Harden OpenSSH

While connected as `ccadmin`, create a dedicated configuration drop-in:

```bash
sudo tee /etc/ssh/sshd_config.d/90-hardening.conf >/dev/null <<'EOF'
PermitRootLogin no

PubkeyAuthentication yes
AuthenticationMethods publickey
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no

AllowUsers ccadmin

MaxAuthTries 3
LoginGraceTime 30
MaxSessions 3

X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding no
GatewayPorts no
PermitTunnel no

ClientAliveInterval 300
ClientAliveCountMax 2

LogLevel VERBOSE
EOF
```

`AllowTcpForwarding no` is appropriate when SSH tunnels are not needed. Change it deliberately if an administrative workflow requires forwarding.

Validate the configuration:

```bash
sudo sshd -t
```

No output means the syntax is valid.

Inspect the effective values:

```bash
sudo sshd -T | grep -Ei \
'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|authenticationmethods|allowusers|allowtcpforwarding|allowagentforwarding|x11forwarding'
```

Reload rather than restart SSH:

```bash
sudo systemctl reload ssh
```

Open another terminal and test a completely new Tailscale connection:

```bash
ssh ccadmin@saas-prod-01
sudo whoami
```

Keep an existing session open until the new session succeeds.

---

## 8. Understand Tailscale and nftables coexistence

On Debian, Tailscale may display tables similar to:

```text
# Warning: table ip filter is managed by iptables-nft, do not touch!
table ip filter {
    chain ts-input { ... }
}
```

This is expected. Tailscale's normal netfilter mode creates and maintains its own filtering, NAT, and mangle chains.

### Never use this on a Tailscale-managed VPS

```nftables
flush ruleset
```

It removes all tables, including Tailscale's dynamically managed tables.

The host firewall below owns only a separate table named `cc_host_filter`. Reloading it does not intentionally alter Tailscale's tables.

---

## 9. Create the isolated host firewall

Create the rules file:

```bash
sudo tee /etc/cc-host-firewall.nft >/dev/null <<'EOF'
#!/usr/sbin/nft -f

table inet cc_host_filter {
    chain input {
        type filter hook input priority 10;
        policy drop;

        # Drop malformed connection states.
        ct state invalid drop

        # Permit replies and existing connections.
        ct state established,related accept

        # Permit localhost communication.
        iifname "lo" accept

        # Permit ordinary OpenSSH only through Tailscale.
        iifname "tailscale0" tcp dport 22 accept

        # Permit Tailscale's default direct-connect UDP port.
        udp dport 41641 accept

        # Permit diagnostics and required IPv6 control traffic.
        ip protocol icmp accept
        meta l4proto ipv6-icmp accept

        # Permit DHCP replies if the provider uses DHCP.
        udp sport 67 udp dport 68 accept
        udp sport 547 udp dport 546 accept

        # Public SaaS web traffic.
        tcp dport { 80, 443 } accept

        # Rate-limited logging of rejected inbound traffic.
        limit rate 5/second burst 10 packets \
            counter log prefix "cc-host-drop: "
    }
}
EOF
```

Notes:

- This policy drops unsolicited inbound traffic by default.
- SSH is accepted only when it arrives on `tailscale0`.
- TCP 80 and 443 are public.
- UDP 41641 supports direct Tailscale connectivity. Tailscale may still function through relays if direct connectivity is unavailable.
- Add explicit `tailscale0` rules before the final logging rule if other private services must be reachable through Tailscale.

Inspect the file before applying it:

```bash
sudo nl -ba /etc/cc-host-firewall.nft
```

Validate without applying:

```bash
sudo nft -c -f /etc/cc-host-firewall.nft
```

No output means the file passed syntax validation.

### Apply the table manually for the first test

Keep the current SSH session open and ensure the provider console is available.

```bash
sudo nft delete table inet cc_host_filter 2>/dev/null || true
sudo nft -f /etc/cc-host-firewall.nft
```

Inspect the active table:

```bash
sudo nft list table inet cc_host_filter
```

The priority may be displayed as:

```text
priority filter + 10
```

That is nftables' normalized representation of `priority 10` and is expected.

Confirm Tailscale's tables still exist:

```bash
sudo nft list ruleset | grep -E \
'table ip filter|table ip6 filter|ts-input|cc_host_filter'
```

From a fresh workstation terminal, verify private SSH:

```bash
ssh ccadmin@saas-prod-01
```

Test public SSH:

```bash
nc -vz PUBLIC_IP 22
```

It should fail or time out.

Test private SSH:

```bash
nc -vz TAILSCALE_IP 22
```

It should succeed.

---

## 10. Make the isolated firewall persistent

Create a script that deletes and recreates only the table owned by this guide:

```bash
sudo tee /usr/local/sbin/apply-cc-host-firewall >/dev/null <<'EOF'
#!/bin/sh
set -eu

/usr/sbin/nft delete table inet cc_host_filter 2>/dev/null || true
exec /usr/sbin/nft -f /etc/cc-host-firewall.nft
EOF

sudo chmod 0755 /usr/local/sbin/apply-cc-host-firewall
```

Test it:

```bash
sudo /usr/local/sbin/apply-cc-host-firewall
sudo nft list table inet cc_host_filter
```

Create the systemd service:

```bash
sudo tee /etc/systemd/system/cc-host-firewall.service >/dev/null <<'EOF'
[Unit]
Description=VPS isolated host firewall
Wants=network-online.target tailscaled.service
After=network-online.target tailscaled.service
Before=nginx.service caddy.service apache2.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/apply-cc-host-firewall
ExecReload=/usr/local/sbin/apply-cc-host-firewall
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
```

Enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cc-host-firewall.service
sudo systemctl status cc-host-firewall.service --no-pager
```

### Prevent the packaged nftables service from loading a conflicting global file

This guide uses `cc-host-firewall.service`, not the packaged `nftables.service`.

Check the packaged service:

```bash
systemctl is-enabled nftables.service
```

Disable it if enabled:

```bash
sudo systemctl disable nftables.service
```

Do not run `systemctl stop nftables` during a remote session. Depending on the packaged unit and configuration, its stop operation may flush active rules.

Replace `/etc/nftables.conf` with a harmless explanatory file so an old `flush ruleset` cannot be loaded accidentally:

```bash
sudo tee /etc/nftables.conf >/dev/null <<'EOF'
#!/usr/sbin/nft -f

# The host firewall is managed by cc-host-firewall.service.
# Do not add "flush ruleset" because Tailscale manages separate rules.
EOF
```

Confirm both required services are enabled:

```bash
systemctl is-enabled tailscaled.service
systemctl is-enabled cc-host-firewall.service
```

---

## 11. Remove public SSH access

Only proceed after multiple fresh Tailscale SSH sessions work.

Remove TCP 22 from the provider firewall.

Final provider firewall:

```text
TCP 80   Anywhere
TCP 443  Anywhere
TCP 22   No public rule
All other inbound traffic denied
```

Verify:

```bash
nc -vz PUBLIC_IP 22
nc -vz TAILSCALE_IP 22
```

Expected:

- Public-IP port 22 fails or times out.
- Tailscale-IP port 22 succeeds.

`ss` may still show sshd listening on `0.0.0.0:22` and `[::]:22`. That is acceptable because the host and provider firewalls control reachability. Do not bind sshd directly to the Tailscale IP; the interface might not exist yet when sshd starts.

---

## 12. Configure the Tailscale access policy

The host firewall limits SSH to the Tailscale interface, but the tailnet policy should also restrict which identities can reach production servers.

Recommended approach:

1. Assign a production tag such as `tag:prod` to the VPS.
2. Permit tag ownership only to tailnet administrators.
3. Permit TCP 22 to `tag:prod` only from approved administrator identities or devices.
4. Remove broad wildcard grants that would also permit access.

Example policy fragment:

```json
{
  "tagOwners": {
    "tag:prod": [
      "autogroup:admin"
    ]
  },
  "grants": [
    {
      "src": [
        "autogroup:admin"
      ],
      "dst": [
        "tag:prod"
      ],
      "ip": [
        "tcp:22"
      ]
    }
  ]
}
```

Test a fresh SSH connection after every tailnet policy change before closing an existing session.

---

## 13. Enable automatic security updates

Configure daily package-list updates and unattended upgrades:

```bash
sudo tee /etc/apt/apt.conf.d/20auto-upgrades >/dev/null <<'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
EOF
```

Create a local policy:

```bash
sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local >/dev/null <<'EOF'
Unattended-Upgrade::Automatic-Reboot "false";
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";
EOF
```

Enable the timers:

```bash
sudo systemctl enable --now apt-daily.timer apt-daily-upgrade.timer
systemctl list-timers 'apt-*'
```

Perform a dry run:

```bash
sudo unattended-upgrade --dry-run --debug
```

Do not enable automatic production reboots until application health checks, startup behavior, and maintenance procedures have been tested.

Check whether a reboot is required:

```bash
test -f /var/run/reboot-required && cat /var/run/reboot-required
```

---

## 14. Enable AppArmor and audit logging

Enable AppArmor:

```bash
sudo systemctl enable --now apparmor
sudo aa-status
```

Enable auditd:

```bash
sudo systemctl enable --now auditd
sudo systemctl status auditd --no-pager
```

Installing AppArmor is only the baseline. Application-specific confinement requires a profile appropriate to the runtime, executable paths, writable directories, and required network access.

---

## 15. Preserve system logs

Create a persistent journald policy:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d

sudo tee /etc/systemd/journald.conf.d/90-persistent.conf >/dev/null <<'EOF'
[Journal]
Storage=persistent
Compress=yes
SystemMaxUse=1G
MaxRetentionSec=30day
EOF
```

Apply it:

```bash
sudo systemctl restart systemd-journald
sudo journalctl --disk-usage
sudo journalctl -p warning --since today
```

For production systems, forward security, authentication, and application logs to an off-server destination. A compromised server can alter its local logs.

---

## 16. Apply conservative kernel hardening

Create:

```bash
sudo tee /etc/sysctl.d/90-saas-hardening.conf >/dev/null <<'EOF'
kernel.dmesg_restrict = 1
kernel.kptr_restrict = 2
kernel.yama.ptrace_scope = 1

fs.suid_dumpable = 0
fs.protected_hardlinks = 1
fs.protected_symlinks = 1

net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0

net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv6.conf.default.accept_source_route = 0
EOF
```

Apply it:

```bash
sudo sysctl --system
```

Avoid large generic sysctl lists copied from unrelated environments. More aggressive controls can break provider networking, VPNs, containers, debugging, or application runtimes.

---

## 17. Configure time synchronization

UTC simplifies correlation among system, database, application, and security logs:

```bash
sudo timedatectl set-timezone UTC
sudo timedatectl set-ntp true
timedatectl status
```

---

## 18. Optional Fail2ban decision

Fail2ban is generally unnecessary for SSH when all of the following are true:

- TCP 22 is blocked publicly.
- SSH is reachable only through Tailscale.
- OpenSSH accepts public keys only.
- The tailnet policy restricts administrator access.

Install it when another exposed authentication service needs rate-based banning or when public SSH must temporarily remain available:

```bash
sudo apt install -y fail2ban
```

A basic public-SSH jail:

```bash
sudo tee /etc/fail2ban/jail.d/sshd.local >/dev/null <<'EOF'
[sshd]
enabled = true
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
EOF

sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

Fail2ban is supplementary; it does not replace keys, network restrictions, or a secure SSH configuration.

---

## 19. Prepare an unprivileged application account

Do not run the SaaS application as `root` or as the administrator account.

Create a system account:

```bash
sudo useradd \
    --system \
    --home-dir /var/lib/saasapp \
    --create-home \
    --shell /usr/sbin/nologin \
    saasapp
```

Create a secure directory layout:

```bash
sudo install -d -m 0755 -o root -g root \
    /opt/saasapp \
    /opt/saasapp/releases

sudo install -d -m 0750 -o root -g saasapp \
    /etc/saasapp \
    /etc/saasapp/secrets

sudo install -d -m 0750 -o saasapp -g saasapp \
    /var/lib/saasapp \
    /var/lib/saasapp/uploads

sudo install -d -m 0750 -o saasapp -g adm \
    /var/log/saasapp
```

Recommended ownership model:

| Path | Owner | Purpose |
|---|---|---|
| `/opt/saasapp/releases` | root | Versioned application code; not writable by the app |
| `/etc/saasapp` | root:`saasapp` | Configuration |
| `/etc/saasapp/secrets` | root:`saasapp` | Restricted secrets |
| `/var/lib/saasapp` | `saasapp` | Mutable application state |
| `/var/lib/saasapp/uploads` | `saasapp` | Private customer uploads |
| `/var/log/saasapp` | `saasapp`:adm | Application logs |

Secrets should generally be mode `0600` or `0640`, should not be committed to Git, and should be independently rotatable.

---

## 20. Customer-document security requirements

Customer files must be treated as hostile input.

Before accepting uploads:

- Store files outside the public webroot.
- Never use a customer-supplied filename as the storage path.
- Generate internal identifiers and retain the original filename only as metadata.
- Allowlist accepted file formats.
- Verify file signatures rather than trusting only the extension or browser MIME type.
- Enforce per-file, per-request, decompressed-size, and account-storage limits.
- Reject scripts and executables unless the product explicitly requires them.
- Scan uploads for malware.
- Prevent uploaded content from executing.
- Authorize every view and download request against the tenant and user.
- Use short-lived signed URLs or authenticated application delivery.
- Log uploads, downloads, replacements, and deletions.
- Encrypt off-server backups.
- Consider private S3-compatible object storage as the platform grows.

Never use a directly served path such as:

```text
/var/www/html/uploads
```

---

## 21. Database and internal-service rules

For PostgreSQL, MariaDB/MySQL, Redis, queues, and internal APIs:

- Bind to `127.0.0.1`, a Unix socket, or an explicitly private interface.
- Do not expose database or cache ports publicly.
- Use a dedicated database and runtime role.
- Do not give the application database-superuser privileges.
- Use separate credentials for runtime, migrations, and backups.
- Require TLS if the database is moved to another server.
- Back up the database independently of VPS snapshots.

Review listeners regularly:

```bash
sudo ss -tulpn
```

---

## 22. Example systemd application sandbox

Adapt these controls to the application's runtime and test each one:

```ini
[Service]
User=saasapp
Group=saasapp
UMask=0077

NoNewPrivileges=true
PrivateTmp=true
PrivateDevices=true

ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
ProtectKernelLogs=true

LockPersonality=true
RestrictSUIDSGID=true
RestrictRealtime=true

CapabilityBoundingSet=
AmbientCapabilities=

RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6

ReadWritePaths=/var/lib/saasapp
ReadWritePaths=/var/log/saasapp
ReadWritePaths=/run/saasapp
```

After installing the service, inspect its sandboxing posture:

```bash
systemd-analyze security saasapp.service
```

Do not weaken all sandboxing because one directive fails. Identify the exact resource the application needs and permit only that resource.

---

## 23. Backups and recovery

Before production data exists, configure encrypted off-server backups for:

- Database contents
- Customer documents
- Application configuration
- Secrets and encryption keys, using an appropriately protected process
- Reverse-proxy configuration
- Firewall and systemd files
- Deployment/version metadata

Backup requirements:

- Separate destination from the VPS
- Separate credentials from the production application
- Encryption in transit and at rest
- Multiple retained versions
- Protection against immediate deletion by compromised production credentials
- Documented restore procedure
- Periodic full restoration tests

A provider snapshot is useful for rollback but is not a complete backup strategy.

---

## 24. Reboot and validation test

Do not consider the baseline complete until it survives a reboot.

Before rebooting:

```bash
sudo sshd -t
sudo systemctl --failed
sudo systemctl is-active ssh
sudo systemctl is-active tailscaled
sudo systemctl is-active cc-host-firewall
sudo nft list table inet cc_host_filter
tailscale status
sudo aa-status
sudo ss -tulpn
```

Reboot:

```bash
sudo reboot
```

Reconnect using Tailscale only:

```bash
ssh ccadmin@saas-prod-01
```

Validate:

```bash
tailscale status
sudo systemctl --failed
sudo systemctl is-active tailscaled
sudo systemctl is-active cc-host-firewall
sudo nft list table inet cc_host_filter
sudo nft list ruleset | grep -E \
'table ip filter|table ip6 filter|ts-input|cc_host_filter'
sudo ss -tulpn
sudo journalctl -b -p warning
```

From the administrator workstation:

```bash
nc -vz PUBLIC_IP 22
nc -vz TAILSCALE_IP 22
```

Expected:

- Public SSH fails.
- Tailscale SSH succeeds.
- Tailscale's own chains exist.
- `cc_host_filter` exists.
- The firewall service and Tailscale are active.
- Only intended services are listening.

---

## 25. Pre-installation checklist

Do not install or expose the production SaaS platform until:

- [ ] Provider account MFA is enabled.
- [ ] The provider recovery console has been tested.
- [ ] Debian is fully patched.
- [ ] A non-root administrator exists.
- [ ] Administrator SSH uses a passphrase-protected key.
- [ ] Root SSH login is disabled.
- [ ] Password and keyboard-interactive SSH authentication are disabled.
- [ ] Tailscale is enabled and survives reboot.
- [ ] SSH works through Tailscale from a fresh terminal.
- [ ] Public TCP 22 is blocked at both the provider and host layers.
- [ ] The isolated nftables table survives reboot.
- [ ] Tailscale's own netfilter tables remain present.
- [ ] Only TCP 80 and 443 are intended to be public.
- [ ] Automatic security updates are enabled and tested.
- [ ] AppArmor and auditd are active.
- [ ] Logs are persistent and important logs have an off-server destination plan.
- [ ] The application will run as an unprivileged service account.
- [ ] The database and cache will not be publicly reachable.
- [ ] Customer documents will be stored outside the public webroot.
- [ ] Encrypted off-server backups exist.
- [ ] A complete restoration has been tested.

---

## 26. Routine maintenance checklist

### Weekly

```bash
sudo apt update
apt list --upgradable
sudo systemctl --failed
sudo journalctl -p warning --since '7 days ago'
sudo ss -tulpn
tailscale status
```

### Monthly

- Review provider and Tailscale administrator access.
- Remove expired or unused SSH keys and tailnet devices.
- Review nftables counters and unexpected listeners.
- Confirm unattended-upgrades completed successfully.
- Review disk usage and inode consumption.
- Verify backup completion and retention.
- Restore a representative backup into an isolated test environment.
- Review application dependencies and security advisories.

Useful commands:

```bash
df -h
df -i
sudo journalctl --disk-usage
sudo nft list table inet cc_host_filter
sudo systemctl list-timers
sudo unattended-upgrade --dry-run
```

### After every material infrastructure change

- Test a new Tailscale SSH session.
- Test public port exposure externally.
- Validate nftables syntax before applying changes.
- Confirm Tailscale's managed tables still exist.
- Reboot during a controlled window and repeat the validation checklist.

---

## 27. Recovery notes

### Tailscale SSH path fails after a firewall change

Use the provider console and inspect:

```bash
systemctl status tailscaled --no-pager
tailscale status
ip -br address show tailscale0
nft list ruleset
```

Temporarily remove only the custom table:

```bash
nft delete table inet cc_host_filter
```

Do not run `nft flush ruleset`.

Fix `/etc/cc-host-firewall.nft`, validate it, and reapply:

```bash
nft -c -f /etc/cc-host-firewall.nft
/usr/local/sbin/apply-cc-host-firewall
```

### SSH configuration error

From the provider console:

```bash
sshd -t
journalctl -u ssh -n 100 --no-pager
```

Remove or correct the faulty drop-in, validate, and reload:

```bash
sshd -t && systemctl reload ssh
```

### Tailscale tables are missing

Restart Tailscale:

```bash
systemctl restart tailscaled
tailscale status
nft list ruleset | grep -E 'ts-input|ts-forward|ts-postrouting'
```

Do not manually edit tables that state they are managed by iptables-nft or Tailscale.

---

## References

- Debian nftables documentation: <https://wiki.debian.org/nftables>
- Debian `nft(8)` manual: <https://manpages.debian.org/trixie/nftables/nft.8.en.html>
- Debian OpenSSH `sshd_config(5)` manual: <https://manpages.debian.org/unstable/openssh-server/sshd_config.5.en.html>
- Debian security information: <https://www.debian.org/security/>
- Debian AppArmor documentation: <https://wiki.debian.org/AppArmor/HowToUse>
- Tailscale Linux installation: <https://tailscale.com/download/linux>
- Tailscale netfilter modes: <https://tailscale.com/docs/reference/netfilter-modes>
- Tailscale firewall mode: <https://tailscale.com/docs/features/firewall-mode>
- Tailscale firewall integration: <https://tailscale.com/docs/integrations/firewalls>
- Tailscale CLI `up` command: <https://tailscale.com/docs/reference/tailscale-cli/up>

---

## License and responsibility

This runbook is an operational baseline, not a guarantee of security or regulatory compliance. Adapt it to the hosting provider, application architecture, threat model, data classification, contractual obligations, and applicable law. Test every change in a non-production environment where practical and maintain a working recovery path.
