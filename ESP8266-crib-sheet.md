```
AT+RST - resets the firmware
AT+GMR - prints the firmware version
AT+CWLAP - list available wifi networks
AT+CWJAP="SSID","password" - connect to wifi network
```

## Prequisites

### Hardware

1. esp8266 module
2. 3.3V FTDI FT232RL USB to TTL Serial Converter - [example](http://www.ebay.co.uk/itm/221552218333)

### Upgrading the firmware

1. Install pyserial
```
wget https://pypi.python.org/packages/source/p/pyserial/pyserial-2.7.tar.gz#md5=794506184df83ef2290de0d18803dd11
unzip pyserial-2.7.tar.gz
cd pyserial-2.7
sudo python setup.py install
```
2. Obtain esptool
```
git clone https://github.com/themadinventor/esptool
cd esptool
```
3. Make sure it works (n.b. change the path to the right device for your system)
```
./esptool.py -p /dev/tty.SLAB_USBtoUART read_mac
```

https://www.ukhas.net/wiki/esp8266_firmware_update