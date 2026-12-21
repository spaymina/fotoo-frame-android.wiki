An Android equivalent of paid Fotoo apk (for displaying photos from an SMB server), with weather information added from a Netatmo Weather sensor in Home Assistant/HA Met.no sensor.

It keeps track of the files that have already been displayed, so after a restart it doesn't start the slideshow from scratch but always picks up where it left off.

It’s not configurable through the GUI, so the IP address and HA token need to be set in the .kt file before compiling :D