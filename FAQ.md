### Contents
<a href="#valet-install">Why can't I run `valet install`?</a>
<a href="#database">What about the Database?</a>
<a href="#ssl">Why do I get certificate errors after securing a site?</a>
<a href="#config-files">What files does Valet _Linux_ change?</a>
<a href="#network-connection">Why is my network connection dropped after installing or changing the TLD?</a>
<a href="#tips">Any other tips?</a>

-------------------------------------------------------------------------------

<a name='valet-install'/>
## Why can't I run `valet install`?

Check that you've added the `.composer/vendor/bin` or `.config/composer/vendor/bin` directory to your `PATH` in either `~/.bashrc` or `~/.zshrc`.

If you don't want the composer global tools added to your path simply run `valet install` directly with the next command:
```
test -d ~/.composer && bash ~/.composer/vendor/bin/valet install || bash ~/.config/composer/vendor/bin/valet install
```

<a name='database'/>
## What about the Database?

Well, your choice! You could use the superlight SQLite **`sqlite3`**, the extremely versatile MariaDB/MySQL **`mariadb-server or mysql-server`** or even the powerful PostgreSQL **`postgresql`**. Just don't forget to install the corresponding php package for it.

<a name='ssl'/>
## Why do I get certificate errors after securing a site?

Because of the way Firefox and Chrome/Chromium/Opera/Any.Other.Blink.Based.Browser manages certificates in Linux the experience when **securing** a site might not be as smooth as it is in OSX.

Whenever you secure a site you'll need to restart your testing browser so that it can trust the new certificate and you'll have to do the same when you unsecure it.

If you have **secured** a domain you will not be able to share it through Ngrok.

<a name='config-files'/>
## What files does Valet _Linux_ change?

Valet 2.0 will overwrite the Nginx, PhpFPM config files. If you've previously configured Nginx please backup your files before upgrading.

<a name='network-connection'/>
## Why is my network connection dropped after installing or changing the TLD?

**NetworkManager** loves being involved in everything network-related including DNS. We configure **DnsMasq** through **NetworkManager** so your network connection _**might**_ drop whenever you **install** Valet or change the domain. To solve this simply reconnect to your network.

<a name='tips'/>
## Any other tips?

Oh yeah!, for those looking for a beautiful looking Database management tool like Sequel Pro but for Linux* try out Valentina Studio, it's free, multiplatform and supports all of the databases mentioned above.

[You can check it here](https://www.valentina-db.com/en/valentina-studio-overview)

[And download it here](https://www.valentina-db.com/en/studio/download)

_* I know it is GNU/Linux but is too long and it confuses people even more_