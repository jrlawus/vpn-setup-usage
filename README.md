<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Setting up & using a VPN (Azure)</h1>
This tutorial outlines the implementation of a VPN server within Azure Virtual Machines.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: Azure Virtual Machines, Wireshark, and Network Security Groups](https://www.youtube.com)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Proton VPN client
- Various Command-Line Tools
- Various Network Protocols (SSH, RDH, DNS, HTTP/S, ICMP)
- Wireshark (Protocol Analyzer)

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)
- Ubuntu Server 20.04

<h2>High-Level Steps</h2>

- Step 1
- Step 2
- Step 3
- Step 4

<h2>Actions and Observations</h2>

<p>
(Create Virtual Machine in Azure)
<p>Browse to https://whatismyipaddress.com/ (within your own PC/Mac) 
<img width="1915" height="1142" alt="image" src="https://github.com/user-attachments/assets/3cd6348f-d3aa-4a60-8810-fd11dc5d3245" />

<p>In the text file you should take note of these three things:
<p>IP Address from personal computer:

<p>IP Address from within VM:

<p>IP Address using VPN within VM:
 
<p>Create a Resource Group
Create a Windows 10 Virtual Machine in another geographic location (try a different country)
Log into the VM with Remote Desktop
Browse to https://whatismyipaddress.com/ and take note of this in a text file

<p>(Sign up for ProtonVPN and test the VPN connection)
On your actual computer, sign up for the free version of Proton VPN https://account.protonvpn.com/signup?plan=free&language=en  

Back within your VM, download the Proton VPN client

Login to the VPN (https://account.protonvpn.com/login) and choose a VPN server in yet another country (such as Japan)

Browse to https://whatismyipaddress.com/  and take note of this in a text file
<p>Try browsing to Google, Disney, and/or Amazon and see if there is anything different about the sites in relation to the location of your VPN server. For example, the language or URL may be different

<br />
