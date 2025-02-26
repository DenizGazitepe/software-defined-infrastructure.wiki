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

# Create a basic Terraform configuration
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