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
