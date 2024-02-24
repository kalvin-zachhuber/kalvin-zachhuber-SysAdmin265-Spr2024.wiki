Kalvin Zachhuber
Professor Eastman
SYS 265
2-24-2024

To begin, this lab was similar to our docker project, in the fact that it begins with finding an image to pull from the docker repository. I chose to create an NGINX web page. The easiest way to find a project to begin, is by checking the following github repository, which contains instructions on how to create the compose file and more for many different kinds of docker projects. [LINK HERE](https://github.com/docker/awesome-compose/tree/master/)

Below are the steps I took as well as screenshots of my files for running my NGINX web server.

To start, create a directory for the compose file to later be added to using:
mkdir ~/demo-name
cd ~/demo-name

We then create the application folder to serve as our root document folder: 
mkdir app
cd app

Next, we create our index.html inside of this directory, to serve as our default page information
screenshot of my file:
![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/3a6d8a0c-8861-492f-9f0e-cbfcb5e11eaf)

We then make our docker-compose.yml file in the same location 
screenshot of my file
![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/26484875-19b1-4c33-bd09-cb5e5096e79b)

Finally, we create our web page and pull our image using:
docker-compose up -d

We can then access our web page using the port we specified in our docker-compose file to access our web image.

![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/4d0f24f7-5464-433c-8634-5a708a83c5b9)

