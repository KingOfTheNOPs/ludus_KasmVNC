# Ansible Role: Ludus KasmVNC

An Ansible role for [Ludus](https://ludus.cloud) that installs and configures
[KasmVNC](https://github.com/kasmtech/KasmVNC) on an Ubuntu workstation. It
installs the distro-matched release package, creates a browser credential,
configures the desktop session, and runs KasmVNC as a persistent systemd user
service.

> [!WARNING]
> The defaults use the intentionally weak lab credential `localuser:password`
> and a locally generated self-signed TLS certificate. Change these values before using the
> role outside an isolated Ludus lab.

## Requirements

- Ubuntu 22.04 (Jammy) or 24.04 (Noble), 64-bit x86
- An existing non-root workstation account
- systemd and internet access from the Ludus host
- A supported desktop environment already installed on the VM

## Role Variables

The defaults are suitable for the standard Ludus Ubuntu desktop template:

```yaml
ludus_kasmvnc_version: "1.5.0"
ludus_kasmvnc_os_user: localuser
ludus_kasmvnc_username: localuser
ludus_kasmvnc_password: password
ludus_kasmvnc_desktop_environment: gnome
ludus_kasmvnc_display: 1
ludus_kasmvnc_websocket_port: 8444
ludus_kasmvnc_listen_interface: 0.0.0.0
ludus_kasmvnc_require_ssl: true
ludus_kasmvnc_manage_self_signed_certificate: true
ludus_kasmvnc_resolution_width: 1920
ludus_kasmvnc_resolution_height: 1080
```

The supported values for `ludus_kasmvnc_desktop_environment` are `gnome`,
`mate`, `xfce`, `lxde`, `lxqt`, `kde`, and `cinnamon`. The chosen desktop must
already be installed. Changing the Kasm username or password rotates the
managed browser credential on the next deployment. Set
`ludus_kasmvnc_manage_self_signed_certificate: false` and provide readable
`ludus_kasmvnc_ssl_certificate` and `ludus_kasmvnc_ssl_key` paths to use an
externally managed certificate.

## Example Playbook

```yaml
---
- name: Install KasmVNC
  hosts: ubuntu_workstations
  roles:
    - ludus_kasmvnc
  vars:
    ludus_kasmvnc_os_user: localuser
    ludus_kasmvnc_username: localuser
    ludus_kasmvnc_password: password
```

## Example Ludus Range Config

```yaml
ludus:
  - vm_name: "{{ range_id }}-ubuntu"
    hostname: "{{ range_id }}-ubuntu"
    template: ubuntu-24.04-x64-desktop-template
    vlan: 99
    ip_last_octet: 30
    ram_gb: 8
    cpus: 4
    linux: true
    roles:
      - name: ludus_kasmvnc
    role_vars:
      ludus_kasmvnc_os_user: localuser
      ludus_kasmvnc_username: localuser
      ludus_kasmvnc_password: password
```

After deployment, browse to `https://<workstation-ip>:8444` and accept the
self-signed certificate. With the defaults, sign in as `localuser` with
password `password`.

## Upgrade Behavior

Release packages are pinned by SHA-256. To change versions, update
`ludus_kasmvnc_version` and the matching filename/checksum entries in
`defaults/main.yml`. Existing desktop configuration is retained and the user
service is restarted only when managed configuration or credentials change.
Deployment validation checks both the authenticated web endpoint and the
selected desktop process, so a crashed desktop session fails the role rather
than presenting an unusable KasmVNC canvas. It also verifies that the desktop
exports KasmVNC's Xauthority file and that an authenticated X11 client can
connect, which keeps sandboxed applications such as Ubuntu's Firefox snap
working inside the remote session.

Keyboard input uses KasmVNC's raw keyboard mode by default, matching the Ludus
Kali template so input is delivered correctly to desktop authentication and
lock-screen prompts. Set `ludus_kasmvnc_raw_keyboard: false` when the client
keyboard layout must be mapped instead of using the server layout.

GNOME screen locking is disabled by default for the managed remote session,
because KasmVNC's authenticated web endpoint is the access boundary and GNOME
secure prompts are unreliable in headless sessions. Set
`ludus_kasmvnc_disable_desktop_lock: false` to retain normal GNOME locking.

## License

MIT

## Author Information

Created by Andrew Gomez for [Ludus](https://ludus.cloud/).
