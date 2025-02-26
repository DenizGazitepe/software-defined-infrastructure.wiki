In this part you'll transfer your current DNS configuration to a dedicated MI nameserver nssdi.mi.hdm-stuttgart.de. This one being connected to the global DNS system allows for publishing your records worldwide.
- One subdomain per group e.g. g03.sdi.hdm-stuttgart.cloud corresponding to group 3.
-Zone edits require a subdomain specific hmac secret key being provided as dnsupdate.sec file in your personal group entry on [Illias](https://learn.mi.hdm-stuttgart.de/)

# Querying DNS by zone transfer
