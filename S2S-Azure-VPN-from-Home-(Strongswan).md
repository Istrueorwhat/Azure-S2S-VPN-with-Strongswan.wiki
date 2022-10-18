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
  * 1 Windows server 2016 with IIS

IIS is not completely necessary for VPN creation it is just to make the deployment practical having a separate Virtual Network inside azure to test the VPN from the Client machine on-premises accessing the web content. 

On-premises:
  * 1 ISP router with advanced settings (NAT required)
  * Linux machine (where to install StrongSwan)
  * Client machine

# Resource Creation

***
**NOTE: I am going to be using Azure Powershell this is also possible to be done with Azure CLI and Portal.**
***

## Step 1 (VNG creation)
I will start by creating the Virtual Network Gateway diagram side resources VNET/Subnet, VNG + PIP using Azure Powershell from [Sample](https://learn.microsoft.com/en-us/azure/vpn-gateway/scripts/vpn-gateway-sample-create-vpn-gateway-powershell), modified some variables to accommodate with our diagram IP ranges:


```
#Connect to Azure with powershell
Connect-AzAccount
# Declare variables
  $RG = "strongSwan"
  $Location = "North Europe"
  $VNetName  = "VPN-vnet"
  $FESubName = "default"
  $VNetPrefix1 = "10.0.0.0/16"
  $FESubPrefix = "10.0.0.0/24"
  $GWSubPrefix = "10.0.1.0/27"
  $GWName = "GW"
  $GWIPName = "GWPIP"

# Create a resource group
New-AzResourceGroup -Name $RG -Location $Location
# Create a virtual network
$virtualNetwork = New-AzVirtualNetwork `
  -ResourceGroupName $RG `
  -Location $Location `
  -Name $VNetName `
  -AddressPrefix $VNetPrefix1
# Create a subnet configuration
$subnetConfig = Add-AzVirtualNetworkSubnetConfig `
  -Name $FESubName `
  -AddressPrefix $FESubPrefix `
  -VirtualNetwork $virtualNetwork
# Set the subnet configuration for the virtual network
$virtualNetwork | Set-AzVirtualNetwork
# Add a gateway subnet
$vnet = Get-AzVirtualNetwork -ResourceGroupName $RG -Name $VNetName
Add-AzVirtualNetworkSubnetConfig -Name "GatewaySubnet" -AddressPrefix $GWSubPrefix -VirtualNetwork $vnet
# Set the subnet configuration for the virtual network
$vnet | Set-AzVirtualNetwork
# Request a public IP address
$gwpip= New-AzPublicIpAddress -Name $GWIPName -ResourceGroupName $RG -Location $Location -AllocationMethod Dynamic
# Create the gateway IP address configuration
$vnet = Get-AzVirtualNetwork -Name $VNetName -ResourceGroupName $RG
$subnet = Get-AzVirtualNetworkSubnetConfig -Name GatewaySubnet -VirtualNetwork $vnet
$gwipconfig = New-AzVirtualNetworkGatewayIpConfig -Name gwipconfig1 -SubnetId $subnet.Id -PublicIpAddressId $gwpip.Id
# Create the VPN gateway
New-AzVirtualNetworkGateway -Name $GWName -ResourceGroupName $RG `
-Location $Location -IpConfigurations $gwipconfig -GatewayType Vpn `
-VpnType RouteBased -GatewaySku VpnGw2
```
## Step 2 (Windows Server 2019 + IIS)

I will use the following Azure PowerShell script to create the Windows Server 2016 Datacenter and after creation, I invoke the command to install the IIS service. As you could see on the Script I am creating the VM with a public IP and allowing ports 80 (HTTP) and 3389 (RDP). This is only to test after creation as soon we have the S2S VPN we are going to be accessing the WEB over private IP.

```
# Declare variables
  $RG = "strongSwan"
  $VMname = "WebServer"
  $Location = "North Europe"
  $VNetName  = "WEB-vnet"
  $FESubName = "default"
  $VNetPrefix1 = "172.16.0.0/16"
  $FESubPrefix = "172.16.0.0/24"

# Create a virtual network
$virtualNetwork = New-AzVirtualNetwork `
  -ResourceGroupName $RG `
  -Location $Location `
  -Name $VNetName `
  -AddressPrefix $VNetPrefix1
# Create a subnet configuration
$subnetConfig = Add-AzVirtualNetworkSubnetConfig `
  -Name $FESubName `
  -AddressPrefix $FESubPrefix `
  -VirtualNetwork $virtualNetwork
# Set the subnet configuration for the virtual network
$virtualNetwork | Set-AzVirtualNetwork
#Create VM
New-AzVm `
    -ResourceGroupName $RG `
    -Name $VMname `
    -Location $Location `
    -VirtualNetworkName $VNetName `
    -SubnetName $FESubName `
    -SecurityGroupName 'myNetworkSecurityGroup' `
    -PublicIpAddressName 'myPublicIpAddress' `
    -OpenPorts 80,3389
```
While the script it is running it is going to pop up with the following window:

![Usercredentials](https://user-images.githubusercontent.com/63377227/196552076-e0fb3487-9560-40ff-9167-6c90cf2df0de.png)

You have to enter the _UserName_ and _Password_ for the admin user of the Web VM and save them you will need it if RDP is required.

As soon VM is created we have to run the following command on Powershell to install the IIS service for that we are going to RDP on the VM using the Public IP and run it on PowerShell as Admin, as soon finishes we could go and try to access the website over the public IP of the VM to make sure the Web server is running correctly:

```
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
```
![image](https://user-images.githubusercontent.com/63377227/196554934-0cad0dea-774f-42ac-acfe-4980eb0e0a38.png)

Open your preferred browser and navigate to `http://PublicIPofVM` should retrieve the default website of IIS as follow:

![image](https://user-images.githubusercontent.com/63377227/196555635-bb16378a-bb24-4b40-bdc7-449acd70aba1.png)

