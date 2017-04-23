## Requirements for Arch and derivates

 - OS dependencies: `pacman -S nss jq xsel networkmanager`
 - PHP >= 5.6
 - PHP Extensions: `cli, curl, mbstring, mcrypt, xml, zip`
 - Optional PHP Packages: `sqlite3, mysql, pgsql`

## Sudo

Valet makes automatic use of **`sudo`** to perform some of its tasks. This implies that for Valet to perform correctly your user needs to be configured as a **sudo** user.

Please **do not, under any circumstance, install valet with root OR the `sudo` command**. Kittens could die.