![.github/workflows/main.yml](https://github.com/wf72/systemd_timesyncd/actions/workflows/.github/workflows/main.yml/badge.svg)
# systemd_timesyncd

Ansible role sets the timezone and configures time synchronization:
- **systemd-timesyncd** on systems where it is the default NTP client
- **chrony** on systems where chrony is used by default

Based on role [stuvusit.systemd-timesyncd](https://github.com/stuvusIT/systemd-timesyncd)

## Requirements

OS:
- debian:
  - 12 (systemd-timesyncd)
  - 13 (systemd-timesyncd)
- ubuntu:
  - 22.04 (systemd-timesyncd)
  - 24.04 (systemd-timesyncd)
  - 26.04 (chrony)

The timezone is set on Debian >= 12 and Ubuntu >= 20.04.

## Role Variables

Common variables:

| Name                               |   Default/Required    | Description                                                                       |
| ---------------------------------- | :-------------------: | --------------------------------------------------------------------------------- |
| `timesync_timezone`                |       `Etc/UTC`       | Timezone to set (relative to `/usr/share/zoneinfo`)                               |
| `timesync_ntp_hosts`               |                       | Array of NTP hosts                                                                |
| `timesync_fallback_ntp_hosts`      | `{0..3}.pool.ntp.org` | Array of fallback NTP hosts                                                       |
| `timesync_write_hwclock_on_change` |        `false`        | Whether to write the time to the hardware clock after changing the configuration. |

systemd-timesyncd variables (Debian 12+, Ubuntu 22.04–24.04):

| Name                               |   Default/Required    | Description                                                                       |
| ---------------------------------- | :-------------------: | --------------------------------------------------------------------------------- |
| `timesync_rootdistancemaxsec` | | Maximum acceptable root distance, i.e. the maximum estimated time required for a packet to travel to the server we are connected to from the server with the reference clock. |
| `timesync_pollintervalminsec`,`timesync_pollintervalmaxsec` | | The minimum and maximum poll intervals for NTP messages. Polling starts at the minimum poll interval, and is adjusted within the specified limits in response to received packets. |

chrony variables (Ubuntu 26.04):

| Name                          | Default/Required | Description                                                          |
| ----------------------------- | :--------------: | -------------------------------------------------------------------- |
| `chrony_allow_enable`         |     `false`      | Whether to allow NTP client access from the networks listed in `chrony_allow`. |
| `chrony_allow`                |   `127.0.0.1`    | Array of networks/addresses allowed to use this NTP server.          |
| `chrony_enable_leap_second_options` | `false`    | Whether to enable leap second handling options (`leapsecmode`, `maxslewrate`, `smoothtime`). |


## Dependencies

None

## Example Playbook

```yml
- hosts: all
  roles:
  - role: wf72.systemd_timesyncd
    vars:
      timesync_timezone: Europe/Moscow
      timesync_ntp_hosts:
        - some.ntp.host
        - another.ntp.host
```

## License

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).

## Author Information

- [Andrey Dorofeev](https://github.com/wf72)
