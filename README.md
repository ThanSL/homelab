# Homelab

A VirtualBox lab for practising network security, firewalling and DFIR.

## Topology

```
Internet -- home router -- host PC
                              | VirtualBox NAT
                             WAN
                           OPNsense
              +---------------+---------------+
      LAN 10.10.10.0/24              ATTACK 10.10.20.0/24
      Windows 10 (DFIR_LAB)          Kali Linux
```

## Firewall rules (first match wins)

| Interface | Action | Destination | Purpose |
|---|---|---|---|
| ATTACK | Block | Home network | Keep Kali away from my real devices |
| ATTACK | Pass | Any | Internet and lab access |
| LAN | Block | Home network | Keep the lab VM away from my real devices |
| LAN | Pass | Any | Default allow |

## IDS

Suricata on the ATTACK interface, in IDS (detection only) mode.
Verified with a self-hosted test page that triggers
`GPL ATTACK_RESPONSE id check returned root`.

## Screenshots

### Firewall rules
![Firewall rules](screenshots/firewall-rules.png)

### Blocked traffic in Live View
![Live View](screenshots/live-view-block.png)

### Suricata alerts
![Suricata alerts](screenshots/suricata-alert.png)

## Troubleshooting notes

- **Block rule not matching:** the `HOME_NET` alias was empty, so Kali could
  still ping my host. Found it via Live View and Diagnostics > Aliases.
- **Rule order:** the LAN block rule sat below "Default allow", so it never
  matched. Moved it above.

## Next steps

- Suricata in IPS mode
- DMZ zone with a vulnerable target (Metasploitable 2)
- Central logging with Wazuh
