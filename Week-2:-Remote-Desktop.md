### Purpose
For this assignment, we set up a Google remote desktop to access from our Ubuntu virtual machine.
***
### Setting Up Google Remote Desktop for Ubuntu VM
First, we set up the Google Remote Desktop to establish the necessary connections.

In the Ubuntu VM, open Google Chrome and sign in to your school account. Then navigate to https://remotedesktop.google.com/headless and download the .deb file for Debian systems.

![image](https://github.com/user-attachments/assets/43dce3f1-8c0f-4e86-9695-6ffad9f1fa5c)

On your host or lab computer, navigate to the same link and proceed through the button prompts: Begin > Next > Authorize.

![image](https://github.com/user-attachments/assets/5c7540e1-dac0-4068-8aa8-60aaad9d7b6f)

Back in the Ubuntu VM, open a terminal and navigate to the Downloads directory. Then enter the command as shown in the screenshot below and set a PIN.

![image](https://github.com/user-attachments/assets/e5950d91-0736-4698-a875-45dc22171564)

On the host computer, the Xubuntu VM should now be visible in the Remote Access tab.

![image](https://github.com/user-attachments/assets/2640a8f0-46bd-4128-b07f-727c3f9a73f9)

Log out of the Ubuntu VM and access the VM from your host computer. You will need to enter your PIN that you created.

![image](https://github.com/user-attachments/assets/9d590b49-1ddc-4e51-a21a-a055c2202998)

Select the default XSession.

![image](https://github.com/user-attachments/assets/2c2d4667-9deb-43c4-b829-0bf5be331101)

![image](https://github.com/user-attachments/assets/ee6bb755-e4bf-441f-8860-aba7e23fb39c)
***
### Setting Up Google Remote Desktop for Windows VM
Next we did the same process for our Windows VM.

![image](https://github.com/user-attachments/assets/3448ef6c-24f9-4ec1-980e-d2ef3e3951e1)

With an administrative PowerShell prompt opened on the Windows VM, go through the same steps (Begin > Next > Authorize) from the same link on the host computer and enter the appropriate command for PowerShell. Set a PIN in the process here too.

![image](https://github.com/user-attachments/assets/bffb22db-9e1c-49e9-86f5-2e2d87fb3c66)

![image](https://github.com/user-attachments/assets/15061de5-dba4-4f6a-98e7-af03ead3ea98)

On the host computer, the Windows VM should now be visible in the Remote Access tab.

![image](https://github.com/user-attachments/assets/d9b97bc4-05c5-4995-84ea-59438c348ca8)

Log out of the Windows VM and access the VM from your host computer. You will need to enter your PIN that you created.

![image](https://github.com/user-attachments/assets/5d5ec0b0-f66a-4cdb-b6b8-bea9a8e4544f)

![image](https://github.com/user-attachments/assets/f955487c-f48f-4913-8477-0e038b51cec4)