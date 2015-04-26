## Prequisites

### Hardware

1. esp8266 module
2. 3.3V FTDI FT232RL USB to TTL Serial Converter - [example](http://www.ebay.co.uk/itm/221552218333)

### Pinout

![pinout](http://playground.boxtec.ch/lib/exe/fetch.php/wireless/esp8266-pinout_etch_copper_top.png)
### Wiring

  * Vcc = 3.3V (needs around 300-400mA peak)
  * Gnd = -ve ground
  * CH_PD = 3.3v (solder a 1k resistor to Vcc)
  * UTXD = Tx data connect to Txd on FTDI/Serial interface
  * URXD = Rx data connect to Rx of FTDI/Serial interface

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
3. Download [AT Thinker firmware](http://www.electrodragon.com/w/ESP8266_Firmware#AT-thinker_Firmware)
4. Connect GPI0 to ground to enable firmware update mode
5. Flash ROM
```
./esptool.py -p /dev/tty.usbserial-A50285BI write_flash 0x000000 v0.9.5.2\ AT\ Firmware.bin
```

## Joining a network

```
AT // say hello

OK
AT+CWMODE=1 // make chip be a wireless client (2 = access point, 3 = both)

OK
AT+CWLAP // list available networks
+CWLAP:(3,"SSID",-65,"00:00:00:00:00:00",1)

OK
AT+CWJAP="SSID","PWD" // join a wireless network (no spaces)

OK
AT+CIFSR // print ip address
+CIFSR:STAIP,"00.00.00.00"
+CIFSR:STAMAC,"00:00:00:00:00:00"

OK
```

## Resources

 * [Command list](http://wiki.iteadstudio.com/ESP8266_Serial_WIFI_Module)
 * [Upgrading firmware](https://www.ukhas.net/wiki/esp8266_firmware_update)