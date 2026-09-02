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

### Task 13: Create your network, subnet, and router
<img width="705" height="621" alt="image" src="https://github.com/user-attachments/assets/4fa86243-5319-41bf-b372-56d9e839e3c2" />

- Network created

<img width="709" height="427" alt="image" src="https://github.com/user-attachments/assets/8dae1ec7-cd02-4818-b44c-c7e42775a143" />

- Subnet created

<img width="671" height="339" alt="image" src="https://github.com/user-attachments/assets/226c16cc-6e7c-423c-8a7d-48b2b30aeab7" />

- router created

<img width="812" height="45" alt="image" src="https://github.com/user-attachments/assets/51679d41-a89e-47d8-9091-4f38866a52e6" />

- Router now connects subnet to the public gateway

### Task 14: Launch the VM

<img width="1246" height="914" alt="image" src="https://github.com/user-attachments/assets/cc94c055-8e81-4d78-967e-a71dae255edb" />

### Task 15: Verify the instance came up
<img width="872" height="341" alt="image" src="https://github.com/user-attachments/assets/c117ed2e-2b64-49f8-8e0a-5d75f1666bd8" />

<img width="796" height="809" alt="image" src="https://github.com/user-attachments/assets/99b52149-30ec-4f40-b757-55d54b110edd" />

### Task 16: Allocate and associate a floating IP
<img width="711" height="355" alt="image" src="https://github.com/user-attachments/assets/dcaacdc7-0dad-4c6f-a162-ae145b2cc6e8" />

### Task 17: Log in to your CLI-created VM
<img width="684" height="600" alt="image" src="https://github.com/user-attachments/assets/18f0755a-5d75-4ab3-beac-7ed10b15c15b" />

## Part 7 – The OpenStack SDK: Querying Your Environment in
Python

### Task 18: Create a working directory
<img width="290" height="50" alt="image" src="https://github.com/user-attachments/assets/c3f3ca54-f4e9-4d5e-9802-7dd4054f0eb5" />

### Task 19: Download a clouds.yaml file
<img width="1090" height="82" alt="image" src="https://github.com/user-attachments/assets/641022e6-95e2-4017-b040-7818a91d1660" />

<img width="875" height="85" alt="image" src="https://github.com/user-attachments/assets/0b007f1c-7f49-44bc-9f5c-13a61e603531" />

### Task 20: Write a first connection script
<img width="802" height="236" alt="image" src="https://github.com/user-attachments/assets/51fbbb4a-d9e5-4992-933f-f55a6c3ddbd6" />

<img width="536" height="102" alt="image" src="https://github.com/user-attachments/assets/d0bb11d9-dfc6-4d9f-86c7-e9e7ee1431fa" />

- Created instances displayed

### Task 21: Search for one specific server by name

<img width="655" height="282" alt="image" src="https://github.com/user-attachments/assets/c362e3b6-967e-469d-959a-4a9d5978e18a" />

<img width="780" height="289" alt="image" src="https://github.com/user-attachments/assets/8f0837bc-0c5d-43d2-9f25-96a8bfd175f2" />

### Task 22: Find your server and read its addresses
<img width="582" height="276" alt="image" src="https://github.com/user-attachments/assets/e7746d8f-afb1-4b9b-a68b-1bebff0d88d9" />


<img width="784" height="78" alt="image" src="https://github.com/user-attachments/assets/29a3c346-f5c7-43eb-ad6e-b5b429fab9a5" />

## Clean up

### Task 23: Delete the CLI-created resources, in dependency order

<img width="663" height="71" alt="image" src="https://github.com/user-attachments/assets/f6d32390-adde-40ec-873c-2ed2b1c01a3a" />

### Task 24: Delete the dashboard-created resources


**Either from CLI:**

- openstack server delete smitht8-vm
- openstack floating ip delete 103.250.243.2
- openstack volume delete smitht8-vol

**Or Dashboard**
<img width="641" height="88" alt="image" src="https://github.com/user-attachments/assets/9ad7d01f-4450-40bf-8795-6fcb9f4510c4" />

