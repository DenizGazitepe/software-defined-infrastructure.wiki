# Enhancing your web server
For the SDI lecture, a single DNS server is provided under "ns1.sdi.hdm-stuttgart.cloud".
Each group has one subdomain corresponding to their group number, ours is g06.sdi.hdm-stuttgart.cloud.

To add our subdomain to our server we also need the subdomain specific hmac-key, you can find your groups hmac-key in the "resources" folder of your group in [Illias](https://learn.mi.hdm-stuttgart.de/).

## Adding a DNS address
To add the DNS name to our server, we need to enter the following lines in the terminal of our server:
```
export hmac-sha512:g06.key:HK/M/izmpv...
$ nsupdate -y $HMAC
> server ns1.sdi.hdm-stuttgart.cloud
> update add www.g06.sdi.hdm-stuttgart.cloud 10 A 138.199.207.20
> send
> quit
```
Next, verify that the DNS propagation is working:
```
$ dig @ns1.sdi.hdm-stuttgart.cloud -y $HMAC -t AXFR g06.sdi.hdm-stuttgart.cloud 
```
To also add a TLS (https) address, we followed the guide [How to Secure Nginx with Let's Encrypt on Debian 11](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-debian-11)
