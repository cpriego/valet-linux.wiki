## Requirements for Ubuntu and derivates

 - Ubuntu >= 14.04
 - OS dependencies: `sudo apt-get install network-manager libnss3-tools jq xsel`
 - PHP >= 5.6
 - PHP dependencies: `php*-cli php*-curl php*-mbstring php*-mcrypt php*-xml php*-zip`
 - Optional PHP Packages: `php*-sqlite3 php*-mysql php*-pgsql`

**Replace the star _(*)_ with your php version**

## !!! Ubuntu 14.04 !!!

In order to use the `valet secure` command in Ubuntu **14.04** you need to add the nginx PPA because the version in the Trusty repos does not support `http2`.

To add the nginx ppa:
```
sudo add-apt-repository -y ppa:nginx/stable
sudo apt-get update
```

## Suported Ubuntu versions
 - LTS: Will get 4 year support (meaning only the latest 2 releases).
 - Non-LTS: Only get 9 months. You *should* update anyway.
 - Development: Only if I have the time. Development version are extremely unstable and prone to change. It is **very** difficult to isolate any issue.
