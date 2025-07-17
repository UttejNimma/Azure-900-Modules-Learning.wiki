# Describe Azure Virtual Machines (VM's):
With Azure Virtual Machines (VMs), you can create and use VMs in the cloud. VMs provide infrastructure as a service (IaaS) in the form of a virtualized server and can be used in many ways. Just like a physical computer, you can customize all of the software running on your VM.
VMs are an ideal choice when you need: 
* Total control over the operating system (OS).
* The ability to run custom software.
* To use custom hosting configurations.

## Scale VMs in Azure:
###  1.Virtual Machine Scale sets:
Virtual machine scale sets let you create and manage a group of identical, load-balanced VMs.Scale sets allow you to centrally manage, configure, and update a large number of VMs in minutes. The number of VM instances can automatically increase or decrease in response to demand, or you can set it to scale based on a defined schedule. Virtual machine scale sets also automatically deploy a load balancer to make sure that your resources are being used efficiently. With virtual machine scale sets, you can build large-scale services for areas such as compute, big data, and container workloads.
### 2.Virtual machine availability sets:
Availability sets are designed to ensure that VMs stagger updates and have varied power and network connectivity, preventing you from losing all your VMs with a single network or power failure.
Availability accomplish these objectives by grouping VMs in two ways: update domain and fault domain.
Update domain: The update domain groups VMs that can be rebooted at the same time. This setup allows you to apply updates while knowing that only one update domain grouping is offline at a time. All of the machines in one update domain update. An update group going through the update process is given a 30-minute time to recover before maintenance on the next update domain starts.

Fault domain: The fault domain groups your VMs by common power source and network switch. By default, an availability set splits your VMs across up to three fault domains. This helps protect against a physical power or networking failure by having VMs in different fault domains (thus being connected to different power and networking resources).

CREATING VIRTUAL MACHINE:
Steps to create an virtual machine in Azure portal:
1.Go to the Azure Portal and sign in.
2.Select “Create a resource” > Compute > Virtual Machine.
3.Configure Basics:
Subscription and Resource Group.
VM Name, Region, Availability options.
Choose OS image (e.g., Windows/Linux).
Select size (based on CPU/RAM).
Set admin username and password/SSH key.
4.Configure Disks (OS and optional data disks).
5.Set up Networking (choose or create virtual network, subnet, public IP).
6.Review + Create and hit Create.

Azure Virtual Desktop :
Another type of virtual machine is the Azure Virtual Desktop. Azure Virtual Desktop is a desktop and application virtualization service that runs on the cloud. It enables you to use a cloud-hosted version of Windows from any location. Azure Virtual Desktop works across devices and operating systems, and works with apps that you can use to access remote desktops or most modern browsers.

# Azure Containers :
Containers are a virtualization environment. Much like running multiple virtual machines on a single physical host, you can run multiple containers on a single physical or virtual host. Unlike virtual machines, you don't manage the operating system for a container. Containers are lightweight and designed to be created, scaled out, and stopped dynamically. It's possible to create and deploy virtual machines as application demand increases, but containers are a lighter weight, more agile method. Containers are designed to allow you to respond to changes on demand. With containers, you can quickly restart if there's a crash or hardware interruption. One of the most popular container engines is Docker, and Azure supports Docker.

## Azure Container Instances
Azure Container Instances offer the fastest and simplest way to run a container in Azure; without having to manage any virtual machines or adopt any additional services. Azure Container Instances are a platform as a service (PaaS) offering. Azure Container Instances allow you to upload your containers and then the service runs the containers for you.

## Azure Container Apps
Azure Container Apps are similar in many ways to a container instance. They allow you to get up and running right away, they remove the container management piece, and they're a PaaS offering. Container Apps have extra benefits such as the ability to incorporate load balancing and scaling. These other functions allow you to be more elastic in your design.

## Azure Kubernetes Service
Azure Kubernetes Service (AKS) is a container orchestration service. An orchestration service manages the lifecycle of containers. When you're deploying a fleet of containers, AKS can make fleet management simpler and more efficient.

# Describe Azure functions
Azure Functions is an event-driven, serverless compute option that doesn’t require maintaining virtual machines or containers. If you build an app using VMs or containers, those resources have to be “running” in order for your app to function. With Azure Functions, an event wakes the function, alleviating the need to keep resources provisioned when there are no events.Functions are commonly used when you need to perform work in response to an event (often via a REST request), timer, or message from another Azure service, and when that work can be completed quickly, within seconds or less.

