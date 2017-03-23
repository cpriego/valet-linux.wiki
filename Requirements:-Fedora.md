## Requirements for Fedora and derivates
 
 - Fedora >= 24
 - OS dependencies: `dnf install nss-tools jq xsel`
 - PHP >= 5.6
 - PHP Extensions: `cli, curl, mbstring, mcrypt, xml, zip`
 - Optional PHP Packages: `sqlite3, mysql, pgsql`

## Sudo and $HOME

Valet makes use of **`sudo`** to perform some of its tasks. This implies that for Valet to perform correctly your user needs to be configured as a **sudo** user and `sudo` needs to pass the `$HOME` environment variable.

[Sudo and the $HOME Environment Variable](https://github.com/cpriego/valet-linux/wiki/Sudo-and-the-HOME-Environment-Variable)

## Regarding SELinux

Fedora users are *expected* to have knowledge of SELinux and how to configure or disable it while Valet makes changes to the system files, otherwise you will receive errors about changes that could not be made.

The easiest way is to set SELinux in Permissive mode.

## How to set SELinux in Permissive Mode

Temporarily (until reboot): `sudo setenforce 0`

Permanent:
 - Open `/etc/selinux/config`
 - Change `SELINUX=enforcing` to `SELINUX=permissive`
 - Reboot