
## Task 1 – Install and Configure Terraform 


terraform_setup.sh Script
This script helps you easily install or uninstall Terraform on your Ubuntu/Linux (or WSL) environment.

It does the following:

Option 1: Installs the latest available version of Terraform

Option 2: Completely removes Terraform and its configuration

How to Use the Script

1. Create the script file:

```
vim terraform_setup.sh
```

Paste the following content into it:
```
#!/bin/bash

echo "Terraform Setup Script"
echo "========================="
echo "1) Install Terraform"
echo "2) Uninstall Terraform"
echo ""

read -p "Choose an option [1-2]: " action

if [[ "$action" == "1" ]]; then
    if command -v terraform &> /dev/null; then
        echo "Terraform is already installed!"
        terraform -v
        exit 0
    fi

    echo "Updating package list..."
    sudo apt-get update -y

    echo "Installing required dependencies (gnupg, software-properties-common, curl)..."
    sudo apt-get install -y gnupg software-properties-common curl

    echo "Downloading and adding HashiCorp GPG key..."
    curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

    echo "Adding HashiCorp APT repository to sources list..."
    DISTRO=$(lsb_release -cs)
    echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com ${DISTRO} main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

    echo "Updating package list after adding HashiCorp repo..."
    sudo apt-get update -y

    echo "Installing Terraform..."
    LATEST_VERSION=$(apt-cache madison terraform | awk '{print $3}' | sort -Vr | head -n1)
    sudo apt-get install -y terraform=$LATEST_VERSION


    echo ""
    echo "Terraform installation complete:"
    terraform -v

elif [[ "$action" == "2" ]]; then
    if ! command -v terraform &> /dev/null; then
        echo "Terraform is not installed."
        exit 0
    fi

    echo "Removing Terraform..."
    sudo apt-get remove --purge -y terraform

    echo "Removing HashiCorp repository and GPG key..."
    sudo rm -f /etc/apt/sources.list.d/hashicorp.list
    sudo rm -f /usr/share/keyrings/hashicorp-archive-keyring.gpg

    echo "Updating package list after cleanup..."
    sudo apt-get update -y

    echo "Terraform and related components were successfully removed."

else
    echo "Invalid option. Please choose 1 or 2."
    exit 1
fi

```

2. Make the script executable:

```bash
chmod +x terraform_setup.sh
```

3. Run the script:

```bash
./terraform_setup.sh
```

- Type 1 to install Terraform
- Type 2 to uninstall Terraform

4. Verify Terraform Installation

```bash
terraform -v
```

5. Install Terraform Extension in VS Code

   1. Open Visual Studio Code
   2. Go to the Extensions panel (Ctrl + Shift + X)
   3. Search for Terraform
   4. Install the official extension from HashiCorp

6. Connect to Azure (via CLI)