# Azure App Service
App Service enables you to build and host web apps, background jobs, mobile back-ends, and RESTful APIs in the programming language of your choice without managing infrastructure. It offers automatic scaling and high availability. App Service supports Windows and Linux. It enables automated deployments from GitHub, Azure DevOps, or any Git repo to support a continuous deployment model.
Azure App Service is a robust hosting option that you can use to host your apps in Azure. Azure App Service lets you focus on building and maintaining your app, and Azure focuses on keeping the environment up and running.
## Types of app services
With App Service, you can host most common app service styles like:
1. Web apps
2. API apps
3. WebJobs
4. Mobile apps

# Describe Azure virtual networking
A Virtual Network (VNet) is the fundamental building block of private networking in Azure.

It enables secure communication between:
* Azure resources (like VMs, app services)
* The internet
* On-premises networks

## 1. Subnets
Subdivisions within a VNet:
Help organize and isolate resources.
Each subnet can host different types of resources like VMs, databases, etc.

2. IP Addressing
VNets and subnets use private IP address spaces (defined using CIDR notation).
Ensures isolation and address control within the network.

3. Network Security Groups (NSGs)
NSGs contain rules that allow or deny inbound/outbound traffic to network interfaces (NICs), subnets, or both.
They act like firewalls for traffic filtering.

4. VNet Peering
Connects two VNets in the same or different regions.
Enables resources in each VNet to communicate as if they were part of the same network.
Low-latency, high-bandwidth private network connection.

5. Service Endpoints
Allow secure access to Azure services (e.g., Storage, SQL) over a private VNet without traversing the internet.
Simplifies security and improves performance.

6. Private Endpoints
Create a private IP address in your VNet that connects to a specific Azure service instance.
More secure than service endpoints by eliminating exposure to the public internet.

#  Azure Virtual Private Networks (VPN)
Azure VPN provides secure, encrypted connections between your on-premises network and Azure Virtual Networks (VNets).
It uses IPsec/IKE protocols to create secure tunnels over the public internet.

1. Site-to-Site (S2S) VPN
Connects an on-premises site to an Azure VNet.
Requires a VPN device on-premises.
Used in hybrid cloud scenarios.

2. Point-to-Site (P2S) VPN
Allows individual clients (laptops, remote devices) to connect securely to Azure.
Requires VPN client software and certificate or authentication credentials.
Ideal for remote users or small teams.

3. VNet-to-VNet VPN
Connects two or more Azure VNets.
Useful for regional failover, tiered deployments, or resource isolation

# Describe Azure ExpressRoute
Azure ExpressRoute lets you extend your on-premises networks into the Microsoft cloud over a private connection, with the help of a connectivity provider. This connection is called an ExpressRoute Circuit. With ExpressRoute, you can establish connections to Microsoft cloud services, such as Microsoft Azure and Microsoft 365. This feature allows you to connect offices, datacenters, or other facilities to the Microsoft cloud. Each location would have its own ExpressRoute circuit.

## Features and benefits of ExpressRoute
There are several benefits to using ExpressRoute as the connection service between Azure and on-premises networks.
Connectivity to Microsoft cloud services across all regions in the geopolitical region.
Global connectivity to Microsoft services across all regions with the ExpressRoute Global Reach.
Dynamic routing between your network and Microsoft via Border Gateway Protocol (BGP).
Built-in redundancy in every peering location for higher reliability.

## Connectivity to Microsoft cloud services

ExpressRoute enables direct access to the following services in all regions:
* Microsoft Office 365
* Microsoft Dynamics 365
* Azure compute services, such as Azure Virtual Machines
* Azure cloud services, such as Azure Cosmos DB and Azure Storage

# Describe Azure DNS
Azure DNS is a hosting service for DNS domains that provides name resolution by using Microsoft Azure infrastructure. By hosting your domains in Azure, you can manage your DNS records using the same credentials, APIs, tools, and billing as your other Azure services.

Benefits of Azure DNS
Azure DNS uses the scope and scale of Microsoft Azure to provide numerous benefits, including:
* Reliability and performance
* Security
* Ease of Use
* Customizable virtual networks
* Alias records
