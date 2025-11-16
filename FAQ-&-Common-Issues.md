Frequently asked questions and common issues.

# FAQ

## How can I check if the server is working?

First of all check if the server logs are fine. If no errors are shown, try connecting to your server IP or, if you're using you PC as server, use `127.0.0.1`.

## How can I check if users can connect to the server?

The first way to check this is asking one of your friends to connect to your server using you public IP. You can search “What's my public IP” on google and use any website that shows you IP.
The second way is to use [this website (https://portchecker.co/)](https://portchecker.co/) to check if the server port is open. Use your public IP and the port you used on the “3. Create the server” part of the “How to use” guide. If it shows that's open, probably users can connect to the server. If don't, check your router's port forwarding and your firewall to open it correctly.

# Common Issues

## I can't connect to the server!

First of all check if the server is working by checking the server logs. If it's not working, fix the issue shown in the logs and, if it's working fine, use [this website (https://portchecker.co/)](https://portchecker.co/) to see if your server port is open. If it's not open, check your router's port forwarding and your firewall to open it correctly and, if it's working fine, then probably you are not on the server whitelist so, connect to the server console and execute `/whitelist add YourGameUserbname`.