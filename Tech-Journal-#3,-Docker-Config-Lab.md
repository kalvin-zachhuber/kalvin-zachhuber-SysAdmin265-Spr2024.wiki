Kalvin Zachhuber 
Professor Eastman
SYS 265
2-18-2024

The overview of this lab was to configure our Ubuntu 20.04 server to display our wordpresswebpage as well as do a few other things. To start this lab we were tasked with doing the following: 
![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/1e4df3c6-0ef0-4820-a538-eb0952d79d63)
To do this first step, using netplan to configure a static IP address, I had to configure the following file using VI: 

vi /etc/netplan/00-install-config-yaml

and then insert the following: 

![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/ed169666-0f75-4b4c-abac-0d4ab2deba64)

I then applied this using: 

sudo netplan apply 

Moving on to the next task of updating the hostname was rather simple, I simply located the two files on UBUNTU which contained our hostname, and switched them to docker01-kalvin, and then manually updated the hostname by rebooting.

To join my domain, I created A records over server manager on AD01 for our new docker VM, and used realmd join to join our domain itself. Creating a user and disabling root SSH were similar to linux using the adduser command, with slightly different syntax for things like making that user a member of the sudo group rather than the wheel group. 

This beginning part was my most troublesome, and I found the rest of the lab to be quite easy, following our lab instructions found here:
https://docs.google.com/document/d/1YQ0W1t90P45j7zFtNXlgy7V4u-dKHVuQGuFB5HOHTv0/edit

Some common commands I found useful were: 

docker compose up / down -d : starts or disables your docker webpage
docker ps : shows currently running web pages 
docker-compose logs : shows logs from web page 
docker-compose pause : pauses webpages / environment




