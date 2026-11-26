# Build

The laptop is rebuilt from the break-glass drive: the two playbooks, the vars, the encrypted tunnel configs and the SSH backup. Nothing needs the network except Fedora's own repositories and the home network for the Wazuh enrollment. The playbook header in [`files/workstation-deploy.yml`](../files/workstation-deploy.yml) has the exact commands. This page is the order, and what to watch for.

## Before starting

- The router has a DHCP reservation for the laptop's **real** Wi-Fi MAC. The laptop gets `10.0.10.14` from it.
- The Wazuh `pcs` agent group exists on the manager. Enrollment with an unknown group is rejected.
- The router allows the WireGuard interface to reach the manager on TCP 1514. Enrollment (TCP 1515) is open from the USER VLAN only, so the first run happens at home.
- Have the drive and one security key.

## Order

1. **Firmware first**, from the old OS on AC power: `fwupdmgr refresh` and `fwupdmgr update` until nothing is pending.

2. **BIOS, pass one.** Set the supervisor password first (letters and numbers only, and record it before saving). Then lock BIOS settings at the boot device list, turn off the pre-desktop fingerprint, turn off the hardware that isn't used, turn on tamper detection, permanently disable the vendor tracking agent (check that it reads Not Activated first), keep Secure Boot on with its keys untouched, turn off SGX, wake-on-LAN, the network boot stacks and wake-by-Thunderbolt, and disable the management engine control. Leave UEFI-only, no CSM, virtualization, Thunderbolt user authorization and the BIOS update options as they are. Firmware updates need the update options on.

3. **Install Fedora Workstation** from a USB stick, and use "Test this media" once. Use the whole disk, Btrfs and "Encrypt my data". Create the `admin` user.

4. **Connect to the trusted Wi-Fi.** The profile must be named exactly `Home Wi-Fi`. If the welcome screen's Wi-Fi step fails, skip it and connect from the desktop. Leave it on DHCP: the playbook only switches the profile to the real MAC, and the reservation hands out the address. Never set a static address on the laptop. By hand, the setting is Wi-Fi, the profile, Identity, Cloned Address: Permanent.

5. **Update and reboot:** `sudo dnf upgrade --refresh`.

6. **Install the tools:** `sudo dnf install -y ansible-core age`.

7. **Copy the deploy directory off the drive to `~/deploy`.** Decrypt the WireGuard configs into a RAM-only tmpfs (header step 4). Run `sudo -v` first, so sudo's password prompt doesn't collide with age's passphrase prompt.

8. **Plug in only the drive and one security key, then run the main playbook.** Enter the Wazuh enrollment password when asked. It pauses to show the USBGuard policy: expect the USB root hubs, the Bluetooth adapter and whatever is plugged in. Type `yes`.

9. **Unmount the tmpfs, reboot, and run with `--tags verify`.** The first login after the reboot starts the file client and shows the dock. See [verification](verification.md).

10. **Run the baseline**, dry run first:

    ```
    ansible-playbook workstation-baseline.yml -K --check --diff
    ansible-playbook workstation-baseline.yml -K
    ```

    Then reboot. The audit kernel options and the locked audit rules only take effect at boot.

11. **Allow the remaining USB devices one at a time**, in the same port:

    ```
    sudo usbguard list-devices --blocked
    sudo usbguard allow-device -p <number>
    ```

    Check that the serial or hash is the device you mean before allowing it.

12. **BIOS, pass two.** Remove stale boot entries, turn off booting from USB, put Fedora first, and lock the boot order.

13. **SSH and Firefox.** Restore the SSH backup with the drive's restore script, then trim `~/.ssh/config` to the bastion and the VPS. Keep the untrimmed file under another name. Import Redirector's exported rules into Firefox, since the policy doesn't deploy them.

## Re-running

Both playbooks are idempotent. Always run a `--check` pass first and review the diff, then run for real. A dry run ends before the verification section, because verification reads the live state, which a dry run has not changed.

Wazuh's agent is installed once. A re-run never touches an enrolled agent, and the enrollment prompt can be skipped with Enter. Upgrades come from the manager.
