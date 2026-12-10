## netboot.xyz-custom

Fork me! This repo will allow you to create custom menus within netboot.xyz.
It works by using your github user name that you input and chains to this URL:

    https://raw.githubusercontent.com/${github_user}/netboot.xyz-custom/master/custom.ipxe

Once forked, you can edit the menu as much as you want. You can compile the iPXE image to
set the `github_user` name early on so that your Github user name is set ahead of time and
will automatically display your custom submenu on boot. You can also set your Github user
name from the Utilities menu (**Tools:** -> **Utilities** -> **netboot.xyz tools:**) which
will cause a custom menu to appear in the main menu.

If you are new to iPXE scripting, take a look at `custom.ipxe.example` and build up from that.

## TrueNAS installer note

When booting the TrueNAS installer using the separate kernel and initrd files, download and extract the compressed `TrueNAS.update.tar.gz` release asset from a shell in the installer before continuing. The archive should contain `TrueNAS.update` at its top level:

```sh
curl -fL --output /tmp/TrueNAS.update.tar.gz https://github.com/rod7760/netboot.xyz-custom/releases/download/truenas-27.0.0-boot-files/TrueNAS.update.tar.gz
tar -xzf /tmp/TrueNAS.update.tar.gz -C /cdrom
```

This extracts the file to `/cdrom/TrueNAS.update`. Then exit the shell and continue the installation.
