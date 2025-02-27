# Working with Terraform

## Install Terraform?

Before continuing, install [Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli).

## Hetzner API

- Go to <https://www.hetzner.com/> in your browser of choice, log in, open your project and go to "Security" -> "API Tokens" -> "Generate API Token"
- Enter a name and hit "Generate API token".
- Copy the generated token's value and store it in a secure location e.g. a password manager.

**ATTENTION! You can't access the token on Hetzners website again, so make sure you store it in a secure and accessible location for later use!**

## Terraform Introduction

### Creating a basic Terraform configuration

First create a new folder and a new text-file in it. Then rename the text-file to "main.tf", open it in your texteditor/IDE of choice and write a basic [terraform configuration](https://registry.terraform.io/providers/hetznercloud/hcloud/latest/docs/resources/server).

```terraform
# Define Hetzner cloud provider
terraform {
  required_providers {
    hcloud = {
      source = "hetznercloud/hcloud"
    }
  }
  required_version = ">= 0.13"
}

# Configure the Hetzner Cloud API token
provider "hcloud" {
  token = "your_api_token_goes_here"
}

# Create a server
resource "hcloud_server" "helloServer" {
  name         = "hello"
  image        =  "debian-12"
  server_type  =  "cx22"   
}
```

### Creating a server with terraform

Open a terminal and change to the folder containing the "main.tf" file.
`cd C:\Users\Nico\Desktop\tf_server_config`
Now you can initialize the terraform configuration with terraform [init](https://developer.hashicorp.com/terraform/cli/commands/init):
`terraform init`
After initialization you can run first terraform [plan](https://developer.hashicorp.com/terraform/cli/commands/plan) and then terraform [apply](https://developer.hashicorp.com/terraform/cli/commands/apply) to create your server.
`terraform plan`
`terraform apply`

Now you can go to [Hetzners GUI](https://www.hetzner.com/) and check if the server got created.

After that run terraform [destroy](https://developer.hashicorp.com/terraform/cli/commands/destroy) to delete the server again.
`terraform destroy`

## Improving the server

### Problems with the basic configuration

Currently the API-Token is hardcoded, which is bad when you use [VCS](https://en.wikipedia.org/wiki/Version_control) since someone else might gain access to your server this way.
Also we don't have a firewall or ssh-login yet and have to navigate to [Hetzners GUI](https://www.hetzner.com/) to find out the public IP of our server.

### Securely storing the API-Token

Guide to [Managing Terraform secrets](https://blog.gruntwork.io/a-comprehensive-guide-to-managing-secrets-in-your-terraform-code-1d586955ace1).
In order to store our API-Token safely we use variables. Create "variables.tf" in the same folder as the "main.tf".
variables.tf:

```terraform
variable "hcloud_token" {
  nullable = false
  sensitive = true
}
```

Next create "providers.tf" in the same location:
providers.tf:

```terraform
provider "hcloud" {
  token = var.hcloud_token
}
```

Finally add ".env.example"
".env.example"
`export TF_VAR_hcloud_token=your_api_key`

When we run terraform plan, apply or destroy now, we get asked to enter our API-Key.

### Adding the firewall

For the firewall we add the following line to the "main.tf"

```terraform
# Setup the firewall
resource "hcloud_firewall" "sshFw" {
  name = "ssh-firewall"
  rule {
    direction  = "in"
    protocol   = "tcp"
    port       = "22"
    source_ips = ["0.0.0.0/0", "::/0"]
  }
}
```

Now we need to add the firewall to our server resource.
Add this line under 'resource "hcloud_server" "helloServer"
`firewall_ids = [hcloud_firewall.sshFw.id]`

### Adding the ssh-keys

To enable login via ssh-keys we add (for each) key a resource in a format like this:

```terraform
resource "hcloud_ssh_key" "loginNico" {
  name       = "nico@your-device"
  public_key = "your-public-key"
}
```

Then we need to add the keys to our server resource again, like we did with the firewall before (multiple keys are seperated with ",").
`ssh_keys     = [hcloud_ssh_key.loginNico.id]`

### Terraform output

Finally we add output to our server so that we can see the servers public ip and datacenter at creation.
For this we create "outputs.tf"

```terraform
output "hello_ip_addr" {
  value       = hcloud_server.helloServer.ipv4_address
  description = "The server's IPv4 address"
}

output "hello_datacenter" {
  value       = hcloud_server.helloServer.datacenter
  description = "The server's datacenter"
}
```
