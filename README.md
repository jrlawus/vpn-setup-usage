<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
 <img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/1dc15bba-fa93-450f-87b7-f42cc7dc418d" />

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

<p>In the text file you should take note of these three things as we move through the setup and usage:
<p>IP Address from personal computer:

<p>IP Address from within VM:

<p>IP Address using VPN within VM:
 
<p>Create a Resource Group
Create a Windows 10 Virtual Machine in another geographic location (try a different country - in this case, I chose Switzerland)
<img width="1456" height="956" alt="image" src="https://github.com/user-attachments/assets/10df6bfe-d16d-4641-a423-a7d2eae640f1" />


Select Windows 10 or 11 as the image
For VM size, going with 2vCPUs and 8GB should be okay
Input the account username and password (this what you will use to login to your VM once its been created)
Select Review + Create 
<img width="1457" height="960" alt="image" src="https://github.com/user-attachments/assets/33634a84-8b94-4da4-bf20-8abab325bdcc" />

Log into the VM with Remote Desktop using the IP address
<img width="1192" height="831" alt="image" src="https://github.com/user-attachments/assets/efba19d8-1799-43cb-bb01-14978ecb3069" />

Browse to https://whatismyipaddress.com/ and take note of ipv4 address in your original text file
<img width="1913" height="872" alt="image" src="https://github.com/user-attachments/assets/755c31e5-c17f-469c-9e7a-a55b392cdcd0" />
As you can see the IP address in this screenshot is different from the one at the beginning of this walkthrough

<p>(Sign up for ProtonVPN and test the VPN connection)
On your actual computer, sign up for the free version of Proton VPN https://account.protonvpn.com/signup?plan=free&language=en  
<img width="1917" height="1068" alt="image" src="https://github.com/user-attachments/assets/cc9f8879-11b0-4e2a-aa0e-4426b4b2ad06" />

Back within your VM, download the Proton VPN client
Login to the VPN (https://account.protonvpn.com/login) and choose a VPN server in yet another country (such as Japan)
<img width="1441" height="1012" alt="image" src="https://github.com/user-attachments/assets/5a1fbf3c-4c36-4e6a-b639-7bd847a763c6" />

Just for reference, on the protonVPN client it shows at the bottom what the IP address currently is without connecting to a VPN server.
<img width="1907" height="1117" alt="image" src="https://github.com/user-attachments/assets/e4e3253d-b3a4-4ff8-8513-5da084625ab8" />
Now, I will connect to the Albania server and see what happens to the IP address
<img width="1918" height="1051" alt="image" src="https://github.com/user-attachments/assets/7c8686b7-32e5-44e0-bf40-811cb711ca38" />

Next, Browse to https://whatismyipaddress.com/ and take note of this in the text file
<img width="1842" height="716" alt="image" src="https://github.com/user-attachments/assets/cff1bc57-ef4d-48f4-8b4d-0140fe2106cf" />

<p>Try browsing to Google, Disney, and/or Amazon and see if there is anything different about the sites in relation to the location of your VPN server. For example, the language or URL may be different
<img width="1917" height="746" alt="image" src="https://github.com/user-attachments/assets/2e64ed86-a726-47e3-96ea-dc6bc9b6be67" />
As you can see, the google homepage has changed to the Albanian language. It is as if your computer is in Albania now.

And that wraps up a walkthrough for setting up and using a VPN client
<br />
