# This is an experimental integration of LWM2M into the NodeMCU firmware

1. Grab the repo and build the firmware
(first build the complete toolchain for the ESP).

2. Upload the files in the bin directory:
(assuming that your device is /dev/cu.wchusbserial1410)

      esptool.py -p /dev/cu.wchusbserial1410 erase_flash
      esptool.py -p /dev/cu.wchusbserial1410 write_flash -fm dio 0x00000 0x00000.bin
      esptool.py -p /dev/cu.wchusbserial1410 write_flash -fm dio 0x10000 0x10000.bin


3. Play with LWM2M in the lua environment. It is a LWM2M client only and there are at
the moment not so much functionality:

c = lwm2m:Client()

will create client.

c:listen(port)
sets up the port for getting CoAP requests in (this will be the default CoAP one in the future).

...
