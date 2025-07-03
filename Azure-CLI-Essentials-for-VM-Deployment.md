This section explains which parameters are required and which ones have default values when creating Azure resources using az (Azure CLI). Understanding this helps avoid unexpected behaviors and makes your infrastructure more predictable and maintainable.

## az network vnet create

### Creates a Virtual Network (VNet)

Parameter | Required | Default Behavior
-- | -- | --
--name | ✅ Yes | —
--resource-group | ✅ Yes | —
--location | ❌ No | Inherits from the resource group if it already exists.
--address-prefix | ❌ No | Defaults to 10.0.0.0/16
--subnet-name | ✅ Yes | At least one subnet must be defined.
--subnet-prefix | ❌ No | Defaults to 10.0.0.0/24


💡 Best Practice: Always provide --location, --address-prefix, and --subnet-prefix explicitly to avoid hidden defaults.

✅ Full Example (Explicit Parameters):

```bash
az network vnet create \
  --name myVNet \
  --resource-group myRG \
  --location israelcentral \
  --address-prefix 10.10.0.0/16 \
  --subnet-name mySubnet \
  --subnet-prefix 10.10.1.0/24
```

✅ Minimal Example (Only Required):

```bash
az network vnet create \
  --name myVNet \
  --resource-group myRG \
  --subnet-name mySubnet
```

🧾 Parameter Meaning
myVNet: Name of the Virtual Network.

myRG: Name of the resource group.

10.10.0.0/16: VNet address space (CIDR).

mySubnet: Name of the subnet inside the VNet.

10.10.1.0/24: Address range for the subnet.

📌 If not specified:

location → inherited from resource group

address-prefix → 10.0.0.0/16

subnet-prefix → 10.0.0.0/24


🧾 Parameter Meaning (with explanation)


Parameter | What is it? | Why is it needed? | Dependency/Relation
-- | -- | -- | --
myNIC | The name of the Network Interface (NIC). | Required to identify and manage the NIC. | Independent
myRG | The name of the Resource Group where the NIC will be deployed. | Required to group and manage Azure resources logically. | Required for every Azure resource
myVNet | The Virtual Network that contains the subnet. | Needed to locate the subnet used by the NIC. | Must exist before NIC creation
mySubnet | The specific subnet in the VNet where the NIC will be placed. | Required to assign an IP address from the subnet’s address range. | Must exist inside the selected VNet
myNSG (optional) | The Network Security Group attached to the NIC. | Adds firewall-like rules to control inbound/outbound traffic. | Optional; can be attached to NIC or subnet
myPublicIP (optional) | A Public IP resource to associate with the NIC. | Makes the NIC reachable from the internet (e.g. for a VM). | Must be created beforehand if used
--location (optional) | The Azure region for deploying the NIC. | Ensures correct geographic placement of resources. | Inherits from the subnet/VNet if omitted


🧾 Parameter Meaning (with explanation)


## az network nic create 

### Create a Network Interface:


Parameter | Required | Default Behavior
-- | -- | --
--name | ✅ Yes | —
--resource-group | ✅ Yes | —
--vnet-name | ✅ Yes | Required to locate the subnet
--subnet | ✅ Yes | Must reference existing subnet
--network-security-group | ❌ No | If not provided, NIC has no NSG
--public-ip-address | ❌ No | If not provided, NIC has no public IP
--location | ❌ No | Inherits from subnet/VNet region

💡 Tip: Always specify --location explicitly to avoid confusion when working across multiple regions.

✅ Full Example

```bash
az network nic create \
  --name myNIC \
  --resource-group myRG \
  --location israelcentral \
  --vnet-name myVNet \
  --subnet mySubnet \
  --network-security-group myNSG \
  --public-ip-address myPublicIP
```

✅ Minimal Example

```bash
az network nic create \
  --name myNIC \
  --resource-group myRG \
  --vnet-name myVNet \
  --subnet mySubnet
```

🧾 Parameter Meaning
myNIC: Name of the network interface.

myRG: Resource group name.

myVNet: Existing Virtual Network containing the subnet.

