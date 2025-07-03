## ⚙️ Azure CLI (az) – Useful Commands Cheat Sheet

### 📌 Basics
```bash
az login                        # Login to Azure
az account list                # List all available subscriptions
az account set --subscription "<SUBSCRIPTION_NAME_OR_ID>"  # Set active subscription
```

---

### 📁 Resource Group
```bash
az group create \
  --name myRG \
  --location israelcentral

az group list                  # List all resource groups
az group delete --name myRG    # Delete a resource group
```

---

### 🌐 Virtual Network (VNet) & Subnet
```bash
# Create VNet with default address space & subnet
az network vnet create \
  --name myVNet \
  --resource-group myRG \
  --subnet-name mySubnet

# List VNets
az network vnet list --resource-group myRG

# List subnets in a VNet
az network vnet subnet list \
  --resource-group myRG \
  --vnet-name myVNet
```

---

### 🔐 Network Security Group (NSG) & Rules
```bash
# Create NSG
az network nsg create \
  --name myNSG \
  --resource-group myRG

# Add rule to allow SSH
az network nsg rule create \
  --nsg-name myNSG \
  --resource-group myRG \
  --name allow-ssh \
  --priority 1000 \
  --access Allow \
  --protocol Tcp \
  --direction Inbound \
  --source-address-prefixes '*' \
  --destination-port-ranges 22

# List NSGs
az network nsg list --resource-group myRG
```

---

### 🌍 Public IP
```bash
# Create a public IP
az network public-ip create \
  --name myPublicIP \
  --resource-group myRG

# List public IPs
az network public-ip list --resource-group myRG
```

---

### 🔌 Network Interface (NIC)
```bash
# Create NIC with NSG and Public IP
az network nic create \
  --name myNIC \
  --resource-group myRG \
  --vnet-name myVNet \
  --subnet mySubnet \
  --network-security-group myNSG \
  --public-ip-address myPublicIP

# List NICs
az network nic list --resource-group myRG
```

---

### 💻 Virtual Machine (VM)
```bash
# Create VM with SSH key
az vm create \
  --name myVM \
  --resource-group myRG \
  --location israelcentral \
  --nics myNIC \
  --image UbuntuLTS \
  --admin-username azureuser \
  --generate-ssh-keys

# Start / Stop / Delete
az vm start --name myVM --resource-group myRG
az vm stop --name myVM --resource-group myRG
az vm delete --name myVM --resource-group myRG --yes

# List all VMs
az vm list -o table
```

---

### 🖼️ VM Images
```bash
# View available images in a region (e.g. israelcentral)
az vm image list --location israelcentral --output table

# Find image URNs from Canonical
az vm image list \
  --publisher Canonical \
  --offer 0001-com-ubuntu-server-jammy \
  --location israelcentral \
  --all \
  --output table
```

---

### 🧾 Monitoring & Info
```bash
az vm show \
  --name myVM \
  --resource-group myRG \
  --show-details \
  --output json

az network nic show \
  --name myNIC \
  --resource-group myRG
```

---

### 💡 Tips
- Use `--output table` or `--output json` for clearer outputs.
- Use `az --help` and `az <group> --help` for on-demand docs.
- Use `az find` for command suggestions:
  ```bash
  az find "az vm create"
  ```

