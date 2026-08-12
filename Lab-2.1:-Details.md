Lab 2 VM location: /dev/ubuntu-vg/lab2_1_vol

lab2 VM user: hoganlab2

lab2 VM PW: hoganLab2

^^^ These details applies to any clones too

# Part 1: Create a disk partition & Create a guest in domU

## 1.1 Provide the disk

### Task 1: Create a logical volume for the guest
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/e2ff0240-9a23-426c-acc7-0c9b07ff685b" />

## 1.2 Fetch an installer kernel

### Task 2: Get the Ubuntu installer kernel and initrd
<img width="945" height="auto" alt="image" src="https://github.com/user-attachments/assets/c171dda4-d2ff-4c5c-a6f9-0efb29d5e47c" />

<img width="1505" height="auto" alt="image" src="https://github.com/user-attachments/assets/dd3d458b-87d2-4076-b80d-9b72db07d360" />

- the Ubuntu 18.04 (bionic) netboot Xen kernel + initrd live under this path:

<img width="1710" height="auto" alt="image" src="https://github.com/user-attachments/assets/41ad46b9-13e0-4b35-8690-9538b86fac74" />

<img width="1105" height="auto" alt="image" src="https://github.com/user-attachments/assets/58dbe762-9e28-4db5-a070-9cef92a1822d" />

- A brand-new, empty disk cannot boot anything, so we borrow a kernel and
initial ramdisk from the Ubuntu installer and let dom0 boot the guest from them

## 1.3 Write the installer configuration file

### Task 3: Create /etc/xen/lab1 2-install.cfg

- sudo nano /etc/xen/lab2_1vm.cfg 

<img width="1716" height="auto" alt="image" src="https://github.com/user-attachments/assets/a054a5fd-52b8-485a-a375-2a8e32963502" />

## 1.4 Install the operating system

### Task 4: Run the installer as a guest domain

- run : sudo xl create -c /etc/xen/lab2_1vm.cfg

- Let it use the entire xvda disk — this is the guest’s own 10GB volume, not dom0’s
disk.
- Create a user you will remember (e.g. student); install the OpenSSH server when
offered.
- When it warns there is no bootloader target or asks about GRUB, install GRUB to
/dev/xvda as normal — you will rely on pygrub to read it afterwards.

- When the installer finishes and asks to reboot, let the domain shut down, then confirm it is
gone:
<img width="1213" height="auto" alt="image" src="https://github.com/user-attachments/assets/a06e347e-c891-46b3-9cd2-f9abc336d744" />
- NOTE: If the domain lingers or reboots back into the installer, run: sudo xl destroy lab2 1vm

## 1.5 Switch to pygrub and boot the finished guest

### Task 5: Write the real configuration file
- run: sudo nano /etc/xen/lab2_1vm.cfg

<img width="1329" height="auto" alt="image" src="https://github.com/user-attachments/assets/30d239aa-71e8-42b8-8ff7-029ddf9dc2cf" />

### Task 6: Start it and log in
- run: sudo xl create -c /etc/xen/lab2_1.cfg
<img width="824" height="72" alt="image" src="https://github.com/user-attachments/assets/9956839a-e9bb-4c19-87b4-0b80906f4391" />

<img width="823" height="640" alt="image" src="https://github.com/user-attachments/assets/5a51bf32-9721-402e-b976-bbbf60ebadf3" />

**Confirmed its a healthy virtual domain:**
- type=xen
- disk is xvda
- no emulated hardware
- networking works via xenbr0 bridge

## Part 2 — Finalise the base image

### Task 7: Update, then cleanly shut down the base guest
<img width="824" height="313" alt="image" src="https://github.com/user-attachments/assets/2718d0d6-4d3a-464a-a5f0-4023ffd10f5c" />

- Applied all pending updates

<img width="818" height="178" alt="image" src="https://github.com/user-attachments/assets/02a653a0-d3cc-43de-872e-633cd937daec" />

- Shutdown guest and confirm its gone

## Part 3 — Create copy-on-write clone volumes

### Task 8: Snapshot the base volume twice
<img width="430" height="32" alt="image" src="https://github.com/user-attachments/assets/c1f81116-c201-4945-bd23-c45d9034d6ea" />

<img width="821" height="31" alt="image" src="https://github.com/user-attachments/assets/33062c58-5d36-48c9-839f-6fccedf4fd00" />

<img width="825" height="339" alt="image" src="https://github.com/user-attachments/assets/abebedd1-137f-46b9-a2a9-49793a8ba74c" />

- Clones created

## Part 4 — Create and launch two new guests

### Task 9: Write per-clone configuration files
<img width="661" height="71" alt="image" src="https://github.com/user-attachments/assets/23b03154-ef4b-4571-b1d6-0d2219c2ddfa" />
<img width="819" height="238" alt="image" src="https://github.com/user-attachments/assets/d2ad8935-8db7-4ed4-b539-58b2cc2a521e" />

- 1. Name — give a unique name, e.g. name = "clone1". Two running domains cannot
share a name.
- 2. Memory — set memory = 512 so the clones are light on the host’s RAM.
- 3. Disk — point the disk entry at the clone volume, e.g.
’phy:/dev/<vg>/clone1,xvda,w’.
- 4. MAC address — in the vif line, set a unique MAC using the Xen prefix, e.g.
mac=00:16:3e:00:00:01 for clone1 and ...:02 for clone2.

## Task 10: Launch the clones
<img width="677" height="163" alt="image" src="https://github.com/user-attachments/assets/fbb1ee63-d83c-4b67-ad1c-1bfc8440697d" />

## Part 5 — The identity problem, and how to fix it

### Task 11: Individualize each clone
<img width="688" height="124" alt="image" src="https://github.com/user-attachments/assets/e701517e-a8f9-4fa5-8b26-654bab016105" />

- Set hostname and regenerated a unique machine id
<img width="818" height="233" alt="image" src="https://github.com/user-attachments/assets/cd3b651a-4927-4ea4-9145-02146a4af2f4" />

- Regenerated unique SSH host keys

<img width="671" height="393" alt="image" src="https://github.com/user-attachments/assets/f6db24ec-28dd-4b06-9f8e-0658e4ddae88" />

## Part 6 — Automate it

### Task 12: Write a clone-and-launch script
<img width="1888" height="242" alt="image" src="https://github.com/user-attachments/assets/76758b8e-c68c-4fd4-acbb-d490f4354ff2" />

<img width="919" height="220" alt="image" src="https://github.com/user-attachments/assets/c4013984-317f-4eec-ab1b-69c70e43ff14" />

- Automated creation of a clone 

