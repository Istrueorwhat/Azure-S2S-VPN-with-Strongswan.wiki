# Why StrongSwan?
***
I had become in a dilemma about how to test Azure VPN in an S2S way instead of vnet to vnet in order to be as much as possible to the real business topology and really often used VPN connections to Microsoft cloud with the purpose of the Hybrid topologies.

The big challenge with this setup is normally regular people don't have a Home router with a VPN feature or even it is not possible to enable NAT/IP Forwarding (This is going to be required for this guide, if you don't have it you may want to contact your ISP provider in order to get a most recent or advanced Router).

Fortunately digging into different contents over the internet I have found the strongSwan software which is a multiplatform IPsec-Based implementation and most importantly it is open source. Check out more about it [here](https://www.strongswan.org/). Remember this is not the only software available for this purpose there is also Openswan or Libreswan however which also may work with S2S connection to Azure.

**NOTE: Establishing a VPN connection over the public internet is not a best practice for business purposes and Microsoft also offers ExpressRoute. 
Learn more about it [here](https://azure.microsoft.com/es-es/products/expressroute/#overview).**  

So this is what this wiki is meant to explain a whole step by step on how to set up an S2S VPN connection from home with strongSwan to Azure  Virtual Network Gateway.
***
# Topology
![image](https://user-images.githubusercontent.com/63377227/196542477-b8a702dd-1fc2-42a4-aefb-bc4b658932a8.png)

## Resource Summary
Azure:
  * 2 x Virtual networks (Virtual Network Gateway VNET/Subnet && Web VNET/Subnet)
  * 1 Virtual network gateway + PIP (Public IP)
  * 1 Windows server 2019 with IIS  

On-premises:
  * 1 ISP router with advanced settings (NAT required)
  * Linux machine (where to install StrongSwan)
  * Client machine

# Resource Creation

