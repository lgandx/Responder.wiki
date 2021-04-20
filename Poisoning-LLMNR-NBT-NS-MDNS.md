# Responder's Poisoners

Responder has several poisoners listening and effectively poisoning any target issuing lookup.

* NetBIOS Name Service (NBT-NS): Windows uses NetBIOS name service to locate a workstation/server not found in either /etc/hosts and via DNS. Maximum query length is 16 chars (NetBIOS name) which is followed by a name suffix used to identify the type of service requested (server, workstations, etc). All queries are sent broadcast, anyone with an answer can respond and resolve the query. This protocol dates from 1984 and is still in use by default on all Windows version.

* Link-Local Multicast Name Resolution (LLMNR): Introduced in 2006 in Windows Vista, this multicast protocol is used to resolve local names with no TLD such as "ThisIsALongerNameThanSixteenChars". Anyone with an answer can respond and resolve the query.

* Multicast DNS (MDNS): First implemented in Apple Bonjour and then most linux distribution, it finally made its way to Windows 10. This protocol is very similar to LLMNR, but it resolves local name with a .local TLD.

<p align="center"><img src="https://i.postimg.cc/X7Jjvb63/LLMNR-NBT-Poisoning-01.png" /></p>
