# Create a Hetzner account
- Sign up at https://accounts.hetzner.com/signUp, optionally enable 2-factor authentication.
- No payment is required, but ID is needed for validation

# Setting up a Project space
- Share your Hetzner Account name (the registration e-mail) to your SDI course's group in [Illias](https://learn.mi.hdm-stuttgart.de/)
- Upon confirmation by your lecturer a Hetzner project space e.g. g01 corresponding to your group should be accessible after login.

# Task 1: Create your first server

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

# Task 2: Improve your server's security


