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



