# Volumes

## Auto mounting a volume

To add a volume to our server we can simply at a new resource to the "main.tf"

```terraform
resource "hcloud_volume" "volume01" {
  name      = "volume1"
  size      = 10
  server_id = hcloud_server.helloServer.id
  automount = true
  format    = "xfs"
}
```

We can also add these lines to "output.tf", to get information about the volume ID on creation.

```terraform
output "volume_id" {
 value = hcloud_volume.volume01.id
 description = "The volume's id"
}
```

## Mount point's name specification

Since we might want to attach an already existing volume to the server, its better to create server and volume seperatly and attach the volume at server creation.
For this the location of the volume and server need to be the same so we also need to set the location for the volume.

```terraform
resource "hcloud_volume" "volume01" {
  name = "volume1"
  location = "nbg1"
  size = 10
  automount = false
  format = "xfs"
}
```

Before the volume can be mounted the server needs to be created so the server resource needs to be above the "hcloud_volume_attachment" resource:

```terraform
# Create a server
resource "hcloud_server" "helloServer" {
  name         = "hello"
  image        = "debian-12"
  server_type  = "cx22"
  location = "nbg1"
  firewall_ids = [hcloud_firewall.sshFw.id]
  ssh_keys     = [hcloud_ssh_key.loginDeniz.id, hcloud_ssh_key.loginNico.id, hcloud_ssh_key.loginGoik.id]
  user_data    = local_file.user_data.content
}

resource "hcloud_volume_attachment" "main" {
  volume_id=hcloud_volume.volume01.id
  server_id=hcloud_server.helloServer.id
}
```

**Note:**

Up until now you might have used "datacenter" for the location of the server, but due to some quirks you have to use the "location" argument instead now. The reason for that is:

- Volume and Server need to be in the same location
- Volume only has a location argument and the corresponding "datacenter" argument can't be used with that even thou there is only one datacenter at each location
- For server the "datacenter" and "location" argument are mutually exclusive

To mount the volume to our server we also need to run a few commands.
Since we don't want to type them each time we create a server, we add them to the "runcmd" section of the "userData.yml" template file.

```yaml
  - echo
  - `/bin/ls /dev/disk/by-id/*${volume_id}`
  - /vol01 xfs discard,nofail,defaults 0 0 >> /etc/fstab
  - systemctl daemon-reload
```