mySubnet: Subnet where the NIC will reside.

myNSG: (Optional) Network Security Group to associate.

myPublicIP: (Optional) Public IP to attach.

📌 If optional parameters are not specified:

--location: Will automatically inherit the location from the associated subnet (which inherits from the VNet).

--network-security-group: If omitted, the NIC will not be protected by a security group.

--public-ip-address: If omitted, the NIC will only have a private IP and will not be reachable from the internet.



📌 What happens if not provided:
--location: Will inherit from the associated subnet’s region (which inherits from the VNet).

--network-security-group: The NIC will be created without traffic filtering (less secure).

--public-ip-address: The NIC will be internal only (no internet access).

💡 Best Practices
Always specify --location explicitly for clarity.

Always attach an NSG to control network access.

Attach a public IP only if the resource needs to be accessed externally.


## az vm create 

### Create a Virtual Machine:

Parameter | Required | Default Behavior
-- | -- | --
--name | ✅ Yes | —
--resource-group | ✅ Yes | —
--image | ✅ Yes | Example: UbuntuLTS, Win2019Datacenter
--admin-username | ✅ Yes | —
--generate-ssh-keys | ❌ No | If not used, must provide --ssh-key-values
--nics | ✅ Yes | NIC must exist
--size | ❌ No | Defaults to Standard_DS1_v2
--location | ❌ No | Inherits from resource group


✅ Full Example

```bash
az vm create \
  --name myVM \
  --resource-group myRG \
  --location israelcentral \
  --nics myNIC \
  --image UbuntuLTS \
  --admin-username azureuser \
  --generate-ssh-keys \
  --size Standard_B2s \
  --os-disk-name myOSDisk
```

✅ Minimal Example

```bash
az vm create \
  --name myVM \
  --resource-group myRG \
  --nics myNIC \
  --image UbuntuLTS \
  --admin-username azureuser \
  --generate-ssh-keys
```

🧾 Parameter Meaning
* myVM: Name of the virtual machine.

* myRG: Resource group name.

* myNIC: Pre-created NIC to attach.

* UbuntuLTS: OS image for the VM.

* azureuser: Admin username for SSH login.

* myOSDisk: (Optional) Custom OS disk name.

* Standard_B2s: (Optional) VM size.

📌 If not specified:

* location → inherited from resource group

* size → defaults to Standard_DS1_v2

* os-disk-name → auto-generated

## az network public-ip create 

### Create a Public IP:

Parameter | Required | Default Behavior
-- | -- | --
--name | ✅ Yes | —
--resource-group | ✅ Yes | —
--allocation-method | ❌ No | Defaults to Dynamic unless specified
--location | ❌ No | Inherits from resource group

✅ Full Example

```
az network public-ip create \
  --name myPublicIP \
  --resource-group myRG \
  --location israelcentral \
  --allocation-method Static \
  --sku Standard
```

✅ Minimal Example

```
az network public-ip create \
  --name myPublicIP \
  --resource-group myRG
```

🧾 Parameter Meaning
* myPublicIP: Name of the public IP resource.

* myRG: Resource group name.

* Static: Optional – reserves a fixed IP.

* Standard: Optional – performance/SKU tier.

📌 If not specified:

* location → inherited from resource group

* allocation-method → defaults to Dynamic

* sku → defaults to Basic




## az network nsg create 

### Create a Network Security Group:


Parameter | Required | Default Behavior
-- | -- | --
--name | ✅ Yes | —
--resource-group | ✅ Yes | —
--location | ❌ No | Inherits from resource group


✅ Full Example

```
az network nsg create \
  --name myNSG \
  --resource-group myRG \
  --location israelcentral \
  --tags project=dev environment=test
```

✅ Minimal Example

```
az network nsg create \
  --name myNSG \
  --resource-group myRG
```


🧾 Parameter Meaning
* myNSG: Name of the Network Security Group.

* myRG: Resource group name.

* project=dev environment=test: Optional tags.

* israelcentral: Azure region to deploy into.

📌 If not specified:

* location → inherited from resource group



