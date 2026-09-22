## Create configuration for one instance
<img width="600" height="243" alt="image" src="https://github.com/user-attachments/assets/df05a273-f49c-4d2f-8efb-c2e2c7fba915" />


### Create main.tf
<img width="611" height="925" alt="image" src="https://github.com/user-attachments/assets/4221f2b3-2706-4148-8022-002c07fa9e4f" />


## Apply and connect
<img width="591" height="446" alt="image" src="https://github.com/user-attachments/assets/798ba8a1-3a56-4dca-917e-f52acfb83862" />

<img width="740" height="279" alt="image" src="https://github.com/user-attachments/assets/c87cf535-fc70-4856-9f08-4b440aae7d97" />

<img width="480" height="109" alt="image" src="https://github.com/user-attachments/assets/9200286d-de0b-4c16-bb04-0f37205feaaa" />

- node_private_ip = 172.31.32.92
- node_public_ip = 35.153.100.35

<img width="645" height="156" alt="image" src="https://github.com/user-attachments/assets/da3bb260-1af6-427a-a854-796d7806f6d9" />

## Part 2 – Install Docker and MicroK8s

### Install Docker
<img width="497" height="160" alt="image" src="https://github.com/user-attachments/assets/3e5abe40-7402-4722-a058-c60b6eba9670" />

- Practical Tip
If Docker was installed via Snap and commands hang or fail oddly after the group changes
above, re-enabling it often resolves it:
sudo snap disable docker
sudo snap enable docker

### Install MicroK8s
<img width="731" height="677" alt="image" src="https://github.com/user-attachments/assets/24973964-13c6-4c84-a552-5bd1b56cf41d" />

- Add yourself to the microk8s group so you do not need sudo for every command, matching what you already did for docker above:

## Part 3 – Deploy a Bare Pod

### Write a pod manifest
<img width="682" height="158" alt="image" src="https://github.com/user-attachments/assets/406a4444-22f6-4c25-8c03-0dd2313e3604" />

### Deploy it
<img width="544" height="82" alt="image" src="https://github.com/user-attachments/assets/20a89a10-37a4-4d57-9b8e-439122103568" />

## Inspect and log it
<img width="744" height="343" alt="image" src="https://github.com/user-attachments/assets/f58beb0d-1019-4f3c-8491-8c6d884d5827" />

<img width="674" height="339" alt="image" src="https://github.com/user-attachments/assets/5e15169d-c0f5-445f-834b-b578d7870de4" />

### Remove pod
<img width="509" height="40" alt="image" src="https://github.com/user-attachments/assets/9cac6fc1-b903-4e48-b139-ac984c30846c" />

## Part 4 – Deploy a Custom Flask App as a Managed Deployment

### Write the Flask application
<img width="690" height="192" alt="image" src="https://github.com/user-attachments/assets/93e6180e-cde3-4c2a-8170-bd4c4b362dfa" />

### Build the Dockerfile image
<img width="550" height="231" alt="image" src="https://github.com/user-attachments/assets/2ea007ed-af5d-4c13-9a40-86c294cdbe27" />

<img width="666" height="337" alt="image" src="https://github.com/user-attachments/assets/a30cdd4b-e99b-4752-80e1-054d93b917a6" />

### Give MicroK8s access to your image, via its built-in registry

<img width="671" height="662" alt="image" src="https://github.com/user-attachments/assets/c85e5a40-0161-443f-8a39-81f5def7642a" />

### Write the Deployment manifest
<img width="530" height="330" alt="image" src="https://github.com/user-attachments/assets/4e41a94a-60ef-4859-96f1-bf4af60fc471" />

### Write service manifest
<img width="591" height="241" alt="image" src="https://github.com/user-attachments/assets/8938d061-7b4e-4094-8056-1154cd37e364" />

### Apply both manifests and verify
<img width="652" height="183" alt="image" src="https://github.com/user-attachments/assets/a5e82cf8-d478-4004-9625-bdeb4b26d9cf" />

<img width="608" height="40" alt="image" src="https://github.com/user-attachments/assets/d93954f0-d000-4dfc-905d-828b6b1698fd" />

### Scale the deployment
<img width="645" height="128" alt="image" src="https://github.com/user-attachments/assets/298ea797-f840-48d1-ba87-9caad3078d35" />

## Part 5 – Clean Up
<img width="645" height="228" alt="image" src="https://github.com/user-attachments/assets/ff1e0ed4-4c98-4096-bdad-0e144cc70a68" />

### Destroy the AWS node
<img width="648" height="190" alt="image" src="https://github.com/user-attachments/assets/81705446-cc48-4886-a698-fb2f8f4d4df0" />

