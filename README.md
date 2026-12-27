# Ansible Role: StrongSwan

Ansible role for installing and configuring strongSwan IPsec VPN with the modern swanctl (VICI) interface.

This role is designed for site-to-site VPN setups with certificate-based authentication (pubkey). It uses a flexible, Jinja2-templated configuration that can be easily adapted to your inventory.

Based on [serverbee/ansible-role-strongswan](https://github.com/serverbee/ansible-role-strongswan).

## Features

- Installs strongSwan and the necessary plugins from the distribution repositories.
- Uses the modern swanctl (VICI) interface, not the deprecated stroke/starter stack.
- Optimised plugin loading for minimal footprint and maximum performance.
- Flexible connection definitions via a list of dictionaries, each rendered as a separate `.conf` file in the swanctl `conf.d/` directory.
- Connection defaults to avoid repetition and ensure consistency.
- Any plugin can be configured via the `strongswan_plugins_config` variable.
- Disables and masks the legacy `strongswan-starter` service to prevent conflicts.
- Supports Let's Encrypt certificates for the server.
- Optional AppArmor hardening (Debian/Ubuntu) and SELinux context restoration (RHEL/Fedora).
- Correct swanctl plugin loading: `vici` is loaded only by charon (the VICI server), never by swanctl (the VICI client), which avoids the `undefined symbol: action_names` plugin-load error.

## Requirements

- Ansible Core >= 2.14
- Target systems:
  - Debian 12/13, Ubuntu 24.04 (strongSwan 5.9)
  - RHEL / Rocky / AlmaLinux 9, Fedora (strongSwan 6.0 via EPEL)
- Root access.

## Role Variables

### Main Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `strongswan_conn_list` | List of connections. Each item requires a `name` (filename) and a `connection` dictionary. See example below. | `[]` |
| `strongswan_connection_defaults` | Default values for all connections (e.g. version, proposals). | See `defaults/main.yml` |
| `strongswan_plugins_config` | Any plugin can be configured here. Key is the plugin name, value is a dict of its options. | `{}` |
| `strongswan_module_settings` | Core strongSwan settings (plugin load lists, charon options). | Optimised for site-to-site |
| `strongswan_letsencrypt_enable` | Fetch certificates from Let's Encrypt and link them into the swanctl x509 directories. | `false` |
| `strongswan_apparmor_enabled` | Apply AppArmor hardening (Debian/Ubuntu only). | `false` |
| `strongswan_selinux_enabled` | Restore SELinux contexts (RHEL/Fedora only). | `false` |
| `strongswan_disable_starter` | Disable and mask the legacy `strongswan-starter` service. | `true` |
| `strongswan_package_list` | strongSwan packages to install. Set per OS family in `vars/`; override in `group_vars`/`host_vars`. | See `vars/` |

### Connection Variables

These are the keys you can use within each connection dict in `strongswan_conn_list`.

| Key | Description | Required |
|-----|-------------|----------|
| `local_addrs` | Local IP address(es). | Yes |
| `remote_addrs` | Remote peer IP address(es). | Yes |
| `local` | Dict with `auth`, `certs`, `id`, etc. | Yes |
| `remote` | Dict with `auth`, `id`, etc. | Yes |
| `children` | Dict of Child Security Associations. | Yes |
| `fragmentation` | Enable IKE fragmentation. | No (default: yes) |
| `mobike` | Enable MOBIKE. | No (default: no) |
| `proposals` | IKE proposal string. | No |
| Any other valid swanctl connection option | E.g. `dpd_delay`, `rekey_time`. | No |

## AppArmor and SELinux hardening

Both are opt-in and off by default.

- **AppArmor** (`strongswan_apparmor_enabled: true`, Debian/Ubuntu): installs the AppArmor utilities, adds the `abi/4.0` line to the swanctl/charon profiles on Ubuntu, and allows charon/swanctl to read the Let's Encrypt certificate material.
- **SELinux** (`strongswan_selinux_enabled: true`, RHEL/Fedora): installs the SELinux management tools and restores the correct SELinux context on the swanctl configuration and certificate directories so charon (running in the `ipsec_t` domain) can read them.

## Dependencies

None.

## Example Playbooks

### Basic Site-to-Site Server

```yaml
- hosts: vpn-gw-01
  vars:
    strongswan_conn_list:
      - name: office-01
        connection:
          local_addrs: "10.0.1.1"
          remote_addrs: "10.0.2.1"
          local:
            auth: pubkey
            certs: "{{ inventory_hostname }}.pem"
            id: "vpn.office-a.example.com"
          remote:
            auth: pubkey
            id: "vpn.office-b.example.com"
            children:
              office-net:
                local_ts: "10.0.1.0/24"
                remote_ts: "10.0.2.0/24"
              start_action: start
              updown: "/etc/swanctl/scripts/updown.sh"
              if_id_out: "1"
              if_id_in: "1"
    strongswan_plugins_config:
      bypass-lan:
        interfaces_use: "{{ ansible_facts.default_ipv4.interface }}"
  roles:
    - nightsnake.strongswan
```

### Using Connection Defaults

```yaml
# group_vars/all.yml
strongswan_connection_defaults:
  version: 2
  fragmentation: yes
  mobike: no
  proposals: aes256gcm16-sha384-prfsha384-ecp384
  local:
    auth: pubkey
  remote:
    auth: pubkey
  children_defaults:
    start_action: start
    esp_proposals: aes256gcm16-ecp384

# host_vars/vpn-01.yml
strongswan_conn_list:
  - name: peer-01
    connection:
      local_addrs: "10.0.1.1"
      remote_addrs: "10.0.2.1"
      local:
        certs: "vpn-01.pem"
        id: "vpn-01.example.com"
      remote:
        id: "peer-01.example.com"
      children:
        child-01:
          local_ts: "10.0.1.0/24"
          remote_ts: "10.0.2.0/24"
```

### Configuring a Custom Plugin

```yaml
strongswan_plugins_config:
  bypass-lan:
    interfaces_use: "eth0"
  attr:
    virtual_ip: "10.0.0.0/24"
  virtual_ip_pools: "10.0.0.1-10.0.0.100"
```

## Troubleshooting

### `swanctl` fails with `undefined symbol: action_names`

```
plugin 'vici' failed to load: /usr/lib/ipsec/plugins/libstrongswan-vici.so: undefined symbol: action_names
```

This happens when the `swanctl` command is told to load the `vici` plugin. `swanctl` is a VICI **client** and links `libvici` directly; the `vici` plugin under `/usr/lib/ipsec/plugins/` is the charon-**side** plugin, which depends on `libcharon` symbols (`action_names` lives in `child_cfg.c`). Loading it into a swanctl process leaves those symbols undefined.

This role loads `vici` only under `charon`, never under `swanctl`, so the error does not occur. If you see this error on a host configured before the fix, remove `vici` from the `swanctl { load = ... }` list in `/etc/strongswan.conf` (or re-run the role). A related symptom can also be caused by mixing strongSwan packages from different versions/sources; keep all strongSwan packages at one version from one repository.

## Development & Testing

1. Clone the repository.
2. Run the linter: `ansible-lint .`
3. Run the molecule test (requires Docker): `molecule test`

The molecule `default` scenario verifies the role on Debian 12 (strongSwan 5.9) and Rocky Linux 9 (strongSwan 6.0 via EPEL), asserting that the daemon is running, the connection config is generated and loaded, and `swanctl --list-sas` completes without the vici plugin-load error.

## License

MIT

## Author Information

nightsnake
