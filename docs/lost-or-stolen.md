# Lost or stolen

Cut a missing laptop off from the homelab and the VPS, and close anything it was signed in to. The laptop holds a WireGuard path into the home network, including SSH to the bastion, so the tunnels go first.

## What protects it in the meantime

The disk is encrypted with a passphrase at every boot, the BIOS has a supervisor password, tamper detection is on, Secure Boot is on, and USB boot is off. The SSH keys on it are hardware key handles, useless without a security key and its PIN. The WireGuard private keys are the real exposure if the disk were ever unlocked, which is why the peers are removed rather than left in place.

## Order

1. **Router:** remove or disable the laptop's peer on the home tunnel (`wg0`, tunnel address `10.0.200.6`), then apply.

2. **VPS:** remove the laptop's peer (the laptop's `wg1`, tunnel address `10.0.201.6`) from the VPS's WireGuard interface, which is `wg0` on the VPS. Delete that `[Peer]` block from `/etc/wireguard/wg0.conf`, then apply it live:

   ```
   sudo bash -c 'wg syncconf wg0 <(wg-quick strip wg0)'
   sudo wg show wg0          # the peer must be gone
   ```

   Do not restart `wg-quick@wg0`. The VPS's DNS server listens on the tunnel address and loses its listener when the interface goes down.

3. **Wazuh:** check the laptop agent's last keep-alive (when it last connected, and from where), then remove the agent from Agents management.

4. **Router:** remove the DHCP reservation for the laptop's MAC (`10.0.10.14`) and any rules that name that address.

5. **Accounts signed in on the laptop:**
   - Password manager web vault: deauthorize the sessions, and change the master password if there is any doubt.
   - File sync, notes sync and music server: remove the laptop's session or device, or change the password.

6. **If a security key went missing with it:** remove that key's public keys from the bastion and the VPS (`authorized_keys`), and use the other key.

## Rebuilding a replacement

Generate **new** WireGuard keys and a **new** preshared key per tunnel (`wg genpsk`). Don't reuse the backup on the drive: those keys are the lost ones. Add the new peers, each with its preshared key, on the router and the VPS. On the VPS that means a `PresharedKey` line in `wg0.conf`, applied with the `syncconf` command above.

Back up the new tunnel configs to the drive as an age-encrypted archive (`age -p`, passphrase), and test that it decrypts. Copy it to the drive and its backup copy, update the file name in the playbook header, then follow the [build](build.md).

## What this does not cover

A laptop that was unlocked and in use when it was taken. That is an incident, not a lost device: do all of the above at once, and review Wazuh for the laptop's activity.
