### Kinetic Mesh

* No base station
* all nodes talks to each others
* move before break philosophy
  * every 100ms(default) or 400ms(max) each node update its "cost" table. Thanks to that it knows best/fastest route between nodes. It is done by sending "test" Beacon over IPv6 to surrounding nodes and measuring time of send/receive Beacon.
* only limitation (possibility to connect node to LAN network - more connected to LAN the better)
* If unit has two radios (2.4GHz and 5 GHz) than automatically faster connection will be used to communicate with next node. The node is NEVER sending message over two radios over two frequency at same time.

### Antenna Polarity
Vertical antenna has electron inside moving UP and DOWN. The speed of movement of electrons determines frequency of anntena.
Direction of electrons movements can be check by right hand test. Thumb is showing direction and finger showing the rotation movement of electrons (while moving up/down).

Movement and rotation of electrons makes electronic wave which makes magnetic wave.
E wave = (Electronic + Magnetic wave) its determine Polarity

Antennas which are talking with each others has to match Polarity. While antenna is Vertical the node to talk with has to be vertical as well (antenna in vertical position).

### Gain (dBi)
![image](https://user-images.githubusercontent.com/24981564/164192748-25515a5b-5013-448d-9c76-4415600e7c81.png)

Gain setup depends on use case - network architecture.

### Frequency
![image](https://user-images.githubusercontent.com/24981564/164195665-bca00e53-3440-41b0-8ff7-7994bb0906ce.png)

Lover frequency - has longer wave length (better distance) but more interferences.

### OFDM
Way of transmitting data.
Select carrier frequency (example 5400 mHz)
Select bandwidth 10/20/40/80/140
The Unit is opening 10 subcarrier frequencies above carrier frequ and 10 below carrier frequ seperated by selected bandwidth.

If carrier frequ is 54000 and bandwidth set to 20 than Carrier frequ has 54020 - 59080 mHz

Ideal channel plan:
* each frequency is separated by 10% or 5mHz of spacing (to not overlap)

### Fresnel Zone
Fresnel zone (Electro-magnetic field) is being created between two connected nodes(antennas). The shape depends on distance and frequency.
As distance gets longer the Frensel Zone gest wider and longer.

![image](https://user-images.githubusercontent.com/24981564/164200262-4e7d562d-e341-4e1e-8597-d6e14b3e9261.png)

nLos NEAR Line of sight -> If something gets to F1 zone
NLos NON Line of sight -> If something gets to F2 zone