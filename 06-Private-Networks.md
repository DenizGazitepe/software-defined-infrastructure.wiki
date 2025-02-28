# Introduction to private Networks

## Adding a private network

To improve our cloud infrastructures security we can introduce an isolated private network:

```tf
resource "hcloud_network" "pNet" {
  name     = "Private network"
  ip_range = "10.0.0.0/8"
}
```

And a subnet within that network:

```tf
resource "hcloud_network_subnet" "pSubnet" {
  network_id   = hcloud_network.pNet.id
  type         = "cloud"
  network_zone = "eu-central"
  ip_range     = "10.0.1.0/24"
}
```

To handle traffic in and out of the subnet we will change our previous server to act as a gateway:

```tf
resource "hcloud_network_route" "gateway" {
  network_id  = hcloud_network.pNet.id
  destination = "0.0.0.0/0"
  gateway     = "10.0.1.20"
}

resource "hcloud_server" "helloServer" {
  name         = "hello"
  image        = "debian-12"
  server_type  = "cx22"
  location     = "nbg1"
  firewall_ids = [hcloud_firewall.sshFw.id]
  ssh_keys     = [hcloud_ssh_key.loginDeniz.id, hcloud_ssh_key.loginDenizWSL.id, hcloud_ssh_key.loginNico.id, hcloud_ssh_key.loginGoik.id]
  user_data    = local_file.user_data.content
  network {
    network_id = hcloud_network.pNet.id
    ip         = "10.0.1.20"
  }
}
```

Note that both `gateway` and `ip` must be the same IP.

And two internal servers:

```tf
resource "hcloud_server" "intern1" {
  name        = "intern1"
  image       = "debian-12"
  server_type = "cx22"
  location    = "nbg1"
  ssh_keys    = [hcloud_ssh_key.loginDeniz.id, hcloud_ssh_key.loginDenizWSL.id, hcloud_ssh_key.loginNico.id, hcloud_ssh_key.loginGoik.id]
  user_data   = local_file.user_data.content
  public_net {
    // disable public networking
    ipv4_enabled = false
    ipv6_enabled = false
  }
  network {
    // private network IP
    network_id = hcloud_network.pNet.id
    ip         = "10.0.1.21"
  }
}

resource "hcloud_server" "intern2" {
  name        = "intern2"
  image       = "debian-12"
  server_type = "cx22"
  location    = "nbg1"
  ssh_keys    = [hcloud_ssh_key.loginDeniz.id, hcloud_ssh_key.loginDenizWSL.id, hcloud_ssh_key.loginNico.id, hcloud_ssh_key.loginGoik.id]
  user_data   = local_file.user_data.content
  public_net {
    // disable public networking
    ipv4_enabled = false
    ipv6_enabled = false
  }
  network {
    // private network IP
    network_id = hcloud_network.pNet.id
    ip         = "10.0.1.22"
  }
}
```

To summarize we now changed our networking architecture to:

- A private network isolated from the greater internet
- A gateway server handling outside traffic
- 2 private servers that are only in our private network

## Benefits of this architecture

### Security Improvements

#### Network Isolation

By placing servers in a private network without public IPs, they're shielded from direct internet attacks. Only the gateway server (helloServer) is exposed, significantly reducing the attack surface.

#### Gateway Pattern

The gateway server acts as a controlled entry point, allowing you to implement centralized security controls like firewall rules, intrusion detection, and access logging in one place.

### Operational Benefits

#### Resource Optimization

Internal servers don't need public IPs (which can be limited or cost extra), while still maintaining internet access through the gateway.

#### Persistent Storage

The attached volume enables data persistence that survives server restarts or replacements—critical for databases, user uploads, or any data that must persist beyond the server's lifecycle.

#### Scalability

This architecture makes it easier to scale horizontally by adding more internal servers as needed without complicating your security model.

### Business Continuity

#### Data Resilience

By separating storage (the volume) from compute (the servers), you can recover or replace failed servers without data loss.

#### Network Redundancy

The foundation is laid for high-availability setups where internal services can be replicated across multiple servers.

## Adding an application level gateway

Currently the gateway doesn't allow internet access for the "intern" servers.
To change this we add a primary IP address to the server over which we can connect to the gateway and from the gateway to our private servers.
First we add a primary IP address to in our "main.tf":

```terraform
# Create primary IP address
resource "hcloud_primary_ip" "primary_ip" {
  name          = "primary_ip_test"
  datacenter    = "nbg1-dc3"
  type          = "ipv4"
  assignee_type = "server"
  auto_delete   = true
  labels = {
    "hallo" : "welt"
  }
}
```

Then we add the "primary_ip" to our "helloServer":
```terraform
# Create a server
resource "hcloud_server" "helloServer" {
    network_id = hcloud_network.pNet.id
    ip         = "10.0.1.20"
  }
  public_net {
    ipv4 = hcloud_primary_ip.primary_ip.id
  }
}
```
This now allows us to connect to our gateway and then to our intern resources, althought only if authforwarding is enabled.

**Note:**

To enable authforwarding on windows make sure of the following:

1. In your  ~/.ssh/config file, add the connection for which you want to enable authforwarding (either domain name or IP address)
```
Host example.com
    ForwardAgent yes
```

2. Make sure your ssh-agent is enabled. To check if it is run:

`Get-Service ssh-agent`

If the ssh-agent if either stopped or disabled run this command as administrator:

`Start-Service ssh-agent`


