### Ubertooth One transceiver hardware
Ubertooth One is the USB based hardware platform of Project Ubertooth by Michael Ossmann. Project Ubertooth is an open source wireless development platform suitable for Bluetooth experimentation. Ubertooth ships with a capable BLE (Bluetooth Smart) sniffer and can sniff some data from Basic Rate (BR) Bluetooth Classic connections.

### Get your tools ready
All tools of the Ubertooth One require the project related library libbtbb. Libbtbb can be built and installed as follows:
```
git clone https://github.com/greatscottgadgets/libbtbb.git
cd libbtbb
mkdir build
cd build
cmake ..
make
make install
```

The Ubertooth repository contains host code for sniffing Bluetooth packets, configuring the Ubertooth and updating firmware. All three are built and installed by default using the following method:
```
wget https://github.com/greatscottgadgets/ubertooth/archive/2014-02-R2.tar.gz -O ubertooth-2014-02-R2.tar.gz
tar xf ubertooth-2014-02-R2.tar.gz
cd ubertooth-2014-02-R2/host
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

The tool ubertooth-btle is used to capture BLE packets. Please refer the programm help (-h) for further information about availible options.
```
ubertooth-btle -f
```

This is a sample of a captured default RFduino device in BLE advertising state:
```
systime=1432885342 freq=2402 addr=8e89bed6 delta_t=88.685 ms
40 21 27 7c 97 38 5e c2 08 09 52 46 64 75 69 6e 6f 02 01 06 02 0a 04 03 03 20 22 07 ff 00 00 74 65 6d 70 94 aa 26 
Advertising / AA 8e89bed6 (valid)/ 33 bytes
    Channel Index: 37
    Type:  ADV_IND
    AdvA:  c2:5e:38:97:7c:27 (random)
    AdvData: 08 09 52 46 64 75 69 6e 6f 02 01 06 02 0a 04 03 03 20 22 07 ff 00 00 74 65 6d 70
        Type 09 (Complete Local Name)
           RFduino
        Type 01 (Flags)
           00000110
        Type 0a (Tx Power Level)
           4 dBm
        Type 03
            20 22
        Type ff
            00 00 74 65 6d 70

    Data:  27 7c 97 38 5e c2 08 09 52 46 64 75 69 6e 6f 02 01 06 02 0a 04 03 03 20 22 07 ff 00 00 74 65 6d 70
    CRC:   94 aa 26
```