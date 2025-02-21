#### Commands 
Creating a server pool is easy to do so place a server down and go to the services tab of the server, in there should be an option for DHCP this is where you will configure everything.

***

![image](https://github.com/user-attachments/assets/37ef54cc-4bee-450d-a259-187e475c362a)

It will look something like this. Fill in everything as needed. Max users should be as close to your maximum hosts as possible. For simplicity's sake you can have your start address be something like 20,50 or 100.

`ip helper-address 192.168.1.1` This tells your router/switch where your DHCP server is allowing requesting systems DHCP to find it. Before this command is run you **have** to be in the VLAN configuration menu the command to do so is `interface vlan xxx`.

