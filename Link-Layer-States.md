The operation of the Link Layer can be described in terms of a state machine with the following five states:
* Standby State
* Advertising State
* Scanning State
* Initiating State
* Connection State

[[images/Fig1.1-Link_Layer_states.png]]

The Link Layer state machine allows only one state to be active at a time. The Link Layer shall have at least one Link Layer state machine that supports one of Advertising State or Scanning State. The Link Layer may have multiple instances of the Link Layer state machine.