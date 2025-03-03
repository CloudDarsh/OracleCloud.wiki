# Install Java
Here the tool which we use to generate the details for getting certificate is Key Tool(JavaTool)

First we have to install this tool –

```
yum install java
```

![image](https://github.com/user-attachments/assets/84f9964a-fdd5-423b-a407-c0eeb493fbcc)

# Generate a private key
Make a directory for keytool – 

``` 
mkdir keytool
```

Go inside the directory – 
```
cd keytool
```

Inside this keytool directory, we have to run this command –

```
keytool -genkey -alias test -keyalg RSA -keysize 2048 -keystore keystore.jks
```

And we have to give the below details, here alias should be unique for each URL

![YouTube Thumbnail (37)](https://github.com/user-attachments/assets/98f19b00-cf75-48f5-9c63-a83f90e88e35)

Here CN  Common Name and OU Organisation Unit

Now we have to check the key generated so we have to run this command,

```
Keytool -list -keystore keystore.jks
```
 
![image](https://github.com/user-attachments/assets/a6f7f7e0-e31f-4e70-9d25-844226a78e19)

If we want more details of this file , then we can run the same command using verbose

```
Keytool -list -keystore keystore.jks -v
```

![YouTube Thumbnail (38)](https://github.com/user-attachments/assets/9de2f9a0-8178-48db-b496-81f4c9a6ebe8)

# Generate a CSR File
Now the private key is generated, using this private key we will generate a CSR final file which we have to give to the certificate provider to get the certificate.
We have to run this command,
```
Keytool -certreq -keyalg RSA -alias test -file certreq.csr -keystore keystore.jks
``` 

![image](https://github.com/user-attachments/assets/87246bac-9ac4-45c1-a48b-14a05dee6330)

We can read this file and copy the same to notepad for using it ahead
While copying it to not copy the extra spaces, we can use Alt+Ctrl and select the content so that the spaces will not be copied.

![image](https://github.com/user-attachments/assets/35ff4065-e70f-481a-844e-dae2fca58bcf)

Creating a Certificate

Now we have to go into the certificate provider website and login into the account,

Note: Here we are using free certificate provider for testing purpose, in real we will use other certificate providers.

![image](https://github.com/user-attachments/assets/0bfce288-f37b-4652-ad8c-fe59f839466c)

Here we have to enter the domain name, click on next step

![YouTube Thumbnail (53)](https://github.com/user-attachments/assets/8eee597a-a79f-47ad-978b-52e1ab8c3629)


Select the validity of the certificate according the client’s requirement, click on next step
![image](https://github.com/user-attachments/assets/619ba952-1816-4d33-8903-2f453f53008f)

In the next step we have to paste the CSR which we created,

![image](https://github.com/user-attachments/assets/a54833d4-f901-43db-9318-993bf368c4a5)

In the next step, we can select the free plan and click on next step

![image](https://github.com/user-attachments/assets/643d154b-a263-44fb-8074-7aeaff49795b)

In the next step we have to verify the domain, so we will select the DNS method to verify it.
For this we have to make sure we have a domain account configured and we have purchased a domain.

![YouTube Thumbnail (39)](https://github.com/user-attachments/assets/5953113c-00e5-4456-8df3-d47b5388e295)

In this we have to follow the mentioned steps,

![YouTube Thumbnail (40)](https://github.com/user-attachments/assets/8345053b-66e5-4440-90ae-ef9a9a12082e)

Here in the DNS management portal we have to go inside DNS Management  Add New Record

![YouTube Thumbnail (41)](https://github.com/user-attachments/assets/c3aa430b-4e30-4073-b101-fe4ea46abede)

Here we have to copy and paste the Name and Point to values in Name and Value column and click on save.

![YouTube Thumbnail (54)](https://github.com/user-attachments/assets/7ffe16a7-aa7a-4c2f-a347-b3180cc569cd)



For double check, select yes option

![YouTube Thumbnail (42)](https://github.com/user-attachments/assets/2392483e-fd3f-4b57-b5a9-818bcb6b6ee2)


This will take around 24hrs to get updated, once it is added we have to go and verify it in the certification page.
Here click on next step

![YouTube Thumbnail (43)](https://github.com/user-attachments/assets/5105553a-3374-4fb2-a6c1-cda354b9522b)

Now we have to click on verify domain

![YouTube Thumbnail (45)](https://github.com/user-attachments/assets/d275473b-0c57-4092-84ea-622f8aaf7f64)

After getting verified ,we can see the certificate and we have to download it

![YouTube Thumbnail (46)](https://github.com/user-attachments/assets/20f2cffe-b655-46c5-8d9b-9977232b6b9f)

Once the certificate is downloaded, we have to unzip it and certificate will be like this.

![YouTube Thumbnail (51)](https://github.com/user-attachments/assets/9d65987e-6b58-467f-b5a1-30b54dc66443)

In this certificate, we have a certificate path also which will show the hierarchy of certificate



Here in the hierarchy from top to bottom, 
1)	This is called the route certificate, it is basically a location where all the certificates are placed.
2)	This is called the Intermediate certificate, it is basically the location from where our certificate is generated.
3)	This is our URL certificate.
Now we have got the certificate.


Next step is we have to get that key which we generated in our server.
# Converting the private key into pem format
But the generated key is in jks format and cannot be directly converted into pem format –
# Converting the private key from jks format to p12 format
Run the command,
```
keytool -importkeystore -srckeystore keystore.jks -destkeystore keystore.p12 -srcstoretype jks -deststoretype pkcs12
```

![image](https://github.com/user-attachments/assets/cf4b2d9b-9b6f-44ca-9a5a-febf7b4d825c)

We can check and see the p12 format key will show in the directory

![image](https://github.com/user-attachments/assets/5abe6bce-1289-4274-b67a-1463129fddda)

# Converting the private key from p12 tp pem format
Here we have to run this command,
```
openssl pkcs12 -nodes -in keystore.p12 -out keystore.pem
```
And we can see the key is generated in pem format

![image](https://github.com/user-attachments/assets/e871b2fb-8bf6-42f4-9144-cc9a13a84001)

We can read the private key  cat keystore.pem 
It will contain the private key as well as the certificate details as well.
# Import the Certificate into Load Balancer
First we have to open the certificate and ca_bundle in notepad and paste the private key also in a notepad for using ahead.
Now we have to go inside the load balancer  certificates
In the Certificate Resource  select Load balancer managed certificate  Add Certificate

![image](https://github.com/user-attachments/assets/50b6d4a8-83bc-4a58-af3a-a4a54416f33e)

In this we have to give the name of the certificate(same as the domain name we gave while creating the private key) so that it will be easy to remember, and also we have to open the the certificate details, ca_bundle details in notepas and paste it here and and also the private key which we have copied in notepad.

![image](https://github.com/user-attachments/assets/28dbd620-00d0-4071-9dd3-7fa10bd3b323)

After adding all these details, click on add certificate and it will be added

![image](https://github.com/user-attachments/assets/3b9ede9b-f45e-45b2-b1b0-050a84cebdc5)

Now we have to go into Load balancer  Listeners  Edit Listener(from three dots)
Change the protocol from HTTP  HTTPS
Change to port from 80  443
Certificate Resource  Load balancer managed certificate
Select the certificate name  Save.

![image](https://github.com/user-attachments/assets/3164edd6-1782-433b-a7d3-f3a8e2004d02)

We can see that HTTPS protocol is added in the listener

![image](https://github.com/user-attachments/assets/9927d5ac-9dc2-4030-bb25-bc5a564cccbc)

Now the Load balancer listener will work on https URLs.
Now when we try to open the load balancer URL from HTTPS,

![image](https://github.com/user-attachments/assets/2936f22e-c3f5-4965-8c2d-6a10063e67ff)

It is opening using HTTPS(this ‘not secure’ error is because we have used free certificate).
# Converting the IP into URL(Mapping a name to our IP) 
Now we have to convert our IP to a URL name.
We have to go into the DNS management  Add New Record  Save  Yes.

![YouTube Thumbnail (47)](https://github.com/user-attachments/assets/82431e03-f1bf-4f14-8db9-fa8de2d2d496)

Now we can try to open the load balancer URL with the name URL,















































