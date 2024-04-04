``set interfaces ethernet eth0 address '10.0.17.115/24'
set interfaces ethernet eth0 description 'michael-WAN'

set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'michael-DMZ'

set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'michael-LAN'

set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
set service dns forwarding allow-from '172.16.50.0/29'

set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'

NAT Source from DMZ to WAN
set nat source rule 10 description 'NAT from DMZ-WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

NAT from MGMT to WAN
set nat source rule 30 description 'NAT from MGMT-WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'

NAT Source from LAN to WAN
set nat source rule 20 description 'NAT from LAN-WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'

NAT Destination from WAN to NGINX
set nat destination rule 10 description 'WAN HTTP to NGINX'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'

NAT Destination from WAN to Jump
set nat destination rule 20 description 'WAN to JUMP'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'

WAN-LAN
set firewall name WAN-LAN default-action 'drop'
set firewall name WAN-LAN enable-default-log

set firewall name WAN-LAN rule 1 action 'accept'
set firewall name WAN-LAN rule 1 state established 'enable'

WAN-DMZ
set firewall name WAN-DMZ default-action 'drop'
set firewall name WAN-DMZ enable-default-log

set firewall name WAN-DMZ rule 1 action 'accept'
set firewall name WAN-DMZ rule 1 state established 'enable'

set firewall name WAN-DMZ rule 10 action 'accept'
set firewall name WAN-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
set firewall name WAN-DMZ rule 10 destination address '172.16.50.3'
set firewall name WAN-DMZ rule 10 destination port '80'
set firewall name WAN-DMZ rule 10 protocol 'tcp'

set firewall name WAN-DMZ rule 20 action 'accept'
set firewall name WAN-DMZ rule 20 description 'Allow SSH from WAN to DMZ'
set firewall name WAN-DMZ rule 20 destination address '172.16.50.4'
set firewall name WAN-DMZ rule 20 destination port '22'
set firewall name WAN-DMZ rule 20 protocol 'tcp'

LAN-DMZ
set firewall name LAN-DMZ default-action 'drop'
set firewall name LAN-DMZ enable-default-log

set firewall name LAN-DMZ rule 1 action 'accept'
set firewall name LAN-DMZ rule 1 state established 'enable'

set firewall name LAN-DMZ rule 10 action 'accept'
set firewall name LAN-DMZ rule 10 description 'Allow HTTP from LAN-NGINX'
set firewall name LAN-DMZ rule 10 destination address '172.16.50.3'
set firewall name LAN-DMZ rule 10 destination port '80'
set firewall name LAN-DMZ rule 10 protocol 'tcp'

set firewall name LAN-DMZ rule 20 action 'accept'
set firewall name LAN-DMZ rule 20 description 'SSH MGMT01-DMZ'
set firewall name LAN-DMZ rule 20 destination address '172.16.50.0/29'
set firewall name LAN-DMZ rule 20 destination port '22'
set firewall name LAN-DMZ rule 20 protocol 'tcp'
set firewall name LAN-DMZ rule 20 source address '172.16.150.10'

LAN-WAN
set firewall name LAN-WAN default-action 'drop'
set firewall name LAN-WAN enable-default-log

set firewall name LAN-WAN rule 1 action 'accept'

DMZ-LAN
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'

set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'wazuh communications with wazuh server'
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 10 destination port '1514-1515'
set firewall name DMZ-to-LAN rule 10 protocol 'tcp'

DMZ-WAN
set firewall name DMZ-WAN default-action 'drop'
set firewall name DMZ-WAN enable-default-log

set firewall name DMZ-WAN rule 1 action 'accept'
set firewall name DMZ-WAN rule 1 state established 'enable'

for nginx
set firewall name DMZ-to-WAN rule 999 action 'accept'
set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'