Make sure Azure CLI is installed. If not, install with:
```
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

Then:
```
az login
```
It will open a browser window for you to sign in.

## Task 2 – Write Basic Terraform Configuration 

### 1. create file `main.tf`:

```
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "mtc-rg" {
  name     = "mtc-resources"
  location = "Israel Central"

  tags = {
    environment = "dev"
  }
}
```

#### Explanation Code:

Line | Explanation
-- | --
terraform { ... } | This block defines general settings for the Terraform project.
required_providers | Specifies which external providers Terraform should use.
azurerm = { ... } | Declares the Azure Resource Manager (azurerm) provider.
source = "hashicorp/azurerm" | Tells Terraform to download the official azurerm plugin from the Terraform Registry.
version = "~> 3.0" | Ensures compatibility with version 3.0 and above, but below 4.0. This means it will use any version like 3.1, 3.50, 3.117.1, etc., but not 4.x.


Line | Explanation
-- | --
provider "azurerm" { | Declares that you're using the Azure Resource Manager (azurerm) provider. All resources that start with azurerm_ (like azurerm_resource_group) rely on this configuration.
features {} | A required block for the azurerm provider (since version 2.0+). Even if you don't set any features now, this empty block must be present to activate the provider. It's where you could later enable/disable provider-specific features (like key vault recovery, etc.).



Line | Explanation
-- | --
resource "azurerm_resource_group" "mtc-rg" { | Declares a new Azure Resource Group using the azurerm provider. "mtc-rg" is a local Terraform identifier used to reference this resource elsewhere in your configuration.
name     = "mtc-resources" | Sets the actual name of the resource group that will be created in the Azure portal.
location = "Israel Central" | Specifies the Azure region where the resource group will be deployed. "Israel Central" refers to the Azure data center in Israel.
tags = { | Begins a block to define metadata tags for the resource group. Tags are used for organizing and managing Azure resources.
environment = "dev" | Adds a tag with the key environment and value dev, indicating that this resource group is intended for development.


### 2. Initialize Terraform

```bash
terraform init
```

### 3. Review the Plan

```
terraform plan
```

- This command initializes the working directory. It downloads the required providers (like azurerm), sets up backend configuration (if defined), and prepares Terraform to run.

### 4. Apply the Configuration

```
terraform apply
```

- This shows you a preview of what Terraform is going to do – what resources it will create, change, or destroy.
- It does not apply any changes yet. It's a dry-run for safety.

### 5.

```
terraform state list
```

### 6. Verify in Azure Portal

- Go to the [Azure Portal](https://portal.azure.com/), search for the resource group named mtc-resources, and verify:

- It exists in the "Israel Central" region.

- It has the tag environment = dev.



## Task 3 – Define and Deploy a Virtual Machine

### 1. main.tf Additions:
```
resource "azurerm_virtual_network" "mtc-vn" {
  name                = "mtc-network"
  resource_group_name = azurerm_resource_group.mtc-rg.name
  location            = azurerm_resource_group.mtc-rg.location
  address_space       = ["10.123.0.0/16"]
  tags = {
    environment = "dev"
  }
}

resource "azurerm_subnet" "mtc-subnet" {
  name                 = "mtc-subnet"
  resource_group_name  = azurerm_resource_group.mtc-rg.name
  virtual_network_name = azurerm_virtual_network.mtc-vn.name
  address_prefixes     = ["10.123.1.0/24"]
}

resource "azurerm_network_security_group" "mtc-nsg" {
  name                = "mtc-network"
  location            = azurerm_resource_group.mtc-rg.location
  resource_group_name = azurerm_resource_group.mtc-rg.name

  tags = {
    environment = "dev"
  }
}

resource "azurerm_network_security_rule" "mtc-dev-rule" {
  name                        = "mtc-dev-rule"
  priority                    = 100
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "*"
  source_port_range           = "*"
  destination_port_ranges     = ["22"]
  source_address_prefix       = "*"
  destination_address_prefix  = "*"
  resource_group_name         = azurerm_resource_group.mtc-rg.name
  network_security_group_name = azurerm_network_security_group.mtc-nsg.name
}

resource "azurerm_subnet_network_security_group_association" "mtc-subnet-nsg-association" {
  subnet_id                 = azurerm_subnet.mtc-subnet.id
  network_security_group_id = azurerm_network_security_group.mtc-nsg.id
}

resource "azurerm_public_ip" "mtc-ip" {
  name                = "mtc-ip"
  location            = azurerm_resource_group.mtc-rg.location
  resource_group_name = azurerm_resource_group.mtc-rg.name
  allocation_method   = "Static"

  tags = {
    environment = "dev"
  }

}

resource "azurerm_network_interface" "mtc-nic" {
  name                = "mtc-nic"
  location            = azurerm_resource_group.mtc-rg.location
  resource_group_name = azurerm_resource_group.mtc-rg.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.mtc-subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.mtc-ip.id
  }

  tags = {
    environment = "dev"
  }
  
}
```

### 2. Apply the Configuration
```
terraform plan
terraform apply -auto-approve
```

### 3. Verify State & IPs
```
terraform state list
```

### 4. See detailed information (e.g., assigned IP addresses):

```
terraform state show azurerm_network_interface.mtc-nic
terraform state show azurerm_public_ip.mtc-ip
```