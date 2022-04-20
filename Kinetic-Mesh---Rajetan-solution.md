### Kinetic Mesh

* No base station
* all nodes talks to each others
* move before break philosophy
  * every 100ms(default) or 400ms(max) each node update its "cost" table. Thanks to that it knows best/fastest route between nodes. It is done by sending "test" Beacon over IPv6 to surrounding nodes and measuring time of send/receive Beacon.
* only limitation (possibility to connect node to LAN network - more connected to LAN the better)
* If unit has two radios (2.4GH and 5 GH) than automatically faster connection will be used to communicate with next node. The node is NEVER sending message over two radios over two frequency at same time.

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