🔄 Visual Flow Summary

```
1️⃣  Resource Group (Required)
    ↓
2️⃣  Virtual Network (VNet) (Required)
    ↳ Requires: --name, --resource-group, --subnet-name

    ↓
3️⃣  Subnet (Required — created together with VNet or separately)
    ↳ Must be inside VNet

    ↓
4️⃣  Network Security Group (Optional but recommended)
    ↳ Can be attached to NIC or Subnet

    ↓
5️⃣  Public IP Address (Optional)
    ↳ Required only if VM needs internet access

    ↓
6️⃣  Network Interface (NIC) (Required for VM)
    ↳ Depends on:
        ✅ VNet
        ✅ Subnet
        ❌ NSG (Optional)
        ❌ Public IP (Optional)

    ↓
7️⃣  Virtual Machine (VM) (Final step)
    ↳ Depends on:
        ✅ NIC (must already exist)
        ✅ Admin username
        ✅ Image (e.g. UbuntuLTS)
        ✅ SSH keys or password

```


## 🔐 Why NSG is Critical When Using a Public IP

Assigning a **Public IP** to your Virtual Machine (VM) makes it accessible from the internet — but **that alone is not enough** to allow remote connections like SSH or HTTP.

### ❗ Key Point:
> A **Public IP without a properly configured Network Security Group (NSG)** means the VM is still **inaccessible** from outside. All inbound traffic is **blocked by default**.

---

### ✅ What You Need for Remote Access

To successfully connect to your VM (e.g. via `ssh azureuser@<public-ip>`), you must have:

| Requirement             | Why it’s needed                                  |
|-------------------------|----------------------------------------------------|
| Public IP               | Provides a reachable external address             |
| NSG with inbound rule   | Allows specific traffic like SSH (port 22)        |
| SSH server (e.g. sshd)  | Must be running on the VM                         |
| SSH key or password     | For authentication (based on setup)              |

---

### 🧪 Common Mistake:

Creating a VM with a Public IP **but no NSG** will result in:

- VM has a public address ✅  
- But all ports are blocked ❌  
- Remote access (SSH, HTTP, etc.) will fail ❌

---

### 💡 Best Practice:

- Always create and attach an NSG if you are assigning a Public IP.
- Add **inbound rules** for only the ports you need (e.g., port 22 for SSH, 80/443 for web apps).
- Optionally, **restrict source IP ranges** to limit who can access your VM.

---

### 🧠 Why might someone skip the NSG?

While not recommended for basic VMs, advanced architectures might skip NSGs in favor of:

- Azure Firewall
- Application Gateway with WAF
- Load Balancer frontend rules
- Private access scenarios only

However, in most common use cases (like test VMs or public web servers), an NSG is **essential**.

---

## 🔗 Why NIC Is Required for Every VM

A **Network Interface Card (NIC)** is required for every VM because it's what connects the virtual machine to a **Virtual Network (VNet)**. Just like a physical computer needs a network adapter to access a network, a VM in Azure cannot function without at least one NIC.

### ✅ What the NIC Does:

| Function                | Description                                                              |
|-------------------------|---------------------------------------------------------------------------|
| 🧭 IP Assignment         | The NIC receives a private IP from the subnet (and optionally a public IP) |
| 🌍 Internet Access       | You associate Public IPs through the NIC                                   |
| 🔐 Network Security     | NSGs are attached to the NIC to control traffic                            |
| 🔗 Connectivity to VM   | Every VM must have a NIC to communicate on the network                     |

### 🧱 Required for VMs

| Resource     | Required? | Reason                                                       |
|--------------|-----------|--------------------------------------------------------------|
| NIC          | ✅ Yes    | Without it, the VM has no IP and cannot join any network     |
| Public IP    | ❌ No     | Only needed for internet access                              |
| NSG          | ❌ No     | Recommended for security, but not required to create the NIC |

### 💡 Summary

> Without a NIC, your VM won't receive an IP address, won't be able to connect to a subnet, and cannot be accessed or communicate with anything.

---

## 🧩 Why Subnet Is Required in Azure

