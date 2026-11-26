# Design

The laptop is an admin machine first and a general-purpose one second. It reaches the homelab through the bastion and the VPS, it leaves the house, and it holds nothing that can't be revoked. This page walks the layers from the hardware up. The playbook settings are in [`files/`](../files/).

## What it assumes

| Situation | What protects the laptop, and what it protects |
|---|---|
| Lost or stolen, powered off | LUKS passphrase at every boot, BIOS supervisor password, Secure Boot, USB boot disabled. SSH keys are hardware key handles |
| Used on hostile Wi-Fi | Nothing inbound, random MAC, full WireGuard tunnel up automatically, DNS through the tunnel, no IPv6 |
| Someone plugs something into a USB port | USBGuard blocks every device that wasn't allowed at build or allowed by hand since |
| Something on the network tries to connect in | Default firewall zone drops everything; nothing is listening to answer |
| Opened in a browser | Enterprise policy: tracking protection locked, WebRTC off, extensions limited to an allow-list |
| Anyone with the laptop and time | Wazuh sees it while it is online, and the audit trail is locked until reboot |

## Disk and boot

- **LUKS full-disk encryption, with a passphrase at every boot.** There is no TPM unlock, so a powered-off laptop gives up nothing without the passphrase.
- **BIOS locked down in two passes.** Pass one, before the install: a supervisor password, BIOS settings locked at the boot device list, Secure Boot on with its keys untouched, tamper detection on (bottom cover and internal storage), the vendor's tracking agent permanently disabled, hardware not used (camera, microphone, fingerprint reader, smart card, memory card, WWAN) off, SGX off, wake-on-LAN, network boot stacks and wake-by-Thunderbolt off, and the management engine control disabled. Pass two, after the install: stale boot entries removed, booting from USB turned off, Fedora first in the boot order, and the boot order locked.
- **Secure Boot is checked on every verify run.** A laptop that boots unsigned code fails verification.

## Nothing inbound

- **`firewalld` default zone `drop`.** Every inbound packet is dropped, whatever the interface.
- **Nothing is left to listen.** The SSH server is removed. `sshd`, `avahi`, `cups-browsed` and `gnome-remote-desktop` are masked, and `rpcbind` is masked in the baseline. `systemd-resolved` has LLMNR and mDNS turned off.
- **One listener can't be removed.** `wsdd` (Windows network discovery, UDP 3702) is pulled in by GNOME's file-system layer, so it is disabled by a locked GNOME setting instead and stops at the next login.
- **The verify run lists listening sockets outside loopback and fails if any exist.** Firefox's HTTP/3 client sockets show up as UDP but are outbound, so the check ignores them.
- **IPv6 is off at the kernel** (`ipv6.disable=1` on every installed and future kernel), so there is no second address family to filter.

## Network

