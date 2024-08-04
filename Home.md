# Welcome to the buckfiddy wiki!
Please follow the steps below to get up and running with your 

# Prerequisites
* Install Terraform
* Install Azure CLI 

# Getting started
* Log into Azure CLI (note that you must have administrator-level privileges): `az login`
* Create a service principal for your Terraform agent to run successfully in your Azure account: `az ad sp create-for-rbac --name "buckfiddy-terraform-sp" --role="Contributor" --scopes="/subscriptions/<your-subscription-id>"` 
* Take note of the output from the above command, and feed it into the relevant fields in the `buckfiddy.tfvars` file. Feel free to change the default values of the `resource_group_name` and `location`, `vnet_name`, `buckfiddy_subnet_name`, `*_admin_username`, and `*_admin_password` parameters to your liking. 
* Accept legal terms to use the Kali Linux OS on VMs: `az vm image terms accept --publisher kali-linux --offer kali --plan kali-2023-4` (you only need to run this once)



# Known limitations
* Only one stack per subscription: as of now, our Tailscale configuration relies on hardcoded private static IP addresses for the `mgmt-vm`, `app-vm`, and `ops-c2-vm` servers. 
* Adding new containers: you must unzip the relevant files in the terraform/container_files folder 
