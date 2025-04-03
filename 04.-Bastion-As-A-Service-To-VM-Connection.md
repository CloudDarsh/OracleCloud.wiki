# Bastion Service to Connect VM

Source VM : TEST VM Virtual cloud network: testvcn Subnet: testsubnet

## Find_Public_IP_Of_your_Machine

![6th -1](https://github.com/user-attachments/assets/1062bb61-28de-4c48-9e65-8cc25d4fcbc9)

## Enable Bastion service in instance to connect

If not enable you will land up in this error

![359692341-8f9b3390-d7ed-43d7-acf7-b2fa2dfc9b1b](https://github.com/user-attachments/assets/ae1edd5e-84d4-4452-8667-90ff255b5cef)

![6th -2](https://github.com/user-attachments/assets/f8148a51-7a7e-452b-8056-0584b3b25879)

## Create Bastion

Click on the Bastion Service

![6th -3](https://github.com/user-attachments/assets/5cf1e0eb-070a-4484-9961-58df58b51269)

Enter the VCN and Subnet in which instance is configured. Also mention your public IP in CIDR Block allowed list

![6th -4](https://github.com/user-attachments/assets/90de22c2-3c5e-4928-80a2-038aa9b798e6)

![6th -5](https://github.com/user-attachments/assets/fc636e5e-e8c6-4a8a-9e0b-4cfae7f9a08c)

![6th -6](https://github.com/user-attachments/assets/a1c0f5f2-0da9-442f-a6fe-1614b4ef975f)

Download the private and public key while creating session

![6th -7](https://github.com/user-attachments/assets/335f5930-c6aa-4c14-8c8b-94cd7d44ee45)

![6th -8](https://github.com/user-attachments/assets/b94d3246-ec0d-42f0-87ed-33516ef927f2)

## Copy SSH command to connect to Instance

![359692714-df3784a1-73d1-46b3-a5c2-e34ad4fca1f7](https://github.com/user-attachments/assets/6b072365-0217-4c86-8835-5ca14c7ed6d4)


C:\ > ssh -i key.txt -o ProxyCommand="ssh -i key.txt -W %h:%p -p 22 [ocid1.bastionsession.oc1.eu-frankfurt-1.amaaaaaavk7qqvaadzdjgn7w3ztheadhrds7lcytx7rczjofta3puflu6zta@host.bastion.eu-frankfurt-1.oci.oraclecloud.com](mailto:ocid1.bastionsession.oc1.eu-frankfurt-1.amaaaaaavk7qqvaadzdjgn7w3ztheadhrds7lcytx7rczjofta3puflu6zta@host.bastion.eu-frankfurt-1.oci.oraclecloud.com)" -p 22 [opc@192.168.1.xx](mailto:opc@192.168.1.xx)

![359692776-dcdd5264-9adf-41a8-902f-83213817e172](https://github.com/user-attachments/assets/7f16f471-138a-4c76-b1ea-9d425d522a7d)

Same can be done to login root

![359692803-91f5900b-c008-43b9-857f-7ce0696dde10](https://github.com/user-attachments/assets/4a74e600-479d-42c7-9eb4-a1ba9b8f202f)

