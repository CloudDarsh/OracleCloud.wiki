# Steps to enable password access

## Step 1 : Open putty

1. Open Putty App
Paste Public IP under session category

![392635072-6b335e58-cb75-4b69-8b3c-1608f86c037e](https://github.com/user-attachments/assets/bd637cb1-2138-469d-9a6e-3696adc43696)

2. Select location for putty log file under Logging category
![image](https://github.com/user-attachments/assets/dae533b5-bee9-4d34-ac1e-c47b8c7fc602)

3. Browse and select private PPK format key file under Auth category under SSH
![image](https://github.com/user-attachments/assets/2e704931-e2e9-4090-b17a-46448fcf452e)

And click on Open

Now Putty is open.

# ## Step 2 : Switch from opc user to root user
as we are login first time, we will login from opc user
![image](https://github.com/user-attachments/assets/688b09de-e998-43a1-9faa-9eba7d9088af)

1. Switch to root user

`Sudo su -root`

![image](https://github.com/user-attachments/assets/6edcbc6c-e7df-4bf9-bd73-34d8e3d1b6a8)

2. Now set password for root user

`passwd root`

and then write password.

![image](https://github.com/user-attachments/assets/5c9c4dc6-4b94-4f05-b26d-01a72f3f46d2)

# Step 3 : Enable password based login

1. Go to the ssh service under etc directory

`cd /etc/ssh`

and list all files & directories in ssh

`ls -lrth`

 2. Now take backup of sshd_config file using copy command1. 

`cp sshd_config sshd_config_bkp`

*sshd_config_bkp (backup file name)

and again list all files & directories to check backup file is created or not.

`ls -lrth`

![image](https://github.com/user-attachments/assets/419cef7a-3606-46ee-9b22-6ac86a88a511)

3. After taking backup, we open the sshd_config file and edit it

`vi sshd_config`

![image](https://github.com/user-attachments/assets/a63e72bc-5ec1-4ef1-bcf4-d7989bb906f8)

4. Look up permit root login, then add permit root login yes below, ensuring it isn't preceded by #, using the Insert button.

![image](https://github.com/user-attachments/assets/5fbf875c-43a4-4512-a554-2d682dc453a1)

Search for password authentication then add password authentication yes below, ensuring it isn't preceded by #, using the Insert button.

![image](https://github.com/user-attachments/assets/3f47788e-307a-42bb-8ee6-1cfcf7ffeee7)

(6) Next,Find the path where changes can be made to enable password authentication.

Press shift / include

and we will get the path for file (In which we have to do modification)

Include /etc/ssh/sshd_config.d/*.conf

![image](https://github.com/user-attachments/assets/c48e25a9-0ea5-49d4-8f41-72ac3d31fad6)

(7) Next, exit from file sshd_config and run again ls -lrth and look for sshd_config.d

![image](https://github.com/user-attachments/assets/e9d79fe5-cc0c-43cc-ba68-c7022726fbcf)

Enter in sshd_config.d folder and run ls -lrth

and look for 50-cloud-init.conf file

![image](https://github.com/user-attachments/assets/91540291-9655-49d7-81eb-3db3b6fbdfbf)

Now, Run vi 50-cloud-init.conf

![image](https://github.com/user-attachments/assets/68562f9d-8c66-47c3-ac7d-2e982bfefbb3)

Search for password authentication and change it to yes, using Insert Button.

![image](https://github.com/user-attachments/assets/7d8faa4f-5a12-45f2-95e3-cccc072624e5)

![image](https://github.com/user-attachments/assets/deb8a3c8-42a5-450e-ac26-e4df4a172124)

To save the file

`:wq!`

(shift+: wq!)

`enter`

![image](https://github.com/user-attachments/assets/40d7a324-f6dc-43ba-8a64-2abe7ff1d4d1)

5. check difference between both files before restarting the server

`diff sshd_config sshd_config_bkp`

![image](https://github.com/user-attachments/assets/6b26f686-e638-49c9-93a6-2ad50c0f7b2e)

6. Now check the status of the server as well

`systemctl status sshd`

![image](https://github.com/user-attachments/assets/c24018ef-5bcf-4208-93e4-cd63a5d52ceb)

7.lastly Restart the server

`systemctl restart sshd`

![image](https://github.com/user-attachments/assets/5d71e691-40d7-4d7e-bee7-e9f649840514)

8. Before logging out of the current session, keep it open and log in from a new session.

![image](https://github.com/user-attachments/assets/b46f0cf0-58f7-4a53-b788-bd8e4f4c53a8)

If the new session opens successfully, you can log out. If not, try to fix the error in the sshd file while in the current session.
































