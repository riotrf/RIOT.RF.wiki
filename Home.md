# Welcome to the RIOT BLE dev wiki

## Capturing Bluetooth Low Energy with GNU Radio
### SDR transceiver hardware
Your SDR device must offer a minimum Sample rate of 4.000.000 samples/sec and Frequencies around 2.4 GHz. The SDR device as well should be usable as GNU Radio osmocom/osmosdr source device. The HackRF One SDR was used for all GNU Radio related tasks described within this document. Other SDRs should also work well.     

### Get your tools ready
Make sure you have the required dependencies installed
```
apt-get install build-essential cmake libusb-1.0-0-dev`
```

Install the latest GNU Radio version and osmosdr library
```
apt-get install gnuradio
apt-get install libgnuradio-osmosdr0.1.3
```

Fetch the latest hackrf source code from github and build it using cmake
```
git clone https://github.com/mossmann/hackrf.git
cd hackrf/host
mkdir build
cd build
cmake ..
make
make install
```

Rename the libhackrf shared object file if you run into errors starting on of the hackrf tools
```
rm /usr/local/lib/libhackrf.so.0
cp /usr/local/lib/libhackrf.so.0.3.0 /usr/local/lib/libhackrf.so.0
```

## Receiving BLE packets in RIOT-OS
The following BLE packet receiving logs were generated on a NRF51 SoC capturing a default RFduino based BLE device in advertising mode. The DEBUG output was enabled within the ng_nomac.c and core/msg.c source files to get detailed information about the BLE low-level function calls used. Receiving packets from a BLE device in advertising mode will generate a lot(!) of packets/second even though it is only capturing one advertising channel at a time. .

The following high-level functions are used to setup a BLE device using the ng_nomac network stack/layer:
```
blemin_init(&dev);
ng_nomac_init(nomac_stack, sizeof(nomac_stack), 5, "nomac", &dev);
```


### Links
## SDR hardware
[ROUNDUP OF SOFTWARE DEFINED RADIOS (hardware)](http://www.rtl-sdr.com/roundup-software-defined-radios/)