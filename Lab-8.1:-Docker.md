## Part 1 – Working with Docker

### Task 1: Confirm Docker is installed, and stop needing sudo for it
<img width="822" height="439" alt="image" src="https://github.com/user-attachments/assets/985a9ed6-b2db-4e38-a40a-5d6e7ac6740b" />

- Updated and installed docker

<img width="604" height="775" alt="image" src="https://github.com/user-attachments/assets/63044c2d-784f-4bb8-81ef-756602395889" />

- Added myself to the docker group (wont need sudo for the rest of the lab)

### Task 2: Run your first container
<img width="606" height="92" alt="image" src="https://github.com/user-attachments/assets/096b8bb1-47a7-4ff1-aad9-3c19d563bbc1" />

- new container named after you, based on the ubuntu base image, running
/bin/bash as its main process. -i and -t together give you an interactive terminal attached to it

<img width="810" height="232" alt="image" src="https://github.com/user-attachments/assets/058cdb8e-8b05-4c0f-8443-551e03cf9a82" />

- Installed iproute

### Task 3: Compare the container’s view of the system with the host’s

<img width="721" height="157" alt="image" src="https://github.com/user-attachments/assets/40a755a2-eede-484b-910b-2d7000af8d27" />

- Comparing the photos above and below. The container ony has 2 processes running while the host vm has many

<img width="641" height="335" alt="image" src="https://github.com/user-attachments/assets/fe79ba8e-6edf-47f6-a009-9098df462e79" />

<img width="635" height="205" alt="image" src="https://github.com/user-attachments/assets/b193b69e-a718-4fa9-b9ba-c37677edd5a3" />

- Container IP (Above) and vm IP (below)

<img width="659" height="388" alt="image" src="https://github.com/user-attachments/assets/8656b8ba-d33a-41f8-89c1-bb5bea9e4ce9" />


### Task 4: Exit, then inspect the stopped container
<img width="742" height="56" alt="image" src="https://github.com/user-attachments/assets/4b6ff4a1-c81e-4cdd-8b9f-99abc11dbc72" />


### Task 5: Look inside the container’s metadata
<img width="757" height="122" alt="image" src="https://github.com/user-attachments/assets/ed5a1368-6ee8-40e5-9b4a-e67b3903e7a4" />

- Shows before and after starting up the container

### Task 6: Restart and reattach
<img width="780" height="110" alt="image" src="https://github.com/user-attachments/assets/2c41d81a-777c-4220-be3b-b0e818f7604a" />

## Part 2 – Building an Image

### Task 7: Create a build context
<img width="381" height="48" alt="image" src="https://github.com/user-attachments/assets/7c7e9ba7-7fc5-4c70-9ed0-2edf56a5959c" />

### Task 8: Start a Dockerfile
<img width="570" height="96" alt="image" src="https://github.com/user-attachments/assets/4db834d7-72f0-42b5-ae2e-e9e5b658eea3" />

### Task 9: Install and configure Apache
<img width="651" height="208" alt="image" src="https://github.com/user-attachments/assets/657f6b7e-d358-48fb-b79a-3d9af80ae0c3" />

### Task 10: Copy in your web page
<img width="765" height="46" alt="image" src="https://github.com/user-attachments/assets/87c3cf2a-819e-4c4b-af99-e347678a3bd6" />

- First create simple web page

<img width="726" height="240" alt="image" src="https://github.com/user-attachments/assets/72814d3c-5132-4bf4-93fb-ef77f1a61034" />

- Then add reference to Dockerfile

### Task 11: Expose the port and set the startup command
<img width="595" height="292" alt="image" src="https://github.com/user-attachments/assets/25c00e32-9467-4fdb-971a-e539c7726dde" />

### Task 12: Build the image
<img width="780" height="453" alt="image" src="https://github.com/user-attachments/assets/0bcd963e-e1ad-402f-a25d-ebe63dfda62c" />

## Part 3 – Run a Container From Your Image

### Task 13: Run it, detached, with a published port
<img width="663" height="38" alt="image" src="https://github.com/user-attachments/assets/a7a180a4-307c-4d8a-bc1d-f4fa3489515d" />

- -d runs the container detached, in the background, with no terminal attached, which is the normal way to run a long-lived service . -p 8080:80 publishes the container’s port 80 on host port 8080.

### Task 14: Open the port in your OpenStack security group

- Had issues with my Dockerfile and the image was crashing, had to fix them, then 
- docker build -t smitht8/lab8
- docker rm smitht8-lab8
- docker run --name smitht8-lab8 -d -p 8080:80 smitht8/lab8
<img width="771" height="60" alt="image" src="https://github.com/user-attachments/assets/84d0d6b9-0141-4422-bdfa-a6faa184aa98" />

### Task 15: Verify it in a browser
<img width="671" height="692" alt="image" src="https://github.com/user-attachments/assets/00e93d36-5c9d-4050-9c36-7ea5ea8394bc" />

<img width="371" height="35" alt="image" src="https://github.com/user-attachments/assets/a8e09f69-c974-4800-a3f3-a069ac234e55" />

## Part 4 – Multiple Containers with Docker Compose

### Task 16: Confirm Compose is available
<img width="592" height="290" alt="image" src="https://github.com/user-attachments/assets/786961de-c8e0-4c4a-a927-c0acb6c5ac66" />
<img width="382" height="37" alt="image" src="https://github.com/user-attachments/assets/44549cf4-0f52-4458-8f07-4f0f8103ff5e" />

### Task 18: Write the backend service
<img width="637" height="168" alt="image" src="https://github.com/user-attachments/assets/9b094eb7-a01b-40a0-a574-78d6cc387c28" />

<img width="633" height="137" alt="image" src="https://github.com/user-attachments/assets/acd043c3-4faf-436c-b5a9-76b0629d860c" />

### Task 19: Write the proxy service
<img width="608" height="185" alt="image" src="https://github.com/user-attachments/assets/992c6834-e7eb-49f5-858e-15000cf041a1" />

### Task 20: Write docker-compose.yml
<img width="612" height="227" alt="image" src="https://github.com/user-attachments/assets/58ba1c05-cf04-4c32-8907-f86e2ee21f4d" />

### Task 21: Bring the example up and down
<img width="635" height="132" alt="image" src="https://github.com/user-attachments/assets/f2a9762e-4caa-49c5-ab15-4b3b33eb196c" />

- Had to stop container using port 8080 first

<img width="903" height="413" alt="image" src="https://github.com/user-attachments/assets/38543f8f-88b1-4a3d-a19f-1bd054452278" />

- After fixing the Dockerfile (quoted fields) I force rebuilt it and it worked

<img width="898" height="592" alt="image" src="https://github.com/user-attachments/assets/9637549d-d8a6-4d41-bd26-e676ad200c48" />

- Logs show success then i took it down

## Part 6 – Clean Up

### Task 23: Remove everything you created
<img width="898" height="592" alt="image" src="https://github.com/user-attachments/assets/a176bdbd-0bdf-4edb-b617-ff415c876d2e" />

### Task 24: Reclaim disk space
<img width="643" height="593" alt="image" src="https://github.com/user-attachments/assets/aec621b8-18b6-4107-979c-3b23917c2cdf" />
