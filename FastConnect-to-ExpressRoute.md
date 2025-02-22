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
























