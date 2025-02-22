Here we will work on to create a network between OCI using Fast Connect service and Azure using Express Route.

# Create a compartment

## In OCI

![image](https://github.com/user-attachments/assets/163cd357-1e96-4d75-b71a-b6f91e717ed9)

## In Azure

In azure we call it as ‘Resource Group’, Click on create and enter resource group name 

![image](https://github.com/user-attachments/assets/9e72eb8c-b86c-412a-a73b-5fc4a45eea23)

Click on Review and Create and it will be created.

## Create a Virtual Network

## In OCI

![YouTube Thumbnail (10)](https://github.com/user-attachments/assets/b3fa9be9-890a-4eb4-917a-d8d06ff31fe8)

## In Azure

In Azure we call it as Virtual Network, Click on create and select resource group which we created above. and enter virtual network name and next.

![image](https://github.com/user-attachments/assets/7d4a8671-ab00-4460-b4bd-68987f6a2abc)

Go into the IP address section and we have to create subnet in this.

Here we can see one subnet is created but in the above diagram we can see that we have to create a Virtual Network Gateway in Azure to setup the network, we require one more subnet. So we have to create one more dedicated subnet here

![image](https://github.com/user-attachments/assets/ac2a52a5-4c97-4e95-9ddb-b260357d02f0)

![image](https://github.com/user-attachments/assets/dc1fe7e9-85ae-4754-9850-7d7f0d74ef9c)

Now we can see both subnets are added, click on review and create.

![YouTube Thumbnail (11)](https://github.com/user-attachments/assets/fda7a81c-26c9-47d9-b778-b180c0eb8a35)

## Create a Instance

## In OCI

![image](https://github.com/user-attachments/assets/ff385f0d-4674-42fd-b05e-447d2e3174f5)

## In Azure

In Azure we call it as Virtual Machine, click on create

We have to select the resource group which we created above and select other details.


![image](https://github.com/user-attachments/assets/f6cbd2ee-312e-4737-a32b-1da1d9fcba86)

Now In the authentication type , we can select SSH or password, we will select password here and create username and password and click on next, select the disk as required.

![image](https://github.com/user-attachments/assets/70e6eb51-e6d4-4e08-9926-31775280b9c2)

Go to networking section, click on review and create.

![image](https://github.com/user-attachments/assets/1e8236c9-9842-4991-b493-c469a122f157)

Note : In the last we have to test the connection between OCI and Azure by pinging them , but in security list , ping is disabled by default so we have to enable it now ,

Go to the subnet on which the instance in hosted in OCI and go to its security list.

In the ingress rule, we have to add type as 8 , change the IP Protocol to ICMP and enter the CIDR of Virtual network of Azure, It will be created and show as echo which means ping is enabled.

![image](https://github.com/user-attachments/assets/8bed87a0-4265-400a-b6df-88afa4418a71)

## Creating Dynamic Routing Gateway(DRG)

## In OCI

Go inside VCN  Customer Connectivity  Dynamic Routing Gateway  Create DRG

![YouTube Thumbnail (12)](https://github.com/user-attachments/assets/f111fbee-1228-489e-8120-5b6c4c803cd5)

The source to this Dynamic Routing Gateway(DRG) is the VCN so we have to attach the VCN from where we have to send the network.

Inside DRG  VCN Attachment  Create Virtual Cloud Network Attachment 

![image](https://github.com/user-attachments/assets/756db1d3-61b5-4276-bccd-75941cd1987f)

![image](https://github.com/user-attachments/assets/e494d0b4-b20a-4747-801d-ab21095461d9)

## Virtual Network Gateway

## In Azure

Here, we have to create ‘Virtual Network Gateway’, Click on create.

![image](https://github.com/user-attachments/assets/47722800-586e-4a51-ab22-adc4e56f0fa5)

Click on review and create, it will take 45 mins to complete.

Now we have to go into OCI VCN’s Subnet  Route table

Here we have to add DRG in the route rules.

![image](https://github.com/user-attachments/assets/d8c8690b-ce12-46d0-be1f-f072f5609651)

![image](https://github.com/user-attachments/assets/8d234d76-786d-4620-94fc-7510f9592d02)

## Creating ExpressRoute

## In Azure

Go to ExpressRoute  Create ExpressRoute

![YouTube Thumbnail (13)](https://github.com/user-attachments/assets/ae2e3020-5b8d-4ae7-b191-4a3ee62f3c23)

Click on Next and fill below details,

![image](https://github.com/user-attachments/assets/aa765af4-9e10-407d-ba31-88f52d358f75)

Click on Review and Create.

After the ExpressRoute is created, we have to go inside and there we will get a service key, we have to copy it and save in notepad.

![image](https://github.com/user-attachments/assets/1e1d195e-ae25-4142-8b29-270941bf1448)

## Creating FastConnect

## In OCI

The destination of this DRG is FastConnect, so we have to go Inside DRG  VCN Attachment  Virtual circuit attachments.
Click on Go to FastConnect.

![YouTube Thumbnail (14)](https://github.com/user-attachments/assets/154f9662-f549-4b25-9753-fb5cecd30644)

Create FastConnect, select connection type as FastConnect Partner and Partner as Ms Azure Express Route.

![image](https://github.com/user-attachments/assets/e11af0bf-0e50-41c4-994d-57af2586de46)

Click on next, Here in the Configuration we require partner service key.

![YouTube Thumbnail (15)](https://github.com/user-attachments/assets/db26a675-cb05-40e4-983b-5917b631b7f5)

We have to paste the Partner Service Key which we copied from Azure above and click on create.

![image](https://github.com/user-attachments/assets/00f2f3c3-f14b-435f-83ba-94b05d56885d)

Now after that we have to go inside the DRG  Virtual Circuit Attachment

Here we can see that FastConnect is attached.

![image](https://github.com/user-attachments/assets/a0e2cca1-6b5b-45e4-8746-d09debad59e2)

So the DRG will send the network from source(OCI VCN) to FastConnect  FastConnect will send the network to ExpressRoute  ExpressRoute will send the network to azure Virtual Network  Virtual Network gateway will send the network to its subnet  Subnet will send the network to the azure server.

Now we will check in Azure ExpressRoute Details , we can see the primary and secondary IP will also be created,

![image](https://github.com/user-attachments/assets/580ebb90-1ed8-46d5-b5b2-2beb5db7dc66)

## Verifying the Connection

Now the configuration is completed, we have to verify the connection between both the servers(OCI and Azure) by pinging them, 
Go to Compute  Instance  Copy the public IP and login into the server

Also for Azure(ToOCIVM)   Copy the public IP and login into the server

## In OCI

We have to ping the private IP of the Azure VM, here we can see it’s not pinging.

![image](https://github.com/user-attachments/assets/39f261d9-998b-44e6-9dd5-b6f4bc0af753)

## In Azure

We have to ping the private IP of the OCI Compute, here we can see it’s not pinging.

![image](https://github.com/user-attachments/assets/244fae7c-5ee9-4faf-819d-e361ad4702b2)

Both the servers are not pinging, we can also verify that the FastConnect is Up

![image](https://github.com/user-attachments/assets/4d24efeb-12b6-4643-beaa-3c133a7fd7cf)

Here we have to add the route in Azure also for the end to end flow of traffic.

Go to Connections in Azure  Create Connection.

![image](https://github.com/user-attachments/assets/34790156-89e6-4a6d-a84b-ad1ff1f26c58)

Click on Next,

Here we have to select the virtual network gateway

![image](https://github.com/user-attachments/assets/6367671d-e53f-4388-9db1-57416b0dda7e)

We can see that the connection is created and status is succeeded.

![YouTube Thumbnail (16)](https://github.com/user-attachments/assets/31a9f2a4-e3bb-4e8d-a7e7-9ec8dde9dc60)


Now again we have to ping and verify the connection between both the servers(OCI and Azure) by pinging them, 
In OCI –

![image](https://github.com/user-attachments/assets/f1bca901-d461-4a67-aa68-c3d6f881f979)

In Azure – 

![image](https://github.com/user-attachments/assets/87f7581c-7b7e-43b3-ab1a-9022809c481b)

We can see both the servers are pinging now, so the connection is created between both the servers(OCI and Azure).
 




















