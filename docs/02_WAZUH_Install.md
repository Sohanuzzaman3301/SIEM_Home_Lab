Quick Start Install for central components
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a

problem faced 

there was apache2 running on port 443 

I disabled that from by editing  

sudo nano /etc/apache2/ports.conf 

![Screenshot From 2026-07-20 13-47-41.png](/home/prime/Pictures/Screenshots/Screenshot%20From%202026-07-20%2013-47-41.png)

sudo systemctl restart apache2

we can see the password after the installation script finishes

![](/home/prime/.config/marktext/images/2026-07-20-23-52-23-image.png)

default dashboard

![](/home/prime/.config/marktext/images/2026-07-21-00-14-34-image.png)
