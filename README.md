# assume-it-walks

**The laptop leaves the house, so it is built on the assumption that it will be lost, stolen or used on hostile Wi-Fi. If that happens, nothing on it opens a door into the rest of my network.**

One ThinkPad running Fedora Workstation, rebuilt from two Ansible playbooks and a drive. Nothing listens on it, every unknown USB device is blocked, all traffic leaves through a WireGuard tunnel unless it is on the home Wi-Fi, and the SSH keys on it are useless without a hardware security key and its PIN. If it goes missing, a short checklist cuts it off from the homelab and the VPS.

```
        hostile Wi-Fi / cafe / hotel                      home Wi-Fi
                    │                                         │
        wg0 full tunnel up automatically            no tunnel, real MAC,
        (preshared key, DNS through tunnel)         router reservation
                    │                                         │
                    └────────────────┬────────────────────────┘
                                     ▼
              firewalld drop zone · no listeners · no IPv6
              USBGuard · Bluetooth for headphones only · LUKS
                                     │
                       Wazuh agent (auditd keys, locked rules)
```

## The ideas that matter

1. **Assume it will be lost.** Every control answers "what if someone else is holding this". The disk is encrypted with a passphrase at every boot (no TPM unlock), the BIOS is locked, and the SSH keys are hardware key handles.
2. **Nothing inbound.** The default firewall zone drops everything, and the services that would listen (SSH server, mDNS, printer discovery, remote desktop) are removed or masked. The verify run fails if something is listening outside loopback.
3. **Trust a profile, not a name.** The home Wi-Fi is recognized by its NetworkManager profile, which holds the password, not by its network name. A look-alike network with the same name can't match it, so it gets the tunnel.
4. **The tunnel needs no logic.** One dispatcher script: trusted profile up, tunnel down; anything else up, tunnel up. No health checks, retries or failover. A second tunnel is a manual fallback that cannot reach the homelab.
5. **USB is blocked until I say yes.** USBGuard allows what was plugged in at build time, after I confirm the list, and nothing else. Each later device is allowed by hand, one at a time.
6. **The logs outlive the laptop.** The audit rules are locked until reboot, their keys carry a prefix so the alert rules match this laptop only, and the agent is upgraded from the manager, not by the laptop.
7. **A rebuild needs only the drive.** The playbooks run locally with no fleet trust and no server. Secrets (the tunnel configs) are age-encrypted on the drive and decrypted into RAM for the run.

## What's here

| Path | What it is |
|---|---|
| [`docs/design.md`](docs/design.md) | Each layer: disk and boot, network, USB, Bluetooth, desktop, host baseline, browser, logging |
| [`docs/build.md`](docs/build.md) | The build order, from firmware to the first verify run |
| [`docs/lost-or-stolen.md`](docs/lost-or-stolen.md) | Cutting a missing laptop off, and rebuilding its replacement |
| [`docs/verification.md`](docs/verification.md) | What the verify run checks, and the manual checks |
| [`files/workstation-deploy.yml`](files/workstation-deploy.yml) | The main playbook: packages, firewall, network, USB, desktop, browser, agent |
| [`files/workstation-baseline.yml`](files/workstation-baseline.yml) | The Fedora security baseline: PAM, banners, sysctls, module blocklist, auditd |
| [`files/agent.conf`](files/agent.conf) | The Wazuh group config: real-time integrity watches for this laptop |
| [`files/vars/common.yml`](files/vars/common.yml) | Settings every workstation would share: apps, Firefox policy, agent settings |
| [`files/vars/laptop.yml`](files/vars/laptop.yml) | This laptop: feature flags, removal list, trusted Wi-Fi, tunnels |

The baseline descends from the Debian fleet's [diff-is-the-audit](https://github.com/zacharyrichter/diff-is-the-audit), rebuilt for Fedora's own tools. The agent and its alert rules are covered in [alerts-worth-a-look](https://github.com/zacharyrichter/alerts-worth-a-look), and the keys on the drive in [air-gap-the-keys](https://github.com/zacharyrichter/air-gap-the-keys).

Everything here is written from the real build. Addresses, names and the Wi-Fi profile are placeholders (`10.0.<vlan>.<host>`, `laptop`, `Home Wi-Fi`), and version pins are shown as `<pinned-version>`.

## Limits

- **One laptop, one OS.** The playbooks are Fedora-specific and assume GNOME. A desktop would be designed differently, since it never leaves the house.
- **A stolen laptop that was unlocked and in use is an incident, not a lost device.** The checklist assumes the disk was locked.
- **The controls protect the laptop and what it can reach.** They do not stop someone who has the passphrase, the BIOS password, a security key and its PIN.
