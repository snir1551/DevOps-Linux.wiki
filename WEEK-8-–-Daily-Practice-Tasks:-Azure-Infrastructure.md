# Week 8 – Azure Infrastructure Daily Practice Tasks

## Task 1 – Setup Azure CLI Environment

Install and configure the Azure CLI. Log in using your Azure credentials and verify access to your subscription.

### Installation Instructions:

#### On Ubuntu:

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

#### On macOS:

```bash
brew update && brew install azure-cli
```

#### On Windows:

Download from: [https://aka.ms/installazurecli](https://aka.ms/installazurecli)

---

### Verify:

```bash
# Verify installation
az --version

# Login to Azure
az login

# Optional: Use device code if WSL doesn't support browser
az login --use-device-code

# Show current subscription info
az account show
```

These commands let you log into your Azure account and confirm that you're authenticated and connected to the correct subscription.

## Task 2 – Create a Resource Group and a Linux VM

### 1. Create a Resource Group

A resource group is a logical container for Azure resources. All resources for a solution are typically deployed into a single resource group.

```bash
az group create --name myResourceGroup --location eastus
```

**Explanation for `az group create`:**
* `--name myResourceGroup`: Specifies the name of the resource group. Choose a descriptive name that helps you organize your resources.
* `--location eastus`: Specifies the Azure region where the resource group will be created. This location is for the metadata of the resource group itself and does not necessarily dictate the location of the resources within it (though it's common practice to keep them in the same region).

---

### 2. Create an Azure Virtual Machine (VM)

This command creates a new Ubuntu Linux VM with configurations aimed at minimizing cost.

```bash
az vm create \
  --resource-group MyResourceGroup \
  --name MyVM \
  --image UbuntuLTS \
  --admin-username azureuser \
  --generate-ssh-keys \
  --location westeurope \
  --size Standard_B1ls \
  --os-disk-size-gb 30 \
  --os-disk-type Standard_SSD_LRS \
  --public-ip-address-sku Basic \
  --no-wait
```

**Explanation for `az vm create`:**
* `--resource-group MyResourceGroup`: Specifies the name of the resource group where the VM will be created. This must be an existing resource group that you created previously.
* `--name MyVM`: Specifies the name of the new Virtual Machine. Choose a unique and descriptive name. This will be part of the VM's DNS name if you assign a public IP.
* `--image UbuntuLTS`: Specifies the operating system image to use for the VM. 'UbuntuLTS' refers to the latest Long Term Support version of Ubuntu, which is good for stability.
* `--admin-username azureuser`: Sets the administrator username for the VM. This user will have `sudo` (superuser do) privileges on the Linux VM.
* `--generate-ssh-keys`: Automatically generates a new SSH key pair (if one doesn't already exist in your `~/.ssh/` directory) and securely stores the private key on your local machine. The public key is then deployed to the VM, enabling secure passwordless SSH access.
* `--location westeurope`: Specifies the Azure region where the VM will be deployed. This is a critical parameter for pricing and latency. Different regions have varying costs, so choosing an optimal region like `westeurope` or `eastus` can significantly impact your bill.
* `--size Standard_B1ls`: Defines the VM size, which determines its computational resources (vCPUs, RAM) and is the most significant factor affecting cost. 'Standard_B1ls' is typically the smallest and most cost-effective burstable VM size, ideal for light workloads, development, or testing environments.
* `--os-disk-size-gb 30`: Sets the size of the operating system disk in Gigabytes (GB). A smaller disk generally results in lower storage costs. 30GB is a common and usually sufficient minimum for a Linux OS.
* `--os-disk-type Standard_SSD_LRS`: Specifies the storage type for the OS disk. 'Standard_SSD_LRS' (Locally Redundant Storage) provides a good balance of performance and cost, offering better performance than HDDs at a reasonable price, and is generally resilient.
* `--public-ip-address-sku Basic`: (Optional, but recommended for cost) Specifies the SKU for the public IP address. 'Basic' is typically cheaper than 'Standard' and is sufficient for most basic connectivity needs (e.g., SSH, web access).
* `--no-wait`: (Optional) This flag allows the command to return control to your command line immediately, letting you continue with other tasks while the VM creation process runs in the background.

---

**Important Considerations for Cost Optimization:**

* **VM Size (`--size`):** The VM size is the most significant factor affecting cost. Always choose the smallest size that meets your workload requirements. The `B-series` VMs (`Standard_B1ls`, `Standard_B1ms`, etc.) are designed for burstable workloads and are the most cost-effective for intermittent use.
* **Location (`--location`):** Azure pricing varies by region. Use `az account list-locations --query "[].name"` to see available regions and compare prices using the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/).
* **OS Disk Size (`--os-disk-size-gb`):** Reduce the disk size to the minimum necessary for your operating system and applications.
* **OS Disk Type (`--os-disk-type`):** `Standard_HDD_LRS` is the cheapest but slowest. `Standard_SSD_LRS` offers a good balance. Only use `Premium_SSD_LRS` for performance-critical applications.
* **Auto-shutdown:** For VMs not required 24/7 (e.g., dev/test environments), configure an auto-shutdown schedule in the Azure Portal or via CLI after creation (`az vm auto-shutdown`). This stops billing for compute resources when the VM is not running.
* **Deallocate VM:** When you're not actively using the VM, stop it (`az vm stop --name MyVM --resource-group MyResourceGroup`) and then `deallocate` it (`az vm deallocate --name MyVM --resource-group MyResourceGroup`). Deallocating stops billing for compute resources (vCPUs, RAM), but you will still be billed for disk storage.


## Task 3 – Configure Networking (NSG + Public IP)

List and modify network security group (NSG) rules. Add a rule to allow HTTP traffic (port 80).

### 1. Identify Network Interface and NSG:

```bash
# List NICs
az network nic list --query "[].{name:name, rg:resourceGroup}" --output table

# Check if NSG is associated with NIC
az network nic show \
  --name <NIC-NAME> \
  --resource-group <RESOURCE-GROUP> \
  --query "networkSecurityGroup.id"
```

### 2. Add Rule to Allow HTTP (Port 80):

```bash
az network nsg rule create \
  --resource-group MyResourceGroup \
  --nsg-name MyVMNSG \
  --name AllowHTTP \
  --priority 1000 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --destination-port-ranges 80 \
  --source-address-prefixes "*" \
  --destination-address-prefixes "*" \
  --description "Allow inbound HTTP traffic on port 8080 for web application"
```

**Explanation for `az network nsg rule create`:**
* `--resource-group MyResourceGroup`: Specifies the name of the resource group where your NSG is located. This should be the same resource group as your VM.
* `--nsg-name MyVMNSG`: Specifies the name of the Network Security Group to which you want to add the rule. When you create a VM, Azure typically names the NSG after the VM (e.g., `MyVM-nsg` or `MyVMNSG`). You might need to verify the exact NSG name associated with your VM. You can find it by listing network interfaces (`az network nic list`) or directly listing NSGs in the resource group (`az network nsg list --resource-group MyResourceGroup`).
* `--name AllowHTTP`: Provides a unique name for the new security rule. Choose a descriptive name.
* `--priority 1000`: Sets the priority of the rule. Rules are processed in numerical order (lowest number first). Ensure your rule's priority is lower than any Deny rules that might block port 80 (e.g., the default "DenyAllInbound" rule usually has a high priority like 65500).
* `--direction Inbound`: Specifies that this rule applies to incoming traffic to your VM.
* `--access Allow`: Defines the action for traffic matching this rule – in this case, to allow it.
* `--protocol Tcp`: Specifies the network protocol to which this rule applies. HTTP typically uses TCP.
* `--destination-port-ranges 80`: Specifies the destination port(s) for the traffic. Here, we specify port 80, which is the standard port for unencrypted HTTP traffic.
* `--source-address-prefixes "*" `: Defines the source IP address range from which traffic is allowed. `*` means allow traffic from any source IP address. For production environments, it's recommended to restrict this to known IP ranges for better security.
* `--destination-address-prefixes "*"`: Defines the destination IP address range. `*` means allow traffic to any destination IP address within the NSG's scope (typically your VM's private IP).
* `--description "Allow inbound HTTP traffic on port 8080 for web application"`: Some description of the rule

### 3. Get Public IP of the VM:

Azure VMs are assigned a public IP address when created (unless specified otherwise). You can retrieve the public IP address using one of the following methods:

---

#### Option 1: Using `az network public-ip show`
If you **already know the name** of the public IP resource and its resource group:

```bash
az network public-ip show \
  --resource-group MyResourceGroup \
  --name MyVMIP \
  --query ipAddress \
  --output tsv

```

**Explanation for `az network public-ip show`:**
* `--resource-group MyResourceGroup`: Specifies the resource group where your public IP address resource is located.
* `--name MyVMIP`: Specifies the name of the public IP address resource. When you create a VM with a public IP, Azure usually names the public IP resource after the VM (e.g., `MyVMIP` or `MyVM-ip`).
* `--query ipAddress`: This is a JMESPath query that extracts only the `ipAddress` field from the output. This is useful when you just need the IP address without all other details.
* `--output tsv`: Formats the output as tab-separated values, making it easy to copy just the IP address.


#### Option 2: Using az network public-ip list

If you're not sure of the name of the IP or have multiple IPs in your subscription:

```bash
az network public-ip list \
  --query "[].{name:name, ip:ipAddress}" \
  --output table
```

* Lists all public IPs in your current subscription.

* Useful for manual review or to quickly check existing IPs and their names.

* Results are formatted as a readable table.

## 3. List Network Interfaces (and find NSG name)

If you're unsure about the exact NSG name associated with your VM, or if you want to inspect network interface configurations, you can list them. The NSG is typically linked to the VM's Network Interface Card (NIC).

```bash
az network nic list \
  --resource-group MyResourceGroup \
  --query "[?starts_with(name, 'MyVM')].{Name:name, PublicIp:ipConfigurations[0].publicIpAddress.id, NSG:networkSecurityGroup.id}" \
  --output table
```

**Explanation for `az network nic list`:**
* `--resource-group MyResourceGroup`: Filters the list to show only NICs within your specified resource group.
* `--query "[?starts_with(name, 'MyVM')].{Name:name, PublicIp:ipConfigurations[0].publicIpAddress.id, NSG:networkSecurityGroup.id}"`: This is a powerful JMESPath query to filter and format the output:
    * `[?starts_with(name, 'MyVM')]`: Filters the list of NICs to only include those whose names start with 'MyVM' (assuming your VM's NIC will be named something like `MyVMNic`).
    * `. {Name:name, PublicIp:ipConfigurations[0].publicIpAddress.id, NSG:networkSecurityGroup.id}`: Selects specific properties for display and renames them for readability:
        * `Name:name`: Displays the NIC's name.
        * `PublicIp:ipConfigurations[0].publicIpAddress.id`: Tries to extract the ID of the associated public IP address.
        * `NSG:networkSecurityGroup.id`: Extracts the ID of the associated Network Security Group. From this ID, you can infer the NSG's name (it's the last part of the ID after `/`).
* `--output table`: Displays the results in a readable table format.

**How to find the exact NSG name from the output of `az network nic list`:**
The `NSG` column will show a full Azure resource ID path (e.g., `/subscriptions/.../resourceGroups/MyResourceGroup/providers/Microsoft.Network/networkSecurityGroups/MyVM-nsg`). The part after the last `/` is the actual NSG name (e.g., `MyVM-nsg`). Use this name in the `az network nsg rule create` command.


## Task 4 – Deploy a Simple Web App to the VM

### Node.js Version (Express)

#### Step 1: SSH into the VM
```bash
ssh azureuser@<PUBLIC-IP>
```
Replace <PUBLIC-IP> with the actual public IP of your VM.

#### Step 2: Install Node.js and npm

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

Verify installation:

```bash
node -v
npm -v
```

#### Step 3: Create your app directory

```bash
mkdir node-app
cd node-app
```

#### Step 4: Initialize a Node.js project and install Express

```bash
npm init -y
npm install express
```

#### Step 5: Create your server file

```bash
nano index.js
```

Paste the following content:

```

const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send("Hello from Snir's Node.js app on Azure VM!");
});

app.listen(80, () => {
  console.log('Server running on http://0.0.0.0:80');
});

```

Save and exit (Ctrl+O, Enter, then Ctrl+X).

#### Step 6: Run the web app

```bash
sudo node index.js
```

#### Step 7: Access the app from your browser

Visit:
```
http://<PUBLIC-IP>
```

You should see:

```
Hello from Snir's Node.js app on Azure VM!
```


## Task 5 – Use Storage Account (Optional Challenge)

### Step 1: Create a Storage Account

```bash
az storage account create \
  --name snirstorageacct \
  --resource-group myResourceGroup \
  --location eastus \
  --sku Standard_LRS
```

--name must be globally unique and all lowercase (you can add a random suffix if needed).

### Step 2: Create a Blob Container

```bash
az storage container create \
  --name mycontainer \
  --account-name snirstorageacct \
  --public-access blob
```

### Step 3: Upload a Test File

First, create a file:

```bash
echo "Hello from Snir's storage test!" > testfile.txt
```

Then upload it:

```bash
az storage blob upload \
  --account-name snirstorageacct \
  --container-name mycontainer \
  --name testfile.txt \
  --file testfile.txt
```

### Step 4: Get a Connection String (if needed)

```bash
az storage account show-connection-string \
  --name snirstorageacct \
  --resource-group myResourceGroup \
  --query connectionString \
  --output tsv
```

### Validation

You can check that the file was uploaded by visiting:
```
https://snirstorageacct.blob.core.windows.net/mycontainer/testfile.txt
```

(Only works if container access is set to --public-access blob.)


### Cleanup (Optional)

To delete the storage account and all data inside:

```bash
az storage account delete --name snirstorageacct --resource-group myResourceGroup --yes
```

## Task 6 – Script the Entire Deployment 

### Login before executing the script :

```bash
# to login:
az login --use-device-code

# to see list of accounts associated
az account list --output table

# to choose which one to apply
az account set --subscription "YOUR_SUBSCRIPTION_NAME"
```

### Azure VM Deployment Script

https://github.com/snir1551/DevOps-Linux/blob/main/week8/week8_practice/deploy_vm_webapp.sh

#### Features

- Interactive or CLI-based setup
- Generates SSH key (if not exists)
- Creates a Resource Group and Ubuntu VM
- Opens custom ports via NSG rules
- Installs Docker & Docker Compose
- Transfers application files using rsync
- Runs the app using `docker compose up`
- Cleans up Azure resources (optional)

---

####  How to Use

##### Option 1: Interactive Mode

```bash
./deploy_vm_webapp.sh --interactive
```

You will be prompted for:
- Resource group name
- VM name
- Azure region (e.g. `israelcentral`)
- Admin username (e.g. `azureuser`)
- Ports to open (e.g. `3000,3001`)

##### Option 2: Command-Line Flags

```bash
./deploy_vm_webapp.sh \
  --resource-group=rg1 \
  --vm-name=vm1 \
  --location=israelcentral \
  --admin-user=snir \
  --ports=3000,3001 \
  --deploy-app \
  --open-port
```

---

#### Script Breakdown (Functions)

##### `interactive_mode`
Prompts the user for inputs and runs the script in interactive mode.

##### `parse_arguments`
Parses command-line arguments like `--vm-name`, `--location`, etc.

##### `validate_inputs`
Ensures required inputs like resource group and VM name are provided.

##### `check_dependencies`
Enables dependent operations like VM creation when deploying or opening ports.

##### `create_resource_group`
Creates a new Azure resource group if it doesn't exist.

##### `generate_ssh_key`
Generates a 2048-bit RSA SSH key and saves it to `~/.ssh/{VM_NAME}_id_rsa`.

##### `create_vm`
Creates an Ubuntu VM with the specified configuration and saves SSH info to a text file.

##### `open_ports`
Configures NSG rules to open inbound ports like 3000 or 3001.

##### `deploy_app`
Uploads files (excluding `node_modules`) to the VM and starts the app with Docker Compose.

##### `setup_vm_environment`
Sets up Docker and swap memory on the VM (1GB swap if not present).

##### `cleanup_resources`
Deletes the Azure resource group and all related resources.

---

####  Output

After deployment, connection details are saved to:

```bash
./{VM_NAME}_connect.txt
```

Includes:
- Public IP
- SSH username
- SSH private key path
- Ports

---

#### Cleanup

To automatically delete the resource group after deployment:

```bash
--cleanup
```

Or interactively confirm cleanup at the end.

---

#### Prerequisites

- Azure CLI (`az`)
- SSH + rsync
- Docker + Compose support on the VM
- Permissions to create resources in Azure

---

### Example App Structure

Your app should be in a folder called `app/` relative to the script:

```
.
├── deploy_vm_webapp.sh
└── app/
    ├── docker-compose.yml
    └── ...
```

---

#### SSH Access

After creation, connect easily:

```bash
ssh -i ~/.ssh/vm1_id_rsa azureuser@<VM_PUBLIC_IP>
```

You may also add the key to your SSH agent or `~/.ssh/config` to avoid the `-i` flag.

## Task 7 – Deploy to Azure VM via CI/CD

```
name: Deploy to Azure VM Task8

on:
  workflow_dispatch:
  workflow_call:

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Write SSH key
        run: |
          echo "${{ secrets.VM_SSH_KEY }}" > key.pem
          chmod 600 key.pem

      - name: Create .env file
        run: echo "${{ secrets.ENV_FILE_TASK8 }}" > week8/week8_summery/app/.env

      - name: Clean Docker on VM
        run: |
          ssh -i key.pem -o StrictHostKeyChecking=no ${{ secrets.VM_HOST }} "
            echo 'Cleaning Docker environment...'

            containers=\$(docker ps -q)
            if [ -n \"\$containers\" ]; then
              echo 'Stopping running containers...'
              docker stop \$containers
            else
              echo 'No running containers to stop.'
            fi

            sudo docker container prune -f
            sudo docker image prune -af
            sudo docker network prune -f

            volumes=\$(docker volume ls -q)
            if [ -n \"\$volumes\" ]; then
              echo 'Removing all Docker volumes...'
              docker volume rm \$volumes
            else
              echo 'No Docker volumes to remove.'
            fi
          "

      - name: Sync app folder to Azure VM
        run: |
          ssh -i key.pem -o StrictHostKeyChecking=no ${{ secrets.VM_HOST }} "mkdir -p /home/snir1551/week8summery/app"
          rsync -az --delete --exclude='.git' --exclude='node_modules' -e "ssh -i key.pem -o StrictHostKeyChecking=no" ./week8/week8_summery/app/ ${{ secrets.VM_HOST }}:/home/snir1551/week8summery/app/

      - name: Deploy with Docker Compose
        run: |
          ssh -i key.pem -o StrictHostKeyChecking=no ${{ secrets.VM_HOST }} "
            cd /home/snir1551/week8summery/app &&
            sudo docker-compose down --remove-orphans &&
            sudo docker-compose up -d --build
          "

      - name: Healthcheck and get logs
        run: |
          ssh -i key.pem -o StrictHostKeyChecking=no ${{ secrets.VM_HOST }} "
            sudo docker ps
          " > remote_logs.txt

      - name: Logs from Azure VM
        run: |
          ssh -i key.pem -o StrictHostKeyChecking=no ${{ secrets.VM_HOST }} "
            cd /home/snir1551/week8summery/app
            sudo docker-compose ps
            sudo docker-compose logs --tail=50
          " > remote_logs.txt

      - name: Upload logs
        uses: actions/upload-artifact@v4
        with:
          name: remote-logs
          path: remote_logs.txt

      - name: Cleanup SSH key
        run: rm key.pem

      - name: Cleanup .env file
        if: always()
        run: rm -f week8/week8_summery/app/.env
```
