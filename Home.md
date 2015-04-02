# Welcome to the RIOT.RF!
## Capturing Bluetooth Low Energy with GNU Radio
### Get ready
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
