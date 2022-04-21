### Kinetic Mesh

**Rajetan operate in network layer 2**<br>
**To connect two networks we can use Ingress service**

* No base station
* all nodes talks to each others
* move before break philosophy
  * every 100ms(default) or 400ms(max) each node update its "cost" table. Thanks to that it knows best/fastest route between nodes. It is done by sending "test" Beacon over IPv6 to surrounding nodes and measuring time of send/receive Beacon.
* only limitation (possibility to connect node to LAN network - more connected to LAN the better)
* If unit has two radios (2.4GHz and 5 GHz) than automatically faster connection will be used to communicate with next node. The node is NEVER sending message over two radios/frequency at same time.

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

nLos NEAR Line of sight -> If something gets to Fn zone

NLos NON Line of sight -> If something gets to F2 or F1 zone

### Signal

RSL / RSSI

Parameters which matters:
* Tx signal (prediction of range)
* RSL (Receive signal level) : -40dBm : -90dBm (bad quality)
* Signal to Noise Ration - Interference level (noise in communication) : shall be below 100 dBm
  * Higher noise higher transmit power shall be of the Radio
  * -20 - shit, -40 - better, -100 - great

![image](https://user-images.githubusercontent.com/24981564/164215644-342225b3-fed9-4d43-af06-1c3d04e3e8c2.png)

![image](https://user-images.githubusercontent.com/24981564/164215680-69634f5d-4c49-4772-9635-234e236b02ab.png)

Enemies of Signal Quality:
* cable loss (1 meter of coax cable (400) is 1dBi/meter) 
  * 27 dBm - 100mw
  * 24 dBm - 50 mw
  * every 3dB lose is halfling power 
* Noise
* Multipaths (reflection of signal)
* Distance
* Obstruction
* Higher frequency, shorter wave length more weather(rain) interfere (drop of rain is same size as 60Ghz wave length) 

### Automatic Protocol Tunneling (APT) - LAN integration/cable in Rajetan
* 802.3 (Eth standard) - this standard don't like getting same message from different units. That is why u have Gateway/Master election process.
  * Election base process - making one NODE as master (highest MAC address of device become master automatically) rest connected to LAN become Slaves
    * can be done manually by rising APT above 100 (default value) or lowering (below 100). Higher APT become master
    * Master become Ingress service (master of APT Group)
    * if u connect spontaneously extra NODE to LAN will not change MASTER unless u reboot devices or select in settings "Automatic election"
    * Re-election process takes in default settings 45 seconds (app is down for 45 seconds)
      * in keepalive section can be reduced below 1 second
      * 45 is default for StP protocol ( Spanning Tree Protocol - which prevent loops)
  * LAN connected Nodes will communicate ONLY via LAN (no matter of the measured costs)
  * Data from Wireless NODES will go thought Master NODE of wire network. Master become Gateway between Wireless and Wire network. Master taking care of capsulation and encapsulation of data.

### Troubleshooting, installation
Types of connection Rajetan supports:
* Peer to Peer (Node to Node)
* Device connection (Node to device/PC) - aprox 30meters - depends on antenna in device

Recommendation:
* 2.4 GHz as connection Node - Device
* 5 GHz as Node - Node

**Warning: The radio will not detect not-connected antenna. Specific radio has to be switched off in software in case of antenna damage or lack of antenna. Otherwise the radio card will burn out.**

**What Rajetan needs to connect:**
* Network name
* Subnet
* Channel number (channel broadbands can be different 20/40/80/etc)
* Network key (shared key between Nodes), Access key is for logging to administer panel (cryptoofficer, admin, viewer)

### Hands On
![image](https://user-images.githubusercontent.com/24981564/164408043-aacde680-1403-4bf1-894e-0b308f1a114b.png)
![image](https://user-images.githubusercontent.com/24981564/164406366-961aa00c-d74c-4bc5-a17e-0708e16e12fb.png)
![image](https://user-images.githubusercontent.com/24981564/164409038-aa5b6ec7-104c-4d3a-a04d-08d53365fb83.png)
![image](https://user-images.githubusercontent.com/24981564/164409373-958225aa-79c9-45c6-acb1-64db5a9a6ab6.png)
![image](https://user-images.githubusercontent.com/24981564/164410563-e649570e-684f-4cfb-837a-ba72f651e86e.png)
![image](https://user-images.githubusercontent.com/24981564/164418027-4b7de567-475f-447e-9cdf-1299e12308a1.png)
<br>
* Multicast data - Same data being received by many nodes eg. video. More cameras, higher Mpbs. (10 cameras = 39Mbps). Healthy balance: 54 Mbps If u get camera view freeze, frames drops, etc. Check this settings.
<br>

**Access Point Enablement**

<br>

* If you want to enable clients connect to Node, change following setting. Best idea is to set it on 5 Ghz and keep 2.4 for Node-Node.

* If anyone is connected to that Node you can see green buddy on network topology and in tab clients.

![image](https://user-images.githubusercontent.com/24981564/164427418-8d13c2ad-3418-479c-88a0-adb1d1b67214.png)
![image](https://user-images.githubusercontent.com/24981564/164428239-e1855537-2143-4720-bf69-851238e75888.png)

**APT Election**

![image](https://user-images.githubusercontent.com/24981564/164429421-2e2d671f-72b3-412e-a283-cfaa493e1fa1.png)

**VLAN's**

Why do we use VLANs

* Priorisation
* Segregation (security) - different management level between application
* Convenience (dont view all devices at one time connected to single VLAN)

![image](https://user-images.githubusercontent.com/24981564/164444606-7da993ab-a930-4e80-b1c0-480ae34f6cba.png)
![image](https://user-images.githubusercontent.com/24981564/164445623-08bddc4c-d6cc-406a-8fde-fb9fd9c7b20d.png)

* Before hitting SAVE make sure that your PC is operation on same VLAN as settings or keep selected setting "accept unselected VLANS"

**Setting up Management VLAN**

![image](https://user-images.githubusercontent.com/24981564/164446622-2c137e82-267c-4c0d-a5d4-c37f3d7970a7.png)

* than configure eth settings for VLAN

![image](https://user-images.githubusercontent.com/24981564/164446866-662f6405-2179-463d-aee1-c075dee4c1a2.png)

**Alarms/Warnings handling**

![image](https://user-images.githubusercontent.com/24981564/164447680-7f21be1f-6b96-4779-a94a-7b6a270b4fea.png)
![image](https://user-images.githubusercontent.com/24981564/164448256-9bf5a84d-a590-4106-b54a-a3695cc5cc19.png)


