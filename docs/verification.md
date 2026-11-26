# Verification

Two layers: the playbook's own verify run, and a few manual checks. The verify run is read-only.

```
ansible-playbook workstation-deploy.yml -e machine=laptop --tags verify -K
```

Press Enter at the Wazuh prompt. A good run ends with "All verification checks passed". Failures fail the play. Warnings are reported only.

Run it after the reboot that follows the first build and again after any change. A dry run (`--check`) ends before the verification section, because verification reads the live state.

## What it checks

| Check | Fails the run when |
|---|---|
| Packages | A required RPM is missing, or a package on the removal list is still installed |
| Apps and desktop | A Flatpak or the file client is missing, or a system-wide desktop default is not in place |
| Firewall | Any active zone other than `drop` |
| Listeners | Anything listens on a non-loopback address |
| Services | A service that should be masked is not |
| Secure Boot | It is off (the laptop's flag requires it) |
| Bluetooth | `AutoEnable=false` is not set, or `bluetoothd` still loads the input plugin |
| USBGuard | It is not active, or its policy is empty |
| Tunnels | A profile is missing or set to autoconnect, or has no preshared key |
| Dispatcher | The script is missing or not executable |
| Trusted Wi-Fi | The profile is not DHCP with the real MAC |
| Timers and sockets | Automatic updates, the smart-card socket or the firewall are not enabled |
| Wazuh | A Wazuh repository file exists, or `wazuh-agent` is version-locked |
| Firefox | The policy file is missing |
| SSH | `ssh-sk-helper` is missing, so hardware-key SSH would not work |

| Warning | Meaning |
|---|---|
| IPv6 still on in the running kernel | A reboot is pending |
| Wazuh agent not connected | Expected only when neither the home Wi-Fi nor `wg0` is up |
| No security key visible | Plug one in, and allow it in USBGuard |
| Printer queue missing | The CUPS host was not reachable; re-run at home |

## Manual checks

```
ip -br addr show                          # the address on the trusted Wi-Fi is the reserved one
sudo wg show                              # shows the tunnel when off the trusted Wi-Fi
sudo usbguard list-devices --blocked      # anything unexpected here was blocked
sudo auditctl -s | grep enabled           # enabled 2 once the baseline and a reboot are done
authselect current                        # faillock, pwhistory and without-nullok
sysctl net.ipv4.conf.all.rp_filter        # 2 (loose; strict breaks the full tunnel)
ssh -G bastion | grep -E '^(hostname|user|port|identityfile) '
```

If the Wazuh agent shows `status='pending'`, check the address first (`ip -br addr show`). A wrong address means the profile isn't on the real MAC, so the reservation didn't apply. Fix the MAC in GNOME Settings, and the agent reconnects within a minute.

If a tunnel profile is refused, check the preshared key lines in its NetworkManager file. The setting is two lines in the `[wireguard-peer.<server public key>]` section, `preshared-key=<key>` and `preshared-key-flags=0`. A misspelt line makes NetworkManager refuse the file, and `nmcli connection load <file>` shows why.
