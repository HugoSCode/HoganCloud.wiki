## Part 1 – Set Up Your AWS and Terraform Environment

<img width="412" height="134" alt="image" src="https://github.com/user-attachments/assets/4dbbbfe9-ad7d-4e61-b0fb-31d46fb9504c" />

## Part 2 – Provision a Three-Node Cluster with Terraform
<img width="640" height="438" alt="image" src="https://github.com/user-attachments/assets/09208f1c-008b-4825-b86a-de3afa1739a5" />

- Create project directory and generate and register SSH key pair

### Configure AWS provider (provider.tf)
<img width="572" height="251" alt="image" src="https://github.com/user-attachments/assets/5233b15c-703c-4a72-88eb-190035fb904b" />

### Task 6: Look up a current Ubuntu AMI and your default network, instead of
hardcoding IDs

### Task 7: Import your key pair and create a security group

<img width="629" height="596" alt="image" src="https://github.com/user-attachments/assets/7eac0030-cf23-4f9b-81e6-e23e2c9917c7" />

### Task 8: Define the three instances
<img width="636" height="375" alt="image" src="https://github.com/user-attachments/assets/ff3ddcb1-cedb-4cfe-8eb5-67889e8d4675" />

### Apply
<img width="636" height="384" alt="image" src="https://github.com/user-attachments/assets/2675121b-44e6-4340-b9df-3bfb4a9cc00d" />

<img width="627" height="659" alt="image" src="https://github.com/user-attachments/assets/da042b66-f401-44f3-8756-ee1eaefe7342" />

### IPs 
- manager_private_ip = "172.31.45.237"
- manager_public_ip = "13.216.245.28"
- worker_public_ips = [
  "54.165.60.20",
  "98.82.175.183",
]
<img width="614" height="342" alt="image" src="https://github.com/user-attachments/assets/bef4ecbe-786e-4354-ba9f-102a010e400e" />

## Part 3 – Install Docker on Every Node
- Manager
<img width="643" height="243" alt="image" src="https://github.com/user-attachments/assets/acca1da3-a89b-49a3-b41d-7d48868cea9d" />

<img width="589" height="836" alt="image" src="https://github.com/user-attachments/assets/8efb8561-6396-46ed-ad12-f4c76b6b2ad8" />

- Worker 1
<img width="628" height="341" alt="image" src="https://github.com/user-attachments/assets/9b763f8d-d8b2-40e3-bfa2-62d1e56cc046" />

- Worker 2
<img width="555" height="38" alt="image" src="https://github.com/user-attachments/assets/f17aced5-2801-4f1b-9610-9fbc3321be36" />


## Part 4 – Initialise the Swarm

### On the manager: initialise
<img width="630" height="146" alt="image" src="https://github.com/user-attachments/assets/e4365255-57fb-4a1a-9afe-a0acf1ab4f7c" />

- Use manager private IP

### On each worker: join

<img width="638" height="45" alt="image" src="https://github.com/user-attachments/assets/22a5e06c-e68b-4dce-8137-e963f9edf62b" />

<img width="637" height="51" alt="image" src="https://github.com/user-attachments/assets/d2bb6e2a-2a1e-411a-ba07-9c68a4b68e62" />

### On the manager: verify
<img width="628" height="271" alt="image" src="https://github.com/user-attachments/assets/1a8403d3-2be3-45a5-80fd-0d702aa2f820" />

## Part 5 – Secrets and the Stack File

### Create the secret
<img width="623" height="81" alt="image" src="https://github.com/user-attachments/assets/5bcf669e-f36a-4d47-84d2-0a2fff414f56" />

### Write the stack file

<img width="586" height="494" alt="image" src="https://github.com/user-attachments/assets/f7859a6f-5f9e-49d6-a5f3-784718ebc463" />

<img width="623" height="197" alt="image" src="https://github.com/user-attachments/assets/9cf8a346-f01a-4be3-8132-9e2e27186710" />

### Copy the application to the manager
<img width="634" height="157" alt="image" src="https://github.com/user-attachments/assets/1f25eaac-a09b-4fb2-8752-cf49c30bb3f4" />

### Build the application images on the manager
<img width="622" height="536" alt="image" src="https://github.com/user-attachments/assets/dc6ae247-84b0-4cbe-935e-09d76de47a39" />


<img width="626" height="725" alt="image" src="https://github.com/user-attachments/assets/704d8512-3daa-4410-9b2c-9215dc085fbe" />

### Verify
<img width="648" height="143" alt="image" src="https://github.com/user-attachments/assets/8c978e8d-6e10-45c3-99ce-4e228305a2e2" />

### Make the images available to the Swarm nodes
<img width="628" height="210" alt="image" src="https://github.com/user-attachments/assets/0257bb37-296c-4547-bceb-b1076bbed307" />

<img width="430" height="532" alt="image" src="https://github.com/user-attachments/assets/4081ce89-7e84-4ce8-86f5-c7520ae585ab" />

<img width="639" height="518" alt="image" src="https://github.com/user-attachments/assets/9aa1ffad-cc5b-4a6e-b96d-3a919420ef6d" />

- Images were tagged with incorrect username (smitht8) - had to retag to hugosmith (dockerhub username)

### Deploy stack
<img width="638" height="140" alt="image" src="https://github.com/user-attachments/assets/283d5500-8c37-4900-bc58-79183069d089" />

### Check deployed services
<img width="626" height="139" alt="image" src="https://github.com/user-attachments/assets/47f4f6b7-0a0c-4235-ac09-b8bb3985f628" />

## Part 6 – Inspecting Placement

### See where each service’s tasks landed
<img width="640" height="279" alt="image" src="https://github.com/user-attachments/assets/b4a6b0f0-d27f-4f56-b0da-b57002881c8c" />

<img width="641" height="467" alt="image" src="https://github.com/user-attachments/assets/68410f29-e895-4b06-b712-2d6e833b97a8" />

<img width="639" height="329" alt="image" src="https://github.com/user-attachments/assets/aa50169a-04ce-4469-b100-6966d3ac1e39" />

## Part 7 - Placement Constraints and Preferences

### Add a placement constraint
<img width="564" height="565" alt="image" src="https://github.com/user-attachments/assets/b62def25-85fc-41ad-a7cf-51fa157109e0" />

- Redeploy
<img width="633" height="121" alt="image" src="https://github.com/user-attachments/assets/c5664401-25b3-4f42-a1a5-c6b4d6d6efd1" />

## Part 8 – Access, Verify, and Investigate
<img width="641" height="772" alt="image" src="https://github.com/user-attachments/assets/8540bb7d-1c4a-4562-a6c6-7e75312d72aa" />

## Part 9 – Clean Up

- On manager:
<img width="592" height="107" alt="image" src="https://github.com/user-attachments/assets/9d96fe83-97c9-4e90-96b5-a63efcc12824" />

- On each worker
<img width="604" height="547" alt="image" src="https://github.com/user-attachments/assets/2f8b92c0-467b-447d-b293-ce38f849c878" />

- Now back on the manager after the workers have left
<img width="568" height="34" alt="image" src="https://github.com/user-attachments/assets/76ae65d7-b514-492e-a4c7-cff44a07866e" />

### Destroy every AWS resource
<img width="640" height="354" alt="image" src="https://github.com/user-attachments/assets/9b1b4137-cd93-43db-9270-22b2592bd791" />

<img width="626" height="239" alt="image" src="https://github.com/user-attachments/assets/5a3d03b0-877b-4eb4-af42-8edd5ae17105" />
