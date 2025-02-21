`interface range FastEthernet 0/x-y` (let's you configure multiple ports at one time)

`switchport access vlan x` (defines the vlan for all ports in the range)

`ip routing` (turns on routing on multilayer switches)

`interface vlan xxx` (brings you into vlan interface config mode)

`ip address 10.25.100.1 255.255.255.0` (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)

#### Assigning IP helper addresses
Enter the `CLI` for a MLS
In `(config)` mode type `interface vlan {VLAN-ID}`
Then type `ip helper-address {IPaddr-DHCP-Server}`
Type `exit`
Do this for all applicable VLANS