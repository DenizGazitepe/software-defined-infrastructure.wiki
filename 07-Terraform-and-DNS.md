# Adding a DNS record to the server
To add a DNS record to our server we need to first add the following entries.

To "providers.tf" add:
```terraform
provider "dns" {
  update {
    server        = "ns1.sdi.hdm-stuttgart.cloud"
    key_name      = "gxy.key."  # Corresponding to your group
    key_algorithm = "hmac-sha512"
    key_secret    = var.hmac
  }
}
```
To "variables.tf" add:
```terraform
variable "hmac" {
  nullable = false
  sensitive = true
}
```
Next add the variable to ".env.example":
```
export TF_VAR_hmac=your_hmac_key
```

And finally add add the "A" record to the "main.tf":
```terraform
resource "dns_a_record_set" "helloRecord" {
  zone = "${var.dnsSubnetName}." # The dot matters!
  name = hcloud_server.helloServer.name
  addresses = [hcloud_server.helloServer.ipv4_address]
  ttl = 10
}
```