A **Subnet** is a logical division of a Virtual Network (VNet). You cannot place resources like VMs or NICs directly in a VNet — they must be assigned to a **subnet**.

### ✅ What the Subnet Enables:

| Function                  | Description                                                                 |
|---------------------------|-----------------------------------------------------------------------------|
| 📦 Resource organization  | Allows you to group resources logically by tier (web/app/db)                |
| 🔐 Security boundaries     | Each subnet can have its own NSG and security rules                         |
| 🌐 Traffic control         | Control traffic between subnets, to/from internet, VPNs, etc.               |
| ⚙️ Service integration     | Some Azure services require dedicated subnets (e.g., Application Gateway)   |

### 🧪 Common Pattern

You might create subnets like:
- `subnet-web` → for frontend servers
- `subnet-app` → for backend application VMs
- `subnet-db` → for secure databases

### ❗ Important:
Creating multiple subnets **does not mean you must create multiple VMs**. You can:
- Use only one subnet initially
- Add more VMs/subnets later
- Leave some subnets empty until needed

### ✅ When to Create Multiple VMs

| Scenario                       | Should You Create Separate VMs? |
|-------------------------------|----------------------------------|
| Small development project     | ❌ Not necessary                 |
| Microservice-style separation | ✅ Recommended                  |
| Security isolation needed     | ✅ Yes (e.g., DB shouldn't be exposed) |

### 💡 Summary

> Subnets are essential for IP allocation and segmentation, but you only need to deploy VMs where and when needed.


---

## 💸 How to Create the Cheapest VM in Azure (With Public Access)

To create the **cheapest virtual machine** in Azure **with public SSH access**, follow these minimal steps:

### ✅ Recommended Configuration:

| Setting   | Value          | Reason                         |
| --------- | -------------- | ------------------------------ |
| VM Size   | `Standard_B1s` | One of the cheapest available  |
| OS Image  | `UbuntuLTS`    | Lightweight, no licensing cost |
| Public IP | ✅ Yes          | For remote SSH access          |
| NSG       | ✅ Yes          | To allow SSH port (22)         |

### 🧾 Full CLI Example:

```bash
# Create resource group
az group create --name cheap-rg --location israelcentral

# Create virtual network with subnet
az network vnet create \
  --name cheap-vnet \
  --resource-group cheap-rg \
  --subnet-name cheap-subnet

# Create public IP
az network public-ip create \
  --name cheap-ip \
  --resource-group cheap-rg

# Create Network Security Group and open SSH
az network nsg create \
  --name cheap-nsg \
  --resource-group cheap-rg

az network nsg rule create \
  --nsg-name cheap-nsg \
  --resource-group cheap-rg \
  --name allow-ssh \
  --priority 1000 \
  --access Allow \
  --protocol Tcp \
  --direction Inbound \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 22

# Create NIC with public IP and NSG
az network nic create \
  --name cheap-nic \
  --resource-group cheap-rg \
  --vnet-name cheap-vnet \
  --subnet cheap-subnet \
  --network-security-group cheap-nsg \
  --public-ip-address cheap-ip

# Create VM
az vm create \
  --name cheap-vm \
  --resource-group cheap-rg \
  --nics cheap-nic \
  --image Ubuntu2204 \
  --size Standard_B1s \
  --admin-username azureuser \
  --generate-ssh-keys
```

### 💡 Notes:

- Public IP + NSG is required for remote SSH access.
- NSG allows only port 22; you can customize for web ports (80/443) if needed.
- `Standard_B1s` is among the cheapest sizes but still allows public access.

> ✅ This is the minimal, cheapest setup that gives you a fully public, SSH-accessible VM on Azure.


### 🔍 How to See Available Images in a Specific Region (e.g. Israel)

To check what image aliases or versions are available in a specific region like `israelcentral`, run:

```bash
az vm image list --location israelcentral --output table
```

This command will show you the list of **popular image aliases** (like `Ubuntu2204`, `Debian11`, etc.) that are available in that location. It helps you quickly pick an image without specifying a full URN.

