Kalvin Zachhuber
Professor Eastman
SYS 265
3-4-2024

In this lab, we installed git on a few of our different operating systems, and used the git push / pull commands to update our github repository. We also created a linux SSH script to create users, modify their priv's, and allow for pass wordless SSH entry into our docker box.  
[A Link to the Lab Document can be found here](https://docs.google.com/document/d/176E9qV5ATZUmTuecYhRnYv5pcclOCEr5azYrKEeFr98/edit)

[A Link to my Submission can be found here](https://docs.google.com/document/d/1boxPmbqZboHKVp4p92GUxU0a8_OmN3ppZnN6qhkcVDU/edit)

Some key things to note include:
* USE A GENERATED TOKEN TO ACCESS GITHUB INSTEAD OF PASSWORD
* BE SURE TO USE git add. git commit -m BEFORE ATTEMPTING TO PUSH A FILE
* MAKE SURE TO GIT PULL EACH TIME YOU UPDATE YOUR REPOSITORY TO ENSURE SYNCH

Default Syntax for what would be in an SSH securing script
![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/2320e27f-326f-41db-8591-486c3b59939d)

We used our generated public key, or id_rsa.pub to allow any user who had access to this key to be allowed SSH privilege's into our docker box. Using our script, we can streamline the process of adding in new accounts and since our script pulls our pub key and places it into the new users known keys, they are given proper sign in privilege's. 

Screenshots of commands used to create our pub key
![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/ea969876-19f8-43d0-bc7e-845646e5706e)



