# Working on Cloud-init

Currently with terraform, we can only create servers from an (possibly outdated) image with default settings.
To change that we use cloud-init.

## Creating a template

To run commands on server creation we create a cloud-config file, "userData.yml".

userData.yml:

```yaml
#cloud-config
packages:
  - nginx
runcmd:
  - systemctl enable nginx
  - rm /var/www/html/*
  - >
    echo "I'm Nginx @ $(dig -4 TXT +short o-o.myaddr.l.google.com @ns1.google.com) 
    created $(date -u)" >> /var/www/html/index.html
  - systemctl restart ssh
```

Next we need to reference the template file in our "main.tf", so we add this line to the "helloServer" resource:
`user_data    = file("userData.yml")`

On server creation the commands from the "userData.yml" get now executed, in our case we install nginx.
To verify you can login via the terminal and run `systemctl status nginx`, as we did in [improving the server's security](https://github.com/DenizGazitepe/software-defined-infrastructure/wiki/01-Hetzner-Cloud-administration-GUI#improve-the-servers-security).

Note: Connecting via browser would still fail here since we didn't add port 80 to our firewall rules.

## Managing access

Currently we allow access to people with the correct ssh-key but we don't disallow password login yet.
To change that we add a user "devops" to our "userData.yml".

```yaml
#cloud-config
write_files:
 - content: |
    AllowUsers ${loginUser}
    PasswordAuthentication no
    PermitRootLogin no
    ChallengeResponseAuthentication no
    UsePAM yes
   path: /etc/ssh/sshd_config.d/restrict-ssh.conf
   permissions: '0644'
users:
 - name: ${loginUser}
   groups: sudo
   shell: /bin/bash
   sudo: ALL=(ALL) NOPASSWD:ALL
   ssh_authorized_keys:
    - ${public_key_deniz}
    - ${public_key_nico}
    - ${public_key_goik}
packages:
  - nginx
runcmd:
  - systemctl enable nginx
  - rm /var/www/html/*
  - >
    echo "I'm Nginx @ $(dig -4 TXT +short o-o.myaddr.l.google.com @ns1.google.com) 
    created $(date -u)" >> /var/www/html/index.html
  - systemctl restart ssh
```

Next we create two new folders in our project, "gen" and "tpl".

- Move the "userData.yml" into the "tpl" folder.
- Create a new resource in "main.tf"

```tf
resource "local_file" "user_data" {
  content = templatefile("tpl/userData.yml", {
    loginUser       = "devops"
    public_key_deniz = hcloud_ssh_key.loginDeniz.public_key 
    public_key_nico = hcloud_ssh_key.loginNico.public_key
    public_key_goik = hcloud_ssh_key.loginGoik.public_key
  })
  filename = "gen/userData.yml"
}
```

And then change the user_data reference in the "helloServer":
`user_data    = local_file.user_data.content`

Now a local userData.yml file gets created when terraform apply is run.

When re-creating the server with our current cloud-init template we get the following error when running `ssh devops@138.199.207.20`

```txt
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
```

This error occurs because each time we recreate the server, it generates a new SSH host key. Since we're connecting to the same IP address but with a different host key, SSH warns us about the mismatch with the previously stored key in our local `known_hosts` file.

To prevent this we can generate a new `"local_file"` resource containing the known hosts for our SSH keys:

```tf
resource "local_file" "known_hosts" {
  content         = "${hcloud_server.helloServer.ipv4_address} ${tls_private_key.host.public_key_openssh}"
  filename        = "gen/known_hosts"
  file_permission = "644"
}
```

Then create a shell script to instruct the created server to use the generated known hosts file:

```tf
resource "local_file" "ssh_script" {
  content = templatefile("tpl/ssh.sh", {
    ip = hcloud_server.helloServer.ipv4_address
  })
  filename        = "bin/ssh"
  file_permission = "700"
  depends_on      = [local_file.known_hosts]
}
```

```bash
#!/usr/bin/env bash

GEN_DIR=$(dirname "$0")/../gen

ssh -o UserKnownHostsFile= \
    "$GEN_DIR/known_hosts" devops@${ip} "$@"
```
