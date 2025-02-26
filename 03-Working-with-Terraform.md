# What is Terraform?
[Quote:](https://developer.hashicorp.com/terraform/intro)

“Terraform is an infrastructure as code tool that lets you build, change, and version cloud and on-prem resources safely and efficiently.”
- [Why Terraform?](https://developer.hashicorp.com/terraform/intro#why-terraform)
- [Install Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli).

# Hetzner API
- Go to https://www.hetzner.com/ in your browser of choice, log in, open your project and go to "Security" -> "API Tokens" -> "Generate API Token"
- Enter a name and hit "Generate API token".
- Copy the generated token's value and store it in a secure location e.g. a password manager.

**ATTENTION! You can't acces the token on Hetzners website again, so make sure you store it in a secure and accessable location for later use!**

# Terraform Introduction
## Creating a basic Terraform configuration

First create a new folder and a new text-file in it. Then rename the text-file to "main.tf", open it in your texteditor/IDE of choice and write a basic terraform configuration.

[Terraform/hcloud](https://registry.terraform.io/providers/hetznercloud/hcloud/latest/docs/resources/server)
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
## Creating a server with terraform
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

# Improving the server
## Problems with the basic configuration
Currently the API-Token is hardcoded, which is bad when you use [VCS](https://en.wikipedia.org/wiki/Version_control) since someone else might gain access to your server this way.
Also we don't have a firewall or ssh-login yet and have to navigate to [Hetzners GUI](https://www.hetzner.com/) to find out the public IP of our server.

## Terraform output

## Adding the firewall

## Adding the ssh-keys

## Securely storing the API-Token 
Guide to [Managing Terraform secrets](https://blog.gruntwork.io/a-comprehensive-guide-to-managing-secrets-in-your-terraform-code-1d586955ace1).
