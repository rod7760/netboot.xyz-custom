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

When booting the TrueNAS installer using separate kernel and initrd files, make the `TrueNAS.update` file available from a host that the installer can reach over the network. From a shell in the installer, download it directly to `/cdrom/TrueNAS.update` using that host's URL:

```sh
curl -fL --output /cdrom/TrueNAS.update http://192.168.52.41/images/TrueNAS.update
```

Replace the example URL with the reachable address and path where you host the file. The host does not need to be public; it only needs to be accessible from the installer. Then exit the shell and continue the installation.
