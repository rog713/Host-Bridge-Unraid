# ESP Host Bridge for Unraid

Releases of the Host Bridge Unraid plugin. From 5.0.0 the plugin is built from Host Bridge core in
[Host-Bridge-V4](https://github.com/rog713/Host-Bridge-V4) (`host-bridge/unraid/unraid_plugin`). The files in this
repository are the old 2026.03 plugin line and are no longer updated.

## Install or upgrade

1. Download `esp-host-bridge.plg` from the latest release. It carries the package inside it.
2. Copy it to the Unraid flash drive, for example `/boot/esp-host-bridge.plg`.
3. On Unraid run `plugin install /boot/esp-host-bridge.plg forced`. `forced` is needed over V4, whose version sorts
   above 5.0.0.
4. Open the plugin's page and set the web page password.

Settings in `/boot/config/plugins/esp-host-bridge/` are kept.
