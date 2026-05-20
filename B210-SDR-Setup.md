We currently have the Ettus B210 USRP SDR (https://www.ettus.com/all-products/ub210-kit/). We installed a USB 3.1 PCIe expansion card to the server to accommodate full bandwidth data throughput over USB. A general overview of the hardware and setup can be found at https://files.ettus.com/manual/ and https://files.ettus.com/manual/page_usrp_b200.html.
 The following is an outline of how the SDR was setup:

Plug in to USB. Plug in to provided power.
* Install `uhd` drivers and binaries, following https://files.ettus.com/manual/page_install_binary.html
* Download images: go to install location and run download script `/usr/lib/uhd/utils/uhd_image_downloader.py` as `sudo`
* Run `uhd_usrp_probe`, should see information
* Run `uhd_find_devices`, should display serial address needed for GNU radio
* Power light on back should now be orange when using power supply, signifying that it is setup
* To get working with gnuradio, must set environment variable `UHD_IMAGES_DIR="/usr/share/uhd/4.9.0/images"` or image directory
* Edited `/etc/environment` to add the environment variable, logged out then logged back in and it works.
* For gqrx: set Device: Other, then Device string: `uhd`.
* To work in GNU radio, set the `serial` argument equal to the device serial address found with `uhd_find_devices`. Confirmed to work with `osmosdr` source and `USRP` source blocks.

The B210 is capable of 56 MHz at 12-bit ADC. This means that the data throughput can be very high. Up to around 8 MHz bandwidth it works fine, but after that the data stream starts to overflow as the incoming signal can not be processed fast enough and packets have to be dropped. Enabling additional threads in gnu radio fixes this some, but not fully. It is likely that a hardware upgrade will be required to stream in the full 56 MHz bandwidth at full resolution, but a closer investigation into limiting components should be done to determine the limiting factor.
