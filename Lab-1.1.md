VYOS set hostname
configure
set system host-name fw1-[ ] 
commit
save
exit 
------------------------------------------------
VYOS interface description
configure
set interfaces ethernet eth0 description SEC350-WAN
commit
save
exit
---------------------------------------------------
VYOS static ip
set interfaces ethernet ethX address IPADDRESS/MASK
------------------------------------------------------
VYOS dns
set protocols static route 0.0.0.0/0 next-hop [gateway]
set system name-server [ip used in gateway above]
------------------------------------------------------------------
new sudo user

adduser [name]
passwd [name]
usermod -aG wheel [name]
--------------------------------------------------------------------
firewall add port

sudo firewall-cmd --zone=public --add-port=[port #]/[tcp/udp] --permanent
--------------------------------------------------------------------------------------------------
