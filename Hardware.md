This page covers both the vehicle hardware and the electronics hardware.

### Parking lights
2 in front, 2 in rear and a number plate light. All will be 36V.  
Operated by a manual light switch (normally the mini-el uses a relay, but I want to save some relays for other use and also this way, the parking lights will work even without the ECU).

### Main lights
1 in front, 36V.  
Operated by a manual light switch (same as the parking lights).
When this light is turned on, the ECU can read it via a digital input.
Also, this light is fed through the NC terminal of a ECU relay2, so that it can be turned off when high beam is active.

### High beam
1 in front, 36V.  
Operated by the stalk switch and fed through the NC terminal of a ECU relay1, so that it will work even without the ECU.
The stalk switch is read by the ECU via a digital input. This will enable the ECU to flip the relay1 so that the high beam gets constant power and at the same time flip relay2 so that the main light is turned off. 
