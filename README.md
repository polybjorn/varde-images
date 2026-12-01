# varde-images

Raspberry Pi OS images for [Varde](https://codefloe.com/varde/varde), an info screen. Each one is the stock Raspberry Pi OS Lite (64-bit) with one addition: a service that installs the newest signed Varde release on the first boot.

Write one with Raspberry Pi Imager by opening the release's `varde.rpi-imager-manifest`. Imager then asks for the Wi-Fi and the user as it does for Raspberry Pi OS.

The images are built by `image/build.sh` in the Varde repository. Source, docs and issues live there; this repository only holds the release files.
