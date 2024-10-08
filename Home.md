# Welcome to the buckfiddy wiki!
Please follow the steps below to get up and running with your 

# Prerequisites
* Install [Terraform](https://developer.hashicorp.com/terraform/install)
* Install [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) 

# Deploying buckfiddy
## Getting started
* Log into Azure CLI (note that you must have administrator-level privileges): `az login`
* Create a service principal for your Terraform agent to run successfully in your Azure account: `az ad sp create-for-rbac --name "buckfiddy-terraform-sp" --role="Contributor" --scopes="/subscriptions/<your-subscription-id>"` 
* Take note of the output from the above command, and feed it into the relevant fields in the `buckfiddy.tfvars` file. Feel free to change the default values of the `resource_group_name` and `location`, `vnet_name`, `buckfiddy_subnet_name`, `*_admin_username`, and `*_admin_password` parameters to your liking. 
* Accept legal terms to use the Kali Linux OS on VMs: `az vm image terms accept --publisher kali-linux --offer kali --plan kali-2023-4` (you only need to run this once)
* once you're sure that the values in the `buckfiddy.tfvars` file are in a ready-to-use state, run: `terraform init` , followed by `terraform apply -var-file="buckfiddy.tfvars"` and enter `Yes` on the prompt that appears after Terraform finishes the planning stage. Alternatively, if you'd just like to see what the resources that are going to be deployed will look like, you can run `terraform plan -var-file="buckfiddy.tfvars`
* Once Terraform has finished building the buckfiddy stack successfully, you can navigate to the Azure portal to observe all the components in the `buckfiddy` resource group.   

## Configuring Tailscale client
It is **Important** to note that the initial state of the Headscale architecture is intentionally not exposed to internet because, if so, your Tailnet overlay network could be easily compromised using the hard coded Tailscale Pre-Authentication (Preauth) Key, _4d7a95f4854dfe146328de9e8cd467d9028c70c03b153847_, found in the _main.tf_ Terraform scripts of each server. 
* SSH into the Management server and create an interactive session on the Headscale server container - `docker exec -it headscale /bin/bash'.
* Create a reusable Headscale Preauth Key that can be used by each machine you want to add to the Tailnet - `headscale preauthkeys create --user infra --reusable --expiration 24h`. Copy this key and retain for later use.
* It's a reeeally good idea to retire any prior preauth keys used by Terraform - 1. `headscale preauthkeys list -u infra` 2. `headscale preauthkeys retire <old_key>`
* On each machine you want to add to your Headscale Tailnet, download and install the official Tailscale client - https://tailscale.com/download.
Note: Because the Headscale service is not publicly exposed by default, remote devices must tunnel into the Management server in order to connect and register themselves to the Tailnet.
* Tunnel into the Management server using a utility like Chisel or simply forward port 8080 over SSH, e.g. `ssh -L 8080:localhost:8080 <admin_user>@<mgmt_server>`
* Register your machine to your Headscale Tailnet using the previously generated Preauth Key - e.g. on a linux machine `sudo tailscale up --login-server http://localhost:8080 --authkey <new_authkey>`
Note: until you configure the architecture to expose the Headscale service on the internet, you will need to tunnel into the Management server before you Tailscale client can re-establish a Tailnet connection.
# Known limitations
* Only one stack per subscription: as of now, our Tailscale configuration relies on hardcoded private static IP addresses for the `mgmt-vm`, `app-vm`, and `ops-c2-vm` servers. 
* Adding new containers: you must unzip the relevant files in the terraform/container_files folder 
