## Part 1 - Remove bridged networking from dom0

### Task 1: Switch dom0’s Netplan from a bridge back to a plain interface

<img width="913" height="250" alt="image" src="https://github.com/user-attachments/assets/c857c36c-a045-4005-9f99-e6a905214fcf" />

run:
```sudo netplan apply```

## Part 2 - Turn dom0 into a router

### Task 2: Enable IP forwarding persistently
<img width="917" height="416" alt="image" src="https://github.com/user-attachments/assets/ed4fef91-9c80-4130-bd02-3517a98fee70" />
- Uncomment this line

Run:
`sudo sysctl -p /etc/sysctl.conf`

Then `cat /proc/sys/net/ipv4/ip_forward`
Shold print 1

## Part 3 - Set up NAT with iptables

### Task 3: Add the masquerade rule
RUN: 
`sudo iptables -t nat -A POSTROUTING -o 10.118.0.1 -j MASQUERADE`

`sudo iptables -t nat -L POSTROUTING -v # confirm the rule is present`

iptables rules are lost at shutdown. Persist them:
`sudo apt install -y iptables-persistent`

`sudo netfilter-persistent save`

## Part 4 - Point the guest at NAT

### Create a simplified NAT script at /etc/xen/scripts/nat-vif-test
<img width="915" height="598" alt="image" src="https://github.com/user-attachments/assets/32ff66dc-6699-4f99-abe5-a4959a6e7014" />

### Task 5: Update the guest’s vif line
Run: 
`sudo xl shutdown clone1`

`sudo nano /etc/xen/clone1.cfg`
<img width="896" height="248" alt="image" src="https://github.com/user-attachments/assets/e6bcd010-3f72-48bd-983c-02ca3eff9068" />

- Start the guest and attach to its console:
`sudo xl create -c /etc/xen/clone1.cfg`

## Part 5 - Configure static networking inside the guest

### Task 6: Set a static address in the guest
- On the guest console, edit its Netplan file. Set a static address in the guest.

## Part 6 - Verify and test

### Task 7: Prove the path works, layer by layer
- From inside the guest (sudo xl console clone1)
Run: 

`ping -c3 192.168.5.1` # (a) can the guest reach dom0, its gateway?

`ping -c3 8.8.8.8`# (b) can it reach the internet by IP? (tests NAT)

`ping -c3 google.com` # (c) does name resolution work? (tests DNS)

## Part 7 – Restore bridged networking

### Task 8: Revert the changes

- 1. dom0 Netplan: re-enable the xenbr0 bridge stanza and comment out the plaininterface
DHCP block, then sudo netplan apply.
- 2. Guest config: restore the default vif (remove the custom NAT script line):
vif = [ ’’ ] # or your original bridged vif line
- 3. Guest Netplan: switch eth0 back to dhcp4: true and netplan apply.
- 4. NAT rule: remove or flush the NAT rule so it does not interfere:

`sudo iptables -t nat -F POSTROUTING`

`sudo netfilter-persistent save` # persist the now-empty NAT table

- 5. You may leave net.ipv4.ip forward=1 in place; it is harmless with no NAT rule, and
useful if you revisit routing.
Confirm a guest boots, gets a DHCP address on the bridge, and reaches the internet as before.
