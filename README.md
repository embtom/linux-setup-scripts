# Linux Setup Scripts

An Ansible-based workstation configuration for Debian and Ubuntu systems. It
installs a consistent developer environment locally or on a remote machine over
SSH.

## Included Configuration

| Tag | Role | Configuration |
| --- | --- | --- |
| `common` | `common` | Base development packages and Node.js 24 LTS |
| `firefox` | `firefox` | Firefox access to the Debian system CA trust store |
| `logseq` | `logseq` | Logseq OG 1.0.0 AppImage and desktop launcher (x86-64) |
| `systemd` | `systemd` | `systemd-resolved`, mDNS, NSS, and NetworkManager DNS integration |
| `ssh` | `ssh_hardening` | OpenSSH server installation and ssh-audit-based cryptographic hardening |
| `podman` | `podman` | Rootless Podman and Podman Compose configuration |
| `scanner` | `sane_airscan` | Static eSCL/WSD network-scanner configuration without Avahi discovery |
| `nftables` | `nftables` | Default input firewall with SSH, ICMP, and mDNS access |
| `router` | `router` | Optional IPv4 router with DHCP, forwarding, and NAT |
| `shell` | `shell_config` | Fish, Starship, direnv, fzf, pyenv, fonts, and Konsole profile |
| `scripts` | `system_scripts` | Helper scripts in `/usr/local/bin` |
| `vscode` | `vscode` | VS Code repository, application, settings, and extensions |
| `git` | `git_config` | Global Git configuration |
| `yakuake` | `yakuake` | Yakuake configuration and user systemd service |

The `ssh` role defaults to public-key-only authentication, disables root login
and forwarding, and applies connection limits. These SSHD policies can be
overridden with `ssh_hardening_*` variables. Ensure key-based access works
before deploying the role remotely; it does not configure a firewall or
Fail2Ban.

The `logseq` role installs the file-based Logseq OG 1.0.0 beta from the
upstream AppImage, along with its FUSE 2 dependency. It supports x86-64 only;
the role fails on other architectures. Run `./scripts/deploy --tag logseq` to
install it separately. The release is pinned and is not updated automatically.

The `firefox` role installs the p11-kit trust module and replaces the
system-wide Firefox policy file, including any other existing policies. It does
not install Firefox or add certificates. Add trusted CA certificates as `.crt`
files under `/usr/local/share/ca-certificates`, run `sudo update-ca-certificates`,
and restart Firefox. Deploy the role with `./scripts/deploy --tag firefox`.
Check `about:policies` for `SecurityDevices` and Firefox's Security Devices
settings for `Debian System Trust`. This policy path is for native Firefox
installations; sandboxed Snap or Flatpak builds may not see it or the module.
Mozilla's `ImportEnterpriseRoots` policy does not import the Linux trust store.
Trusting a CA allows it to authenticate websites; add only CAs you trust.

## Testing DNS and mDNS

After deployment, verify that `systemd-resolved` is active and Avahi is not
running:

```bash
systemctl is-active systemd-resolved.service
systemctl is-active avahi-daemon.service
```

The first command must return `active`. The second must return `inactive` or
report that the unit does not exist.

Check the active network link, replacing `wlp2s0` with the appropriate
interface name:

```bash
resolvectl status wlp2s0
```

The output should list the DHCP-provided DNS server (for example,
`192.168.1.1`), the `fritz.box` search domain, and `+mDNS` under `Protocols`.

From another device on the same Layer-2 network segment, resolve the
workstation hostname:

```bash
resolvectl query workstation.local
```

Replace `workstation` with the target's hostname. The command should return
the target's IPv4 and/or IPv6 address. To confirm that the input filter loaded
the mDNS rules, run on the target:

```bash
sudo nft list chain inet filter input
```

The output must include UDP port `5353` rules for `224.0.0.251` (IPv4) and
`ff02::fb` (IPv6).

To inspect the mDNS traffic directly, run the following command on the target
while resolving its `.local` hostname from another device:

```bash
sudo tcpdump -ni wlp2s0 'udp port 5353'
```

Replace `wlp2s0` with the active network interface. The capture should show
UDP packets to `224.0.0.251.5353` (IPv4) and/or `ff02::fb.5353` (IPv6).
mDNS is link-local and does not cross routers; use unicast DNS for names in a
different IP subnet.

## Network Scanner Configuration

The optional `sane_airscan` role installs Skanpage and configures eSCL/WSD
scanners with static URLs. It disables automatic DNS-SD and WS-Discovery,
avoiding an Avahi requirement at XSane or Skanpage startup. Enable it per host
and define one or more scanner URLs:

```yaml
sane_airscan_enabled: true
sane_airscan_disable_hpaio: true
sane_airscan_devices:
  - name: NPIC65336
    url: http://npic65336.local/eSCL
    protocol: escl
```

Set `sane_airscan_disable_hpaio: true` when the same device is configured via
eSCL and XSane should not load HPLIP's Avahi-dependent SANE backend. This does
not remove HPLIP's printing support.

## Router Configuration

The `router` role is disabled by default to avoid changing a normal workstation
into a gateway. Enable it for the intended host in inventory variables and
configure the LAN interface that serves DHCP, the WAN interface used for NAT,
and the addresses announced to DHCP clients:

```yaml
router_enabled: true
router_lan_interface: usbnet
router_lan_mac_address: "3c:18:a0:0f:72:63"
router_wan_interface: wlp1s0
router_lan_address: 192.168.100.1/24
router_lan_subnet: 192.168.100.0/24
router_dhcp_gateway: 192.168.100.1
router_dhcp_dns_servers:
  - 192.168.100.1
```

The `nftables` role is enabled by default. It configures a default-drop input
filter with access for established connections, loopback, ICMP/ICMPv6, SSH, and
mDNS. It writes `/etc/nftables.conf` with `flush ruleset` and includes
`/etc/nftables.d/*.nft`, creates `/etc/nftables.d/10-filter.nft`, and manages
the `nftables` service. To prevent conflicting input hooks, it disables
`firewalld` when that service is installed.

The optional `router` role assigns the USB LAN adapter a stable interface name
using its MAC address in `/etc/systemd/network/10-router-lan.link`, configures
IPv4 forwarding, writes `/etc/systemd/network/10-router-lan.network`, and manages
`systemd-networkd`. It creates `/etc/nftables.d/20-router.nft`, which permits
LAN access to the router and adds forwarding plus source NAT. The DHCP pool and
lease durations are configurable through the `router_dhcp_*` variables in the
role defaults. A new `.link` file takes effect when the adapter is next
initialized; reboot the host or reconnect the adapter after deployment.

To use a supported USB Wi-Fi adapter as the router LAN access point instead,
set the LAN adapter's permanent MAC address and enable hostapd:

```yaml
router_lan_interface: router-ap
router_lan_mac_address: "74:19:f8:17:a7:27"
router_access_point_enabled: true
router_access_point_ssid: toms_bridge
router_access_point_country_code: DE
```

The access point uses WPA2 and assigns clients addresses from the existing
`router_lan_*` subnet and DHCP pool. Store its 8 to 63 character passphrase in
an untracked, encrypted Vault file. Create it interactively with:

```bash
./scripts/create-router-access-point-vault
```

The script checks the WPA passphrase length, prompts for a Vault password, and
creates the following encrypted variable:

```yaml
router_access_point_passphrase: "<your WPA passphrase>"
```

When the Vault file exists, local deployments automatically prompt for its
password. Deploy with `./scripts/deploy --tag router`. The file is ignored by
Git and must never be committed.

## Requirements

- Debian or Ubuntu system
- `sudo` access on the target host
- Python 3 on the control machine and remote target
- For remote deployments: SSH access with a configured key or SSH agent

## First-Time Setup

Install the Python tools, Ansible, linting tools, and required collections:

```bash
./scripts/install-requirements
./scripts/install-ansible
```

The installation scripts put Ansible in the user-local `pipx` environment. Open
a new shell after installation if its executable directory was not already on
your `PATH`.

## Deploy Locally

Apply all roles to the local workstation:

```bash
./scripts/deploy
```

The command prompts for the local `sudo` password when privileged tasks need
it. `localhost`, `127.0.0.1`, and `::1` passed with `--host` also use the local
Ansible connection.

## Deploy Remotely

Pass an SSH host name, address, or alias to deploy to a remote workstation:

```bash
./scripts/deploy --host mars
./scripts/deploy --host 192.168.1.50
./scripts/deploy --host bine@fujitsu-ESPRIMO --tag shell
```

The inventory contains a `remote` placeholder with `ansible_connection: ssh`.
At runtime, `--host` supplies its `ansible_host`, so remote machines do not need
to be committed to the inventory. Use `USER@HOST` to specify a different SSH
user; otherwise the user defaults to the current control user's name or the
value configured in `ansible/inventories/production/group_vars/all.yml`.
SSH authentication must succeed before Ansible can use the prompted sudo
password. Ansible displays the resolved deployment target before it applies roles.

## Run Selected Roles

Use `--tag` (or its short form `-t`) to apply only one role:

```bash
./scripts/deploy --tag shell
./scripts/deploy -H mars -t vscode
```

For compatibility, a bare tag is also accepted:

```bash
./scripts/deploy podman
```

Run `./scripts/deploy --help` for all command-line options.

## VS Code Tasks

The workspace provides tasks for installing dependencies, linting, local
deployment, and remote deployment. Run them from **Tasks: Run Task**:

- `ansible: install`
- `ansible: lint`
- `ansible: run all roles`
- `ansible: run by tag`
- `ansible: run all roles remote`
- `ansible: run by tag remote`

The remote tasks prompt for an SSH host; their default is `localhost`.

## Linting

Run YAML and Ansible linting with:

```bash
./scripts/ansible-lint
```

## Repository Layout

```text
ansible/
  inventories/production/hosts.yml  Local and remote deployment entries
  playbooks/workstation.yml         Workstation playbook
  roles/                            Individual workstation roles
scripts/
  deploy                            Local and remote deployment launcher
  install-requirements              Installs Python package requirements
  install-ansible                   Installs Ansible and collections
  ansible-lint                      Runs yamllint and ansible-lint
nvidia/                             Standalone NVIDIA driver helper scripts
```

## NVIDIA Driver Scripts

The scripts in `nvidia/` are standalone helpers for the NVIDIA driver stack on
Debian 12. They are intentionally not managed by the Ansible workstation
playbook.

```bash
sudo ./nvidia/install_nvidia_keyring
sudo ./nvidia/install_nvidia_packages
```
