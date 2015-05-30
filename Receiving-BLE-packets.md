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

##### Function: switch_to_rx
This function switches the device to receive state and configures the corresponding receive buffer (_rx_buf global array). NRF_RADIO is a simple struct of pointers to actual memory addresses of the NRF51.  (check: cpu/nrf51822/include/nrf51.h). Detailed information about the most important NRF_RADIO configuration 'pointers' will be soon added to this wiki.
 
```
    NRF_RADIO->PACKETPTR = (uint32_t) & (_rx_buf[_rx_next]);
    NRF_RADIO->TASKS_RXEN = 1;
```

##### Function: add_event_cb
The function is used to add an event callback function to the BLE device driver. This function is called within the startup code of the NOMAC layer to register the NOMAC callback function _event_cb() within the same source file.
```
    /* ng_nomac: _nomac_thread() */
    dev->driver->add_event_callback(dev, _event_cb);
    
    /* blemin: _add_event_cb() */
    dev->event_cb = cb;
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