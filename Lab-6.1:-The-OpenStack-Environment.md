# Part 1 – Create and Upload an SSH Key Pair

## Task 1: Generate a key pair
<img width="725" height="330" alt="image" src="https://github.com/user-attachments/assets/53557684-dca2-4534-8b06-5fe54d6ce43f" />

<img width="745" height="321" alt="image" src="https://github.com/user-attachments/assets/ebec7423-5024-49af-8ffd-7ce61952b57e" />

<img width="790" height="129" alt="image" src="https://github.com/user-attachments/assets/e9a0c4fe-fa52-43f2-aef5-42c71fc7db7a" />

pub key: ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC+9mJPbwTl26iEx6o02pYOzEfVSSz143iGqrhujJ2dvWgo4VuokoPM9w5zW13iEUhmYNjmM9wQBNybWGi6pFZvDiLVLdKMSxER9dRAntXGadBSJFOWxcuePDrg3VieymV3WM9Rywmu9p98i6yI6P1bobN7QYys88lAlKMymhlu1Z3Hv6lDofuo901yILG+nH2Z9tPhpbuM28ZkqPBQe/AzikrobdBmJC+arzSE2jTRhW9oI8ADRODtFgG8LRUF5RJ+ugDXeanH/cB4+ECv7gH4+sNtnn1+wdMVtCrYwosUV7u04rVi8mYf3rAt++dZZb97t8vWhcnfwFL76DD4apt07TWh9im8ePeRPs5aUMOICi4uEAD723h8hqCsCJf9sTYQyohdeZeBymWjeilS7ezT6Yjq7JAB38NpIjPkXXk99y+traLlZ357a9pDnlmMNutZ7FbR2+B6vqWvDzVXCKG4VWjia5PBT8sSiI59G2XGuFNt05DDPOpouQaRX3LNU5E= opnet\smitht8@D313-82917 

### Task 2: Import the key pair into OpenStack

<img width="602" height="822" alt="image" src="https://github.com/user-attachments/assets/9608f4f4-d36d-47ef-b44c-4638662a724c" />

# Part 2 – Launch a VM Instance (Dashboard)
### Task 3: Walk through the Launch Instance wizard

- Change region to ns-hlz-la

<img width="895" height="583" alt="image" src="https://github.com/user-attachments/assets/d868f516-6947-41ed-a761-76eeb133b084" />
<img width="896" height="442" alt="image" src="https://github.com/user-attachments/assets/f66abe6c-03d2-4fc9-9793-0a11efd853cb" />
<img width="892" height="265" alt="image" src="https://github.com/user-attachments/assets/ff5b9722-c5a1-40d5-a111-8667b8550257" />
<img width="879" height="403" alt="image" src="https://github.com/user-attachments/assets/300af923-765c-4402-ab4a-e007e5ca1079" />

- Leave network ports unchanged

<img width="895" height="328" alt="image" src="https://github.com/user-attachments/assets/e3505dfc-e584-4cc5-a0a4-d3a8e43f32f2" />
<img width="893" height="338" alt="image" src="https://github.com/user-attachments/assets/06fd34f0-419b-43e4-842a-f9212223856e" />

- Now launch instance leaving remaining sections unchanged

## Part 3 – Associate a Floating IP and Connect

### Task 4: Associate a floating IP
<img width="728" height="378" alt="image" src="https://github.com/user-attachments/assets/704dc454-c5ef-4449-95d9-46080430b28f" />
<img width="723" height="321" alt="image" src="https://github.com/user-attachments/assets/97c10494-92f0-40f8-bb0c-65dc0865e4f5" />

### Task 5: Connect over SSH
<img width="655" height="414" alt="image" src="https://github.com/user-attachments/assets/5790c60c-0d89-4120-a8fd-ecd0e6e03a94" />

## Part 4 – Create, Attach, and Mount a Volume

### Task 6: Create a volume
<img width="729" height="740" alt="image" src="https://github.com/user-attachments/assets/ad0feeb5-1321-49d9-8b3c-c813cac6de54" />

### Task 7: Attach it to your instance
- From instances - Actions
<img width="728" height="240" alt="image" src="https://github.com/user-attachments/assets/791deba9-66c4-46cd-9253-85be5257bb70" />

### Task 8: Initialise and mount the volume, inside the instance
<img width="787" height="366" alt="image" src="https://github.com/user-attachments/assets/d1e47c14-9ca0-4731-8566-7e58547f41a8" />
<img width="533" height="87" alt="image" src="https://github.com/user-attachments/assets/62792356-2532-43c0-9a49-5199dd3901fb" />

- confirm /dev/vdb is visible and has no filesystem
- create an ext4 filesystem on it
- df -h /mnt/data # confirm it is mounted with the expected size

## Part 5 – Setting Up the OpenStack CLI

### Task 9: Create and activate a Python virtual environment

- sudo apt update
- sudo apt install -y python3-virtualenv

<img width="791" height="147" alt="image" src="https://github.com/user-attachments/assets/0a718f4f-6bd3-4016-b4de-1b0b5bb97f32" />

- Shell prompt now prefixed with id720 confirming environment is active

### Task 10: Install the OpenStack client tools

<img width="1076" height="213" alt="image" src="https://github.com/user-attachments/assets/f211c9a6-cccc-417f-bd14-dd5c98a22166" />
<img width="478" height="40" alt="image" src="https://github.com/user-attachments/assets/6339cdbd-a6cb-4702-b42b-fbff06cc6944" />

- version confirms install was successful

### Task 11: Download and source your credentials (RC file)
<img width="1071" height="169" alt="image" src="https://github.com/user-attachments/assets/f17c6438-9d93-4382-b36c-0874d7925c8a" />

<img width="1193" height="68" alt="image" src="https://github.com/user-attachments/assets/2f6ba361-d62a-4cce-b008-3ff90bd507a5" />

<img width="798" height="109" alt="image" src="https://github.com/user-attachments/assets/7f622f24-081e-4c79-8984-9210b7f21f93" />

<img width="813" height="155" alt="image" src="https://github.com/user-attachments/assets/74f66905-ceec-4797-a75d-d4f5c6e74ea1" />

- Reactivate script

## Part 6 – Recreate Your Environment via the CLI

### Task 12: Find a free subnet range
<img width="885" height="181" alt="image" src="https://github.com/user-attachments/assets/b904cea5-5074-4444-a5a3-c7f7031d42f1" />

<img width="943" height="237" alt="image" src="https://github.com/user-attachments/assets/9f335c66-3793-4fd6-84f2-e84a8a738bb7" />

- Have to stop lab here because we only got allocated 3 networks for the class 
## Clean up

**Either from CLI:**

- openstack server delete smitht8-vm
- openstack floating ip delete 103.250.243.2
- openstack volume delete smitht8-vol

**Or Dashboard**
<img width="641" height="88" alt="image" src="https://github.com/user-attachments/assets/9ad7d01f-4450-40bf-8795-6fcb9f4510c4" />

