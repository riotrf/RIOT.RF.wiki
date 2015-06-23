#### Important notes

##### Definition "MASTER" and "SLAVE":

1. When entered from the Initiating State, the Connection State shall be in the **Master Role**
2. When entered from the Advertising State, the Connection State shall be in the **Slave Role**
3. The Link Layer in the **Master Role** will communicate with a device in the Slave Role and defines the timings of transmissions.
4. The Link Layer in the **Slave Role** will communicate with a single device in the Master Role.

##### Supervision Timeout of a connection
* To be able to detect link loss, both the master and the slave shall use a Link Layer connection supervision timer, **TLLconnSupervision**. Upon reception of a valid packet, the timer shall be reset.

* Connection supervision timeout (**connSupervisionTimeout**) is a parameter that defines the maximum time between two received Data Packet PDUs before the connection is considered lost. The **connSupervisionTimeout** shall be a multiple of 10 ms in the range of 100 ms to 32.0 s and it shall be larger than (1 + connSlaveLatency) * connInterval * 2.

* If at any time in Connection State after the connection has been established and the timer reaches the **connSupervisionTimeout** value, the connection shall be considered lost.

##### Timers that are relevant for a BLE connection
| Name | Description       |  CONNECT_REQ field |
| ---------- |:--------------------|----|
| connSupervisionTimeout | Maximum time between two received Data Packet PDUs before the connection is considered lost | Timeout |
| connInterval  | The "connection events"(1) spaced regularly with an interval of connInterval(ms)| Interval |
| connSlaveLatency  | This parameter defines the number of consecutive "connection events"(1) that the slave device is not required to listen for the master (2)| Latency |
| transmitWindowOffset | The transmit window starts at transmitWindowOffset + 1.25(3) ms after the end of the CONNECT_REQ PDU| WinOffset |
| transmitWindowSize  | The transmitWindowSize parameter shall define the size of the transmit window (a) | WinSize |

(1) A connection event is...

(2) Both the master and the slave shall have a 16-bit connection event counter (connEventCounter)

(3) 1.25 ms because this is the min of connInterval (if I got it right)