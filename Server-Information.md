The main control computer for the radio telescope setup is a Dell PowerEdge R720, hostname TuftsRT-server-R720.

- 2x Intel Xeon E5-2690 2.9 GHz 8-core CPUs
- 128 GB (16x8GB) DDR3 Registered Memory
- 2x 750W redundant power supplies

It was purchased in 2023 from TheServerStore. In 2025, an NVIDIA Quadro 600 (yes, really) was installed to enable a multiple video outputs. Also in 2025, a PCI USB3 expansion card was installed. Currently (Spring 2026), two 4TB hard drives are installed (Seagate Barracuda, 190 MB/s max sustained write speed).

The server is running Ubuntu 24.04.1 LTS (Desktop).

We have a DHCP reservation for IP 130.64.84.201 on the Tufts-Secure network. The MAC address is `44:A8:42:24:A8:D8`. SSH is enabled by default.