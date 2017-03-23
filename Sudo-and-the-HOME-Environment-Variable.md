## Sudo and the $HOME environment variable

Valet *Linux* expects a `sudo` user with the `$HOME` environment variable set.

To set the `$HOME` environment variable when using `sudo`: 
 - Open your sudoers file with `visudo`
 - Find the lines with the text `Defaults    env_keep += `
 - Append `Defaults    env_keep += "HOME"` after those lines
 - Save your changes