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
The following BLE packet receiving logs were generated on a NRF51 SoC capturing a default RFduino based BLE device in advertising mode.

For a better understanding of the low-level functions the DEBUG output was enabled within the following RIOT source files:
* blemin.c
* ng_nomac.c
* core/msg.c

Receiving packets from a BLE device in advertising mode will generate a lot(!) of packets/second even though it is only capturing a single advertising channel at a time. .

#### Setup BLE device
The following high-level functions are used to setup a BLE device using the ng_nomac network stack/layer:
```
blemin_init(&dev);
ng_nomac_init(nomac_stack, sizeof(nomac_stack), 5, "nomac", &dev);
```

##### Function: blemin_init
The function is used to prepare all NRF51 specific device configuration settings. Detailed information about the configuration settings will be soon added to this wiki.
```
blemin: init
blemin: switch_to_rx
blemin: add_event_cb
```

##### Function: ng_nomac_init
The function starts a new threat-loop that receives RIOT-OS kernel/core messages.
```
nomac: starting main event loop...
```

#### On receiving a packet from the blemin device (driver)
```
nomac: waiting for next incoming message (msg_receive)...
_msg_receive: 5: _msg_receive.
_msg_receive: 5: _msg_receive(): No thread in waiting list.
_msg_receive(): 5: No msg in queue. Going blocked.
blemin: isr_radio
msg_send_int: Direct msg copy from 1 to 5.
nomac: NG_NETDEV_MSG_TYPE_EVENT received
blemin; isr_event -> ISR_EVENT_RX_DONE
blemin: receive_data
Type: ADV_IND  Len: 33  Access Address: 8e89bed6  Advertising Address: c2:5e:38:97:7c:27
27 7c 97 38 5e c2 08 09 52 46 64 75 69 6e 6f 02 01 06 02 0a 04 03 03 20 22 07 ff 00 00 74 65 6d 70 
nomac: event triggered -> RX_COMPLETE
nomac: unable to forward packet of type 0 (sendto == NULL)
```

### Links
## SDR hardware
[ROUNDUP OF SOFTWARE DEFINED RADIOS (hardware)](http://www.rtl-sdr.com/roundup-software-defined-radios/)