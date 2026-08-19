## Showcase

![Showcase](video_showcase.gif)

(this is a 20fps gif, the actual thing plays at 50, github limits individual files to 10mb..)

## Prerequisites

This theme relies on Plymouth's `script` module. Depending on your distribution, this module may not be installed by default. You can install it using the following commands:

* **Ubuntu / Debian**
  ```bash
  sudo apt update
  sudo apt install plymouth-theme-script
  ```

* **Fedora**
  ```bash
  sudo dnf install plymouth-plugin-script
  ```

* **Arch Linux**
  The script module is included in the core `plymouth` package available via the AUR:
  ```bash
  yay -S plymouth
  ```

## Installation

1. Copy the theme directory to your system's Plymouth themes directory using `sudo`:
   ```bash
   sudo cp -r t14exploded /usr/share/plymouth/themes/
   ```
   *Note: The directory name (`t14exploded`) must match the theme configuration name. Plymouth expects the theme directory name to match the name of the `.plymouth` file inside it (e.g., `t14exploded.plymouth`), as well as the `ImageDir` and `ScriptFile` paths declared inside that file.*

2. Set `t14exploded` as the default theme:
   ```bash
   sudo plymouth-set-default-theme -R t14exploded
   ```

3. Regenerate your system's initramfs to apply the changes:
   * **Ubuntu / Debian**
     ```bash
     sudo update-initramfs -u
     ```
   * **Fedora**
     ```bash
     sudo dracut --force
     ```
   * **Arch Linux**
     ```bash
     sudo mkinitcpio -P
     ```

4. Reboot your system to view the boot animation.

## Customization

To learn how to tweak or edit Plymouth script animations, refer to the [Plymouth Scripting Documentation](https://www.freedesktop.org/wiki/Software/Plymouth/Scripts/).

This theme assumes you are using Luks and have a 1080p screen, you'll have to modify it otherwise.
The Fedora logo is also hard coded, you'll have to replace it with your own if you are not using Fedora, this doesn't require editing the script just change the png for another one with the same name, it gets automatically centered.
