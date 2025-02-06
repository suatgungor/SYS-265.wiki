SNMP which stands for Simple Network Management Protocol is an internet standard protocol that is used to monitor and manage network devices which include servers swtihes routers and firewalls it runs in the UDP port 161 and it allows remote querying and configuration of network components.
some key components are SNMP manager SNMP AGENT MIB Community STrings Setting Up SNMP on Various Systems
Installed SNMP Service on AD01 using Server Manager.
Configured SNMP properties to accept packets only from nmon01 and use the SYS265 community string.
Verified SNMP service status using Get-Service SNMP and ensured UDP port 161 was open using netstat -ano | findstr :161.
Querying SNMP Data
Used snmpwalk on nmon01 to query AD01 and Web01:
snmpwalk -Os -c SYS265 -v2c ad01.suat.local | wc -l
Initially, it failed due to firewall rules and misconfiguration.
After fixing the SNMP security properties and firewall settings, we successfully retrieved 12,001 SNMP entries from AD01.
Ran tcpdump on web01 to listen on UDP port 161:
tcpdump -i ens192 port 161 -nn -A -c 10
This showed that SNMP queries are sent in clear text, including the community string "SYS265".
Highlighted security concerns when using SNMPv2c instead of SNMPv3, which encrypts traffic.
Issue: SNMPv1 and SNMPv2c send data in clear text, making it vulnerable to packet sniffing.
Solution: Use SNMPv3, which provides encryption (AES/DES) and authentication mechanisms.