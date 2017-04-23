Valet *Linux* is installed as a `composer` global package. You need to have composer installed in your system and ideally have the composer global tools added to your `PATH`.

Please review your system specific requirements **before installing** and remember to check the [F.A.Q.](https://github.com/cpriego/valet-linux/wiki/FAQ) for common questions or errors before posting an issue.

## Installation

### WARNING

Please **do not, under any circumstance, install valet with root OR the `sudo` command**. Kittens could die.

1. Install Valet with Composer via `composer global require cpriego/valet-linux`.
2. Run the `valet install` command. This will configure and install Valet and DnsMasq, and register Valet's daemon to launch when your system starts.

Once Valet is installed, try pinging any `*.dev` domain on your terminal using a command such as `ping foobar.dev`. If Valet is installed correctly you should see this domain responding on `127.0.0.1`.

Valet will automatically start its daemon each time your machine boots. There is no need to run `valet start` or `valet install` ever again once the initial Valet installation is complete.

#### Using Another Domain

By default, Valet serves your projects using the `.dev` TLD. If you'd like to use another domain, you can do so using the `valet domain tld-name` command.

For example, if you'd like to use `.app` instead of `.dev`, run `valet domain app` and Valet will start serving your projects at `*.app` automatically.