The camera we have for monitoring the roof is an Amcrest IP5M-T1179EB. It is powered by injecting 12V into the ethernet cable in the control room, then splitting it and powering the camera directly on the roof. Here are the specifications for our model:

- Model: `Amcrest IP5M-T1179EB-28MM`  
- S/N: `AMC0803AA67E53797F`  
- Mac: `9C:8E:CD:3C:85:DE`  
- IP (DHCP reserved): `130.64.84.111`  

Access to the camera is exposed through the Amcrest web page by visiting the root address, http://130.64.84.111/. This is also where various settings can be configured. The video is also exposed via Real Time Streaming Protocol (RTSP), and can be viewed for example using `ffplay` with 

`ffplay -i "rtsp://admin:PASSWORD@130.64.84.111/cam/realmonitor?channel=1&subtype=00"`

with `PASSWORD` replaced with the usual password.

We will eventually want to embed the livestream in a custom webpage. For this, we need to convert the RTSP stream into a different format compatible with default browser rendering. One such approach is to use WebRTC which allows for such real-time data streaming on the web. To implement this, we could run something like go2rtc (https://go2rtc.org/) on the server which listens to the RTSP stream and converts it to other formats, including WebRTC. We may also be able to use go2rtc to add recording buffers, overlays, or other processing we might want to do to the video before publishing it.

