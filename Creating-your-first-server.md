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