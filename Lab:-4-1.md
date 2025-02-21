#### Assigning IP helper addresses
Enter the `CLI` for a MLS
In `(config)` mode type `interface vlan {VLAN-ID}`
Then type `ip helper-address {IPaddr-DHCP-Server}`
Type `exit`
Repeat steps 2 to 4 for the rest of the VLANs

#### DNS Setup
Click `Services` Tab
Select `DNS`
`Name` is the DNS record you want to set.
Then set the DNS type, for our case, type A is what we used