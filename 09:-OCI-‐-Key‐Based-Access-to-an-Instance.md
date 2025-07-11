## Step-by-Step Approach for Key-Based Access to an OCI Instance

## Steps to enable password-based access.

**1. Open a valid Terminal like Putty and enter the public IP of the instance created under session category of the terminal.**

<img width="686" height="689" alt="image" src="https://github.com/user-attachments/assets/578d6eab-dc80-4450-afd3-289861d6757d" />

**2. Browse a location for putty log file under Logging category in the Terminal**

<img width="803" height="549" alt="image" src="https://github.com/user-attachments/assets/1c76c768-77ef-44d1-a85e-994d9d908072" />

**3. Browse and select private PPK format key file under Auth category under SSH**
<img width="686" height="659" alt="image" src="https://github.com/user-attachments/assets/15ad3611-d1d6-4a68-a3b9-a671c4ef5316" />

**4. Now click Open to enter to the terminal. Login as **OPC**, as we did the first time as a user.**
<img width="900" height="553" alt="image" src="https://github.com/user-attachments/assets/4c29d077-0b7c-422f-b3bb-f07d71c10ce4" />

**5. Switch to root user**
`[opc@f2fdev ~]$ sudo su root
[root@f2fdev opc]# pwd
/home/opc
[root@f2fdev opc]# whoami
root
`
<img width="584" height="283" alt="image" src="https://github.com/user-attachments/assets/1c36fd64-8647-4dee-bbe6-3a5b93d9b9a4" />

**6. You are setting up password for root user.**
`passwd root`
<img width="891" height="446" alt="image" src="https://github.com/user-attachments/assets/1b216464-0dd9-46c3-bad7-a7ee828ad3f3" />

**7. Enable password-based authentication.**
**a. Navigate to the /etc/ssh folder or directory in the terminal.**
 `cd /etc/ssh`
**b. List all the contents in the directory.**
 `ls -lrth`
**c. Recommended to back up sshd_config file using copy command**
 `cp sshd_config sshd_config_0711_bkp`.
**d. After taking a backup, open the sshd_config file and edit it using vi editor**
<img width="1370" height="504" alt="image" src="https://github.com/user-attachments/assets/455dc157-dde2-49cb-b277-31a16a0d8749" />

`vi sshd_config`

**e. Look up permit root login, then add permit root login yes below, ensuring it isn't preceded by # (i.e. it's not commented out) in Insert mode**
<img width="1370" height="651" alt="image" src="https://github.com/user-attachments/assets/c9d79461-b6e3-4b85-83ef-22c129d68009" />

**f. Search for password authentication, then add password authentication yes below, ensuring it isn't preceded by #**
<img width="1370" height="754" alt="image" src="https://github.com/user-attachments/assets/a17b4eb6-6682-460e-8eb5-5f77c0af3154" />

**g. Next, find the path where changes can be made to enable password authentication using search (\)**
<img width="1370" height="754" alt="image" src="https://github.com/user-attachments/assets/ced9ecd7-cf99-46c6-92d0-154902018baf" />

<img width="1370" height="825" alt="image" src="https://github.com/user-attachments/assets/c899fa17-b58f-4ec7-a8d5-7b433ccd83dc" />

**h. Run again ls -lrth and look for sshd_config.d**
<img width="1370" height="512" alt="image" src="https://github.com/user-attachments/assets/60cf6c4a-c1fe-4fb7-80fe-5d4b2f03b3c5" />

**i. Navigate to the above folder sshd_config.d**
**j. check difference between both files before restarting the server**
'diff sshd_config sshd_config_bkp`
<img width="999" height="383" alt="image" src="https://github.com/user-attachments/assets/fafd12a4-d46b-4bc4-9f3d-6b46037fd14e" />

**8. Now check the status of the server as well**
`systemctl status sshd`
<img width="1886" height="560" alt="image" src="https://github.com/user-attachments/assets/adfda94b-8a53-4771-8f73-2c7c2c4cb17c" />

**9. Finally, restart the server.**
`systemctl restart sshd`
<img width="817" height="177" alt="image" src="https://github.com/user-attachments/assets/39acca55-acef-4739-a9a4-fe394c6a505b" />

**10. Do not log out from the current session; keep it active and open. Open a new session.**
** Session Errored OUT **

