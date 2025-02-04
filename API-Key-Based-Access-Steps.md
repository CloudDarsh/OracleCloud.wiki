First we have to make sure that OCI CLI is installed in our server.

We can follow this document for this –

https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm

First we have to create an .oci directory to store the credentials

mkdir ~/.oci

Now we have to generate the private key with the following command

openssl genrsa -out ~/.oci/oci_api_key.pem 2048

![coi 2 1](https://github.com/user-attachments/assets/20d66e0c-8ca8-4c2a-b7de-15bb5e06b6a4)

Now we can change the file permission to ensure that only you can read the private key file(Optional)

chmod go-rwx ~/.oci/oci_api_key.pem

Now we have to generate the public key from our new private key

openssl rsa -pubout -in ~/.oci/oci_api_key.pem -out ~/.oci/oci_api_key_public.pem

![YouTube Thumbnail (32)](https://github.com/user-attachments/assets/1a4a3186-69ea-4b76-a68f-4a5c3564411a)

Now we have to copy the contents of the public key and go to OCI

Identity & security  Domain  Users User Details

Scroll down and select API Keys option  Add API Key and paste the public key and click on Add.

![oci2 3](https://github.com/user-attachments/assets/0f98d003-75cc-40b2-bc08-6c87de589657)

Once we click on Add , we will get the preview of configuration file

![oci2 4](https://github.com/user-attachments/assets/9a3df4a6-66ba-4632-9d7e-f18775210652)

We can see the new API Key is generated,

![oci 2 5](https://github.com/user-attachments/assets/253faae9-162d-466a-9828-d4f651f4c42a)
