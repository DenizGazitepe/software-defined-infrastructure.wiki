# Working on Cloud-init
Currently with terraform, we can only create servers from an (possibly outdated) image with default settings.
To change that we use cloud-init.

## Creating a template
First we add a folder named "tpl" for our templates in our project.
In the new folder we create "userData.yml"

```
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
`user_data = file("tpl/userData.yml")`

On server creation the commands from the "userData.yml" get now executed, in our case we install nginx.
To verify you can login via the terminal and run `systemctl status nginx`, as we did in [improving the server's security](https://github.com/DenizGazitepe/software-defined-infrastructure/wiki/01-Hetzner-Cloud-administration-GUI#improve-the-servers-security).
Note:Connecting via browser would still fail here since we didn't add port 80 to our firewall rules.

## Managing access
Currently we allow access to people with the correct ssh-key but we don't disallow password login yet.
To change that we add a user "devops" to our "userData.yml".

```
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
