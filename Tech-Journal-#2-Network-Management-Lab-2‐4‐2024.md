Kalvin Zachhuber
Professor Eastman
SYS 265
2-5-2024
SNMP And Network Management 

In this lab we enabled SNMP or simple network management protocol within pfsense to be able to query our other systems and monitor them, giving us information like the current system OS, users, system name and IP, as well as information about what that system uses to handle protocols: 
![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/ed6c6e4d-226c-4658-a0de-177637ab75ea)

The next Image is the SNMP Daemon setup page:
![image](https://github.com/kalvin-zachhuber/kalvin-zachhuber-SysAdmin265-Spr2024/assets/113249152/509e7c26-d11d-4cef-9a3d-2d26ff4b6d3f)

Configuring nmon was a little bit tricky for me, after using **sudo yum install net-snmp-utils** on my nmon machine (remotely accessing from mgmt), I was able to use the **snmpwalk -Os -c SYS265 -v2c fw01-kalvin system** SYS265 being my read community string from the Daemon 
fw01-kalvin being my firewall or the system I am monitoring 

Overall this lab taught me a lot more about managing workstations within our domain or even just workstations connected to us, other steps that were completed can be found on Lab Network Management google doc or Network Management lab doc
