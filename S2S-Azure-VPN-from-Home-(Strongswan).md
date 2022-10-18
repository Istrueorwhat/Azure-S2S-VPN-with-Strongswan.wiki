# S2S Azure VPN from Home (Strongswan)
***
I had become over a dilemma about how to test Azure VPN in a S2S way instead of vnet to vnet in order to be as much as possible near to the real business topology and really often used VPN connections to Microsoft cloud with the purpose of the Hybrid topologies.

The big challenge on this set up it is normally regular people doesn't have a Home router with VPN feature or even it is not possible to enable NAT/IP Forwarding (This is going to be required for this guide, if don't have it you may want to contact your ISP provider in order to ger a most recent or advanced Router).

Fortunately digging in to different contents over the internet I have found the trongSwan software which is a multiplatform IPSEC implementation and most important it is open source. Check more about [here](https://www.strongswan.org/).

So this is what this wiki it is mean to explain a full step by step on how to set up a S2S VPN connection from home with strongSwan to Azure  Virtual Network Gateway.
***
## Requirements