Future plans and potential upgrade projects.

* Show camera feed over the web: Use something like go2rtc to convert the RTSP camera stream to a web format and host it.
* Docker-ize software: Make a Docker image for the SRT code with stable dependency builds and have this run in a dedicated container on the server. Can also make containers for storage and for camera conversion processes. Should check if there is any significant performance loss when using Docker for handling high-bandwidth data streams (e.g. compare max bandwidth stream without dropping data in bare metal vs Docker instances)
* Remote accessibility: Expand on previous forks of MIT Haystack code and allow for queuing of observations and user-specific data.
* NAS/Storage: Upgrade the storage pool on the server, including adding redundancy. Using TrueNAS or something similar, could partition into user-specific storage bins where data is saved and can be accessed via SFTP or by mounting over the network.
* Dual polarization septum-style feed using both SDR channels. Some MIT code support in W1XM branch of SRT code (not yet merged?)
* GPSDO upgrade module for B210 with higher timing precision for better frequency reference and timing, maybe needed for interferometry (https://www.ettus.com/all-products/gpsdo-tcxo-module/)
* Climate monitoring: temperature and wind speed sensors on the roof, streaming telemetry. 
* High-bandwidth operation: May need some kind of high-capacity RAM buffer where data is stored during acquisition before full disk write. This might only be needed for storing raw I/Q signal or for interferometry.
* InP LNAs from MIT - contact is Daniel Sheen (MIT)
* Better band pass filter for 1420 MHz: Potentially have interference from cell and pager bands, may want to buy / build a better band pass filter. Daniel Sheen has designs, could buy from somewhere else.