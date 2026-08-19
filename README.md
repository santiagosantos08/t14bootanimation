## Showcase

[![Watch the video showcase](t14exploded/thinkpad.png)](https://github.com/santiagosantos08/t14bootanimation/blob/main/video_showcase.mp4)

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
