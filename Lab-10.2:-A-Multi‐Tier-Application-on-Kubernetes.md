# Part 1 – Provision Your AWS Node
<img width="646" height="118" alt="image" src="https://github.com/user-attachments/assets/ed628b43-1ef0-42f5-b7ad-a42bfeb559f7" />

<img width="717" height="384" alt="image" src="https://github.com/user-attachments/assets/b63b7d05-616f-4a5c-ae3c-d5810f023606" />

### Terraform config

<img width="559" height="290" alt="image" src="https://github.com/user-attachments/assets/ce8a85d1-c1fd-4d9d-85c7-9ba7b189c52c" />

<img width="668" height="869" alt="image" src="https://github.com/user-attachments/assets/e45aec7b-829a-4dfa-91bc-6a1a75066ab1" />

### Then Apply and connect 
- Terraform init
- terraform apply
- ssh -i k8s-app-key ubuntu@<node_public_ip>

<img width="744" height="343" alt="image" src="https://github.com/user-attachments/assets/5bf55666-a879-4e6d-9437-8272dc6bcf98" />

- node_private_ip = "172.31.34.220"
- node_public_ip = "100.30.215.243"

# Part 2 - Install Docker and MicroK8s

<img width="543" height="199" alt="image" src="https://github.com/user-attachments/assets/8c2e4814-d924-4692-bbdf-8b3e398b9465" />

- Creates a Linux group named docker.

The group is used to control which users can access the Docker daemon (Don't nee to use sudo before docker commands).

<img width="748" height="460" alt="image" src="https://github.com/user-attachments/assets/afe30d78-feb5-45ee-8df8-00d8e56ad8e6" />

- Allows current user to run MicroK8s commands without sudo and to access and manage Kubernetes configuration files without permission errors.

<img width="725" height="132" alt="image" src="https://github.com/user-attachments/assets/d6c162b4-67fe-41ac-89f0-c062995c64bb" />

# Part 3 – Build the Application

### Structure

<img width="221" height="214" alt="image" src="https://github.com/user-attachments/assets/865c39a2-98dc-4e72-973c-de0d2d4e4e66" />

### k8s-app/

<img width="729" height="430" alt="image" src="https://github.com/user-attachments/assets/4049ccff-19ce-4f05-89d2-4d390a73243e" />

<img width="541" height="484" alt="image" src="https://github.com/user-attachments/assets/4aac1225-0e44-46f9-b329-94052650cdb3" />

<img width="474" height="112" alt="image" src="https://github.com/user-attachments/assets/ec1e80fa-855b-48c8-842a-097db3743698" />

### k8s-app/templates

<img width="734" height="344" alt="image" src="https://github.com/user-attachments/assets/557be11b-4f75-44d5-80c7-4f2148064e54" />

### k8s-app/deployments

<img width="717" height="295" alt="image" src="https://github.com/user-attachments/assets/36c6d72f-dd85-447e-abeb-aa4d290ede75" />

<img width="560" height="89" alt="image" src="https://github.com/user-attachments/assets/9d37b654-ce7f-48d2-bf39-244e781caf88" />

<img width="609" height="272" alt="image" src="https://github.com/user-attachments/assets/cb4e8160-81be-4b12-a593-c53c79fcfd9f" />

# Part 4 – Build and Publish the Images

<img width="728" height="491" alt="image" src="https://github.com/user-attachments/assets/3d0f42ca-d2da-4779-9710-077f586ecfb6" />

<img width="733" height="580" alt="image" src="https://github.com/user-attachments/assets/4e217967-1663-4b56-bf3c-36e8fad2f16e" />

### Push images to MicroK8s registry

<img width="682" height="437" alt="image" src="https://github.com/user-attachments/assets/2ec06ef9-d37d-485c-96ff-bdfb20924c15" />

-Confirmed registry received images
<img width="697" height="60" alt="image" src="https://github.com/user-attachments/assets/8eb06b6a-9976-48e2-8371-4a9bf287f332" />

# Part 5 – Define the Kubernetes Resources

### ~/k8s-app/manifests

<img width="581" height="31" alt="image" src="https://github.com/user-attachments/assets/1eeb6f8b-ba31-4986-9b08-8d8917e87229" />

<img width="530" height="130" alt="image" src="https://github.com/user-attachments/assets/7a31bb7c-2fa5-45a3-a086-672bedd07cd5" />

<img width="698" height="413" alt="image" src="https://github.com/user-attachments/assets/887be8ae-9442-4a45-a92f-cd2afac884e4" />

<img width="696" height="576" alt="image" src="https://github.com/user-attachments/assets/0ca888a8-7fd7-4d4a-8745-6895bb244536" />

<img width="706" height="539" alt="image" src="https://github.com/user-attachments/assets/512c6947-69d6-41a1-8aba-747bad92b87b" />

# Part 6 – Deploy and Verify

<img width="693" height="161" alt="image" src="https://github.com/user-attachments/assets/386a8d1d-8436-4477-ad3e-c4ca04627833" />

<img width="538" height="98" alt="image" src="https://github.com/user-attachments/assets/a2fa39a8-6c65-4b0f-8312-64ce598f3b85" />

<img width="700" height="240" alt="image" src="https://github.com/user-attachments/assets/14878846-8ccb-458c-b366-7b5634dea885" />

### Confirm the Secret arrived, both ways

<img width="725" height="377" alt="image" src="https://github.com/user-attachments/assets/95b61081-cb1d-4f7a-ae17-09bbe9aab6ca" />

### Access the app

<img width="590" height="537" alt="image" src="https://github.com/user-attachments/assets/5f8b3c99-a0f9-4d84-8242-11b31a1339ea" />

# Clean Up
<img width="722" height="384" alt="image" src="https://github.com/user-attachments/assets/0d6add0f-39fa-4a8a-b30c-8c7df5bcf187" />

**Destroy the AWS node**

- Back on Catalyst Ubuntu VM now 

<img width="1097" height="288" alt="image" src="https://github.com/user-attachments/assets/26e7a436-9a9d-40e1-8a8f-b08274bbfc71" />

<img width="509" height="36" alt="image" src="https://github.com/user-attachments/assets/372c0e7b-df4f-4487-8d1d-fc207cd67d44" />
