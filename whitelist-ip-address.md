It is fairly common to receive emails that say something like:

`Please whitelist XXX.XX.XXX.XX for site <client_website>`

The pickup portal at <client_website> uses an IP whitelist to prevent access by unauthorized parties. Here is how to add a new IP address to that whitelist.

1. Log in to Cloudflare and select <client_website>

2. Go to Security -> WAF (Stands for Web Application Firewall)

[Image Reference Fig. 1]

3. Click on the Allow <client_website>-ips option

[Image Reference Fig. 2]

4. Go to manage lists and select Edit on whitelist_pickup_ips

[Image Reference Fig. 3]

5. Select Add Items and use the textboxes to add and save new IP addresses.

[Image Reference Fig. 4]

6. Notify the sender of the message that the change has been made.