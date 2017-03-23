## Requirements for Arch and derivates

 - OS dependencies: `pacman -S nss jq xsel`
 - PHP >= 5.6
 - PHP Extensions: `cli, curl, mbstring, mcrypt, xml, zip`
 - Optional PHP Packages: `sqlite3, mysql, pgsql`

## Sudo and $HOME

Valet makes use of **`sudo`** to perform some of its tasks. This implies that for Valet to perform correctly your user needs to be configured as a **sudo** user and `sudo` needs to pass the `$HOME` environment variable.

[Sudo and the $HOME Environment Variable](https://github.com/cpriego/valet-linux/wiki/Sudo-and-the-HOME-Environment-Variable)