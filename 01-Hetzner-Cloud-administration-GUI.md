# Create a Hetzner account
- Sign up at https://accounts.hetzner.com/signUp, optionally enable 2-factor authentication.
- No payment is required, but ID is needed for validation

# Setting up a Project space
- Share your Hetzner Account name (the registration e-mail) to your SDI course's group in [Illias](https://learn.mi.hdm-stuttgart.de/)
- Upon confirmation by your lecturer a Hetzner project space e.g. g01 corresponding to your group should be accessible after login.

# Creating the first server

1. Go to [https://www.hetzner.com](https://www.hetzner.com/) in your browser of choice.
2. Login to your account
3. Click at the top right on the square drop down menu
	1. Select Cloud
	2. Select your project (g0x)
4. Select the "Servers" tab on the left and click "Add Server"
5. Select the following options:
	- Location: Falkenstein/Nürnberg
	- Image: Debian
	- Type: Shared vCPU / x86 (Intel/AMD) / CX22
	- SSH Keys: Can be omitted for now
	- Enter a name of your choice in under the last entry and click “Create & Buy now”
6. Click on the Server and go to the "Rescue" tab
7. Click "Reset Root Password" and copy the generated password
8. Open a console window hitting the “>_” symbol at the upper right. Enter “root” for login, press enter, then paste the previously generated password. Press enter again. You should see a “#” prompt indicating successful login.
9. You can now play around with it
10. Once you are finished don't forget to delete your server to avoid uneccessary costs.
    To do that, go to the "Server" tab again, click on the 3 dots on the right of the server and select "delete". Enter the name of your server and press the delete server button.

# Current server security flaws

- No automatic updates, and installation images are often outdated
- Password based logins being notoriously prone to attacks.
- There is no firewall yet restricting network access. Insecurely configured supplementary software components e.g. database servers may lead to disaster

Solutions:
- Use ssh-keys for login
- Configure a [centrelized firewall](https://docs.hetzner.com/cloud/firewalls)

# Creating an ssh key pair
Open a shell and type:
`ssh-keygen -t ed25519`
This creates ssh key pair (usally in the folder "user/.ssh")
Optionally you can enter a passphrase for the key.
Your terminal should look something like this now:

![SSH-keygen](https://github.com/user-attachments/assets/892e85d2-2cf2-4b51-8a1f-c73dc50da898)

It is important that the file is actually named 'id_ed25519' otherwise the key might not be found later when we try to use it to connect to the server. 

Afterwards create in the '.ssh' folder a .txt-file 'known_hosts', on a linux system you can just use the commands:
`cd/ .ssh`
`touch known_hosts`

In your '.ssh' folder you should now find:
1. Your private key (id_ed25519)
2. Your public key (id_ed25519.pub)
3. Your 'known-hosts' file

# Improve the server's security
1. Go to the "Firewalls" tab on the left and create a firewall with the two default rules:
- TCP, Port 22 (this opens the port for ssh-connections)
- ICMP
2. Go to the "Security" tab, add your public ssh key (copy and paste the text from the id_ed25519.pub file) and insert a name.
3. Follow the steps from Task 1 again to create a server, but this time select your newly create firewall and ssh-keys.
4. To test if everything work correctly, click on the "Server" tab and copy the public IP (you can just click it). The try to ping your server over the terminal:
`ping (your-public-ip-here)`
If your server is reachable, the output should look like this:

$ ping 167.235.54.109
PING 167.235.54.109 (167.235.54.109) 56(84) bytes of data.
64 bytes from 167.235.54.109: icmp_seq=1 ttl=54 time=13.2 ms
64 bytes from 167.235.54.109: icmp_seq=2 ttl=54 time=12.3 ms
^C
--- 167.235.54.109 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 12.325/12.749/13.173/0.424 ms

5. Next try to connect per ssh to your server:
`ssh root@(your-public-ip-here)`
You might get asked if you trust the connection and want to add it to your known_hosts, you can just accept and continue.
Afterwards your console should look like this:
```
ssh root@138.199.207.20
The authenticity of host '138.199.207.20 (138.199.207.20)' can't be established.
ED25519 key fingerprint is SHA256:z0Ry7z6yJIQHRDe0sK+KjXry8LJuJWD3RE6z1QlpW3A.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
yes
Warning: Permanently added '138.199.207.20' (ED25519) to the list of known hosts.
Linux hello 6.1.0-31-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.128-1 (2025-02-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
root@hello:~$
```
6. You are now connected to your server, try to update and reboot it via:
`apt update && apt upgrade`

7. Afterwards install nginx and check for running processes:
`apt install nginx`
`systemctl status nginx`

8. Use [wget](https://linux.die.net/man/1/wget) for locally accessing http://167.235.54.109 verifying HTTP(port 80) accessibility from your host machine:
`wget -O - http://167.235.54.109`

9. Try accessing http://167.235.54.109 via a browser. This external connection fails although accessing it locally in 8. worked. What might be the reason for this behavior?

10. Modify your firewall adding an inbound HTTP traffic rule and try again accessing http://167.235.54.109 in your browser.

11. Once you are done again, don't forget to delete the server