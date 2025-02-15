# Install Java
Here the tool which we use to generate the details for getting certificate is Key Tool(JavaTool)

First we have to install this tool –

yum install java

![image](https://github.com/user-attachments/assets/84f9964a-fdd5-423b-a407-c0eeb493fbcc)

# Generate a private key
Make a directory for keytool – mkdir keytool

Go inside the directory – cd keytool

Inside this keytool directory, we have to run this command –

keytool -genkey -alias test -keyalg RSA -keysize 2048 -keystore keystore.jks

And we have to give the below details, here alias should be unique for each URL

![YouTube Thumbnail (37)](https://github.com/user-attachments/assets/98f19b00-cf75-48f5-9c63-a83f90e88e35)

Here CN  Common Name and OU Organisation Unit

Now we have to check the key generated so we have to run this command,

Keytool -list -keystore keystore.jks
 
![image](https://github.com/user-attachments/assets/a6f7f7e0-e31f-4e70-9d25-844226a78e19)

If we want more details of this file , then we can run the same command using verbose

Keytool -list -keystore keystore.jks -v

![YouTube Thumbnail (38)](https://github.com/user-attachments/assets/9de2f9a0-8178-48db-b496-81f4c9a6ebe8)

# Generate a CSR File
Now the private key is generated, using this private key we will generate a CSR final file which we have to give to the certificate provider to get the certificate.
We have to run this command,
Keytool -certreq -keyalg RSA -alias test -file certreq.csr -keystore keystore.jks 

![image](https://github.com/user-attachments/assets/87246bac-9ac4-45c1-a48b-14a05dee6330)

We can read this file and copy the same to notepad for using it ahead
While copying it to not copy the extra spaces, we can use Alt+Ctrl and select the content so that the spaces will not be copied.

![image](https://github.com/user-attachments/assets/35ff4065-e70f-481a-844e-dae2fca58bcf)

Creating a Certificate
Now we have to go into the certificate provider website and login into the account,
Note: Here we are using free certificate provider for testing purpose, in real we will use other certificate providers.

![image](https://github.com/user-attachments/assets/0bfce288-f37b-4652-ad8c-fe59f839466c)
Here we have to enter the domain name, click on next step
![image](https://github.com/user-attachments/assets/115388d7-16c5-4881-b693-a345f6fabe3f)

Select the validity of the certificate according the client’s requirement, click on next step
![image](https://github.com/user-attachments/assets/619ba952-1816-4d33-8903-2f453f53008f)

In the next step we have to paste the CSR which we created,




