- **A random MAC on every network, except one.** NetworkManager randomizes the MAC for Wi-Fi scanning and for every connection. The trusted home profile uses the real MAC, because the router's DHCP reservation, the Wazuh enrollment rule and the tunnel rules all expect that address.
- **The home Wi-Fi is trusted by profile name, not network name.** The profile holds the password, so a look-alike network with the same name can't match it. The playbook only switches the profile to DHCP with the real MAC. It never sets a static address, because static and MAC changes dropped the link several times.
- **Two tunnels, both with a preshared key.** `wg0` is the home tunnel, a full tunnel that comes up on every network except the trusted one. `wg1` is a manual fallback to the VPS that cannot reach the homelab. The router and the VPS require the preshared key, so a config without one imports fine but never handshakes. The verify run checks for the key. What the router lets a tunnel device reach, and why the fallback is switched by hand, is in [narrow-tunnel](https://github.com/zacharyrichter/narrow-tunnel).
- **The tunnels are NetworkManager profiles, not `wg-quick` configs.** `/etc/wireguard` stays empty. The configs are decrypted into a RAM-only tmpfs, imported, and discarded when the tmpfs is unmounted, so the private keys never sit on disk as plain files.
- **DNS goes through whichever tunnel is up.** Each profile has a `/32` route for its DNS server, a negative DNS priority and a catch-all search domain, with IPv6 disabled. Browser DNS-over-HTTPS is off for the same reason: DNS stays on the tunnel's server, not a public provider.
- **One dispatcher script decides.** When a Wi-Fi or wired connection comes up: if it is the trusted profile, `wg0` goes down, otherwise `wg0` goes up. There are no health checks, retries or failover, and the script stands aside entirely while `wg1` is up.

## USB

- **USBGuard blocks anything not in the policy.** `ImplicitPolicyTarget=block`, and inserted devices follow the policy.
- **The policy is built from what is plugged in at install time.** The playbook generates it, shows it, and waits for a typed `yes`. Check that the internal Bluetooth adapter and the security keys are in the list before confirming.
- **GNOME's own USB protection is off and locked.** It can allow new devices at runtime while the screen is unlocked, which would bypass the policy. USBGuard's rules alone decide.
- **Later devices are allowed by hand, one at a time**, in the same port, after checking the serial or hash is the device meant. A USB stick enumerates on either side of a port (USB 2 or 3), and USBGuard sees those as different paths, so an allowed drive that shows up blocked is allowed again by its serial.
- **Security keys report no serial over USB**, so their rules are pinned to the port they were allowed in. Use that port.

## Bluetooth

For headphones only. Bluetooth is off at boot (`AutoEnable=false`) until turned on in the quick settings, `bluetoothd` runs without its input plugin so nothing can pair as a keyboard or mouse, and the file-transfer service is masked.

## Desktop

System-wide dconf settings, locked so a user session can't undo them: the screen locks after 5 minutes idle with no delay, lock-screen notifications are hidden, remote desktop is off, and the network-discovery listener is disabled. The auto-hiding dock is set as a default only and is not locked.

## Host baseline

[`workstation-baseline.yml`](../files/workstation-baseline.yml) is Fedora-native. It reuses the ideas from the fleet's CIS baseline, not its files.

- **No inbound services:** the SSH server removed, `rpcbind` masked, `rsyslog` removed (the journal is enough, and the agent reads it).
- **cron and at:** root only, permissions tightened, deny files removed so the allow lists take over.
- **`su`:** requires membership in an empty group, so only root passes.
- **PAM through `authselect`:** faillock (5 failures, 15-minute self-clearing lockout, applies to root), password quality (14 characters minimum, applied at the next password change only; the LUKS passphrase is unaffected), password history (24), and no empty passwords.
- **Banners:** a console banner as an `issue.d` drop-in and a login-screen banner for GDM, with no OS details in either.
- **Network sysctls:** no redirects, no source routing, martian logging, SYN cookies. `rp_filter` is loose, because strict breaks the full tunnel.
- **Unused kernel modules blocked** (`install ... /bin/false`, plus the blacklist line): old and unneeded filesystems (including squashfs, UDF and Mac-format volumes) and network protocols that aren't used. The EFI partition's filesystem is deliberately not on the list.
- **auditd with locked rules.** Fedora's sample rule set plus local additions, every key prefixed `ws-`, the config finalized with `-e 2` so changes need a reboot, and `audit=1` with a larger backlog on the kernel command line so auditing starts at early boot. Desktop plumbing that floods the log (the portals, the search indexer, the audio server) is excluded at the source.

## Updates

`dnf5-automatic` installs security updates only and never reboots. Everything else comes through GNOME Software. GNOME Software can queue an offline update that hangs `dnf` when run from Ansible, so the playbook cancels any queued one first.

## Packages

About 300 packages are removed with their dependencies: management and virtualization stacks (Cockpit, Apache, libvirt and QEMU, the disk-unlock helper), crash reporting, installer leftovers, VM guest agents and apps not wanted. A short keep-list is marked user-installed before any removal, so `dnf` can't drop something the playbook itself needs.

## Browser

Firefox is managed by enterprise policy, not by profile settings.

- **Privacy:** telemetry, studies and Pocket off; suggestions and sponsored content off; tracking protection locked with cryptomining and fingerprinting blocking; cookies partitioned; query-string stripping on; WebRTC off; DRM off; HTTPS-only mode on.
- **No browser-held secrets:** the built-in password manager and Firefox accounts are disabled, since a separate password manager handles credentials and nothing syncs.
- **Extensions are an allow-list.** Everything is blocked by default, and a short list is force-installed: a content blocker, a tracker blocker, the password manager's extension, a sponsor-segment skipper and a URL redirector. The playbook refuses to run if an extension ID is still a placeholder, because a wrong ID blocks the force-install.
- **Fewer extensions, fewer new vulnerabilities.** Each extension is code that updates itself, so the list stays short, and an extension that adds more exposure than it saves is removed from the list and from every future build.

## Logging and monitoring

The laptop is a Wazuh agent in its own group. It is installed with a temporary repository for the fresh install and the repository and key are removed in the same run, with no version lock, so the agent is only ever upgraded from the manager. It shows as disconnected whenever the laptop is off, and the verify run only warns when the agent isn't connected away from home.

The audit keys carry the `ws-` prefix because the fleet's Debian hosts use some of the same key names. The alert rules for the laptop match that prefix only, and they stay below the level that pages, so routine activity is recorded without waking anyone. The rules are listed in [alerts-worth-a-look](https://github.com/zacharyrichter/alerts-worth-a-look/blob/main/docs/tuning.md#laptop-audit-keys), along with how the paging threshold works.

The group's `agent.conf` ([`files/agent.conf`](../files/agent.conf)) adds real-time file-integrity watches on the files that define the laptop's security: the NetworkManager dispatcher scripts (which bring the tunnel up), the USBGuard policy, the Firefox policy, and the locked desktop settings. Two more directories hold secrets, the WireGuard connection files and the SSH directory. They are watched in real time too, with `report_changes="no"`, so a change raises an alert but the file's contents never reach the manager. Everything else under `/etc` is covered by Wazuh's default scheduled scan.

## SSH and trust

- **The SSH keys are hardware key handles.** They are useless without the security key and its PIN, so they are the first thing that doesn't matter if the disk is read.
- **The SSH config avoids the desktop's agent.** GNOME's background agent can't do the PIN and touch prompt and fails with "agent refused operation", so the config sets `IdentityAgent none` and signs with the key directly.
- **The bastion and the VPS are trusted by saved fingerprint**, not by the fleet's host CA. If the bastion is rebuilt, expect a host-identification warning, and check the new key from the bastion's console before accepting it.
- **The laptop reaches only two hosts directly**, the bastion and the VPS. Everything else is reached from the bastion.
