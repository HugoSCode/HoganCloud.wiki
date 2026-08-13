## Part 1 - Create the backing storage in dom0

### Task 1: Create a logical volume for guest storage
<img width="810" height="auto" alt="image" src="https://github.com/user-attachments/assets/57a736dc-edf1-448c-a63f-074784d0c71e" />
- Created 1gb volume (storagevol)

## Part 2 – Attach the volume to the guest

### Task 2: Add a second disk to the diskspec
<img width="789" height="auto" alt="image" src="https://github.com/user-attachments/assets/11d4627a-d190-483c-8346-43e2b27762ff" />

- Added line: ’/dev/my-vg/storagevol,raw,xvdb,rw’

### Task 3: Restart the guest so it sees the new disk
<img width="794" height="auto" alt="image" src="https://github.com/user-attachments/assets/6096e9f8-d5ea-4b5d-8b69-d431923b67fa" />
<img width="793" height="auto" alt="image" src="https://github.com/user-attachments/assets/abba1f45-dff9-4236-8494-f78c78ef756d" />

- Confirmed guest can now see two disks
- xvda with its partitions and new empty xvdb (no partitions)

## Part 3 - Partition the new volume

### Task 4: Create a partition with fdisk
<img width="797" height="auto" alt="image" src="https://github.com/user-attachments/assets/cdb74baf-2d79-447e-a184-f2ffa6570ae7" />

**Accept all defaults for partition creation**
- partition type p
- partition number 1
- first sector default
- last sector default (Uses the whole disk)

<img width="794" height="auto" alt="image" src="https://github.com/user-attachments/assets/14f025d5-d04a-4af3-9c15-08870cd20ec5" />

- Confirmation of partition creation

<img width="790" height="auto" alt="image" src="https://github.com/user-attachments/assets/d4a8497c-51b9-42c5-9148-ad2121290180" />

- Write the table to disk. WILL NOT TAKE EFFECT UNTIL YOU WRITE TO  DISK
<img width="796" height="auto" alt="image" src="https://github.com/user-attachments/assets/49053972-43e9-4017-ad9d-7e05256eeaed" />


## Part 4 – Create a filesystem

### Task 5: Format the partition as ext4
<img width="791" height="auto" alt="image" src="https://github.com/user-attachments/assets/1a16c812-6f9f-4804-95b6-913450fc7f03" />

## Part 5 – Mount and use the volume

### Task 6: Mount the filesystem
<img width="502" height="auto" alt="image" src="https://github.com/user-attachments/assets/76f2e7f9-ce56-41f8-b57b-02b445c9b425" />

- Mount point 

<img width="791" height="auto" alt="image" src="https://github.com/user-attachments/assets/43729624-3570-43d6-bc33-56639d96ba67" />

- attach the filesystem there and confirm its been mounted

<img width="791" height="auto" alt="image" src="https://github.com/user-attachments/assets/6d00080b-5747-4962-b888-1479516af4b1" />

- Created file and tested that it works

<img width="797" height="auto" alt="image" src="https://github.com/user-attachments/assets/aeeacd79-724b-4150-80fc-6c81a0e65609" />

<img width="789" height="auto" alt="image" src="https://github.com/user-attachments/assets/a5b117af-1b96-4b13-b572-172be3503fe9" />

## Part 6 — Moving the volume to another guest

### Task 8: Hand the volume off, cleanly
<img width="535" height="auto" alt="image" src="https://github.com/user-attachments/assets/341cac8a-5968-47db-9952-8d269898a99b" />

<img width="797" height="auto" alt="image" src="https://github.com/user-attachments/assets/f12a5a87-10bb-47db-b174-70bf4609d175" />

<img width="788" height="auto" alt="image" src="https://github.com/user-attachments/assets/b9bd827b-f23d-4da1-83e8-8aa1407756fe" />

- Added second disk to clone2 config file

<img width="793" height="auto" alt="image" src="https://github.com/user-attachments/assets/05d46329-4136-4416-854d-08f2b995a2f5" />


<img width="787" height="auto" alt="image" src="https://github.com/user-attachments/assets/02ccb497-0670-4500-844c-26f094910cd4" />

- Run : `sudo mkdir /mnt/storage` Before mounting
- Clone2 can access the shared file through the mount




