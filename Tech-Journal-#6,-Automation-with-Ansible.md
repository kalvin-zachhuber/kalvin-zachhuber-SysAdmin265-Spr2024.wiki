Kalvin Zachhuber
Professor Eastman
SYS-265
3-24-2024

We started this lab by first configuring out ansible and controller VM's networking, by editing the /etc/netplan/*.yaml file on our controller machine, and the **nmtui** command on our ansibles to fit our needs with appropriate IP's and subnets, as well as renamed each of our machines used the **hostname** command, or editing within nmtui.

to install ansible on our controller machine we used the following command: **sudo apt install ansible sshpass python3-paramiko**

We also ensured that our windows machines were able to be accessed via SSH, and we did this by first enabling windows auto update by going to: task manager >> more details >> services >> and then enabling the windows auto update service. After this we were able to run the following commands within a windows administrator PowerShell and enable OpenSSH.

![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/d1e7e9e5-ded1-464f-9d71-fe9a584645ee)

To then ensure that our ansible machines were operating in powershell instead of a default command terminal after ssh, we ran the following commands to set Powershell as our default terminal. 

![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/195c79ac-55f4-4bac-a64f-d8b5257150ee)


The main purpose of this lab was to learn about automation using ansible, and how to make changes to many devices using the ansible playbooks, to start, we made our inventory.txt file to show which machines would be altered by what, in the image below we can see different machines belong to different groups, EX= windows machine underneath the [windows] group header.

![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/1402ae4b-7851-41ac-b88c-59e08205a0be)

Below are examples of a few of my playbooks I ran / created throughout this lab. The first being one to install Nginx, the second to install Chocolatey, and the third being my windows software to work in collaboration with chocolatey

![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/b88dcc4e-5788-4678-9cd0-59feae67c8c6)

![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/a512a60e-b7f7-4b58-9071-c111bdae23e8)

![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/8849a2e3-5912-4dff-b093-d7eeb0cf98b8)

[Link to Lab Document](https://docs.google.com/document/d/1-u8_N5nHMSmyXe9ZNLX6zxYon4WXxQjeyp0wT7TuJeI/edit)

[Link To My Submission](https://docs.google.com/document/d/1cJtFG01N-IRLCZRWZwci6eiScBkQUPJwAT_ghhkTsnU/edit)








