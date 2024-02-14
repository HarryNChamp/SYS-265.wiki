Topics of the lab:
TCPDUMPING
SNMPWALK
SNMP SETUP
REMOTE ACCESS

Community string: public

to add a user to sudo privileges, do: usermod -aG wheel [username]

To get rid of root login
#vi /etc/ssh/sshd_config
Switch "Yes" to "No" and uncomment out the "Root Login" section

To snmpwalk, type : snmpwalk -Os -c (community string) -v2c (target)

snmpwalk requires proper snmp setup, you can do this via the roles and features method on the management box

To add remote services, just simply go through the installer on your management box and add them through there. 

When TCP dumping, make sure that have what your listening for sending data towards the listening box.

IP ADDRESSES DO MATTER!!!

