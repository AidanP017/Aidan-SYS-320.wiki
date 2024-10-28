# Purpose
For this assignment, we set up Apache on our Ubuntu VMs and structured the server by creating some files and functions.
***
# Setting Up Apache
To start, we set up an Apache web server on our Ubuntu virtual machine.

We first ran the command ```sudo apt-get update``` to update the Ubuntu install utility.

Then we installed Apache using the command ```sudo apt-get install apache2```.

After starting (```service apache2 start```) the Apache server, we can check its status with ```service apache2 status```.

![{B04F8A69-83E9-4EC3-865D-DC8B670E96C2}](https://github.com/user-attachments/assets/0a79b283-3f1e-473b-8431-19b190cdbef1)

Access to the server can also be verified by typing in your IP address in the search bar of a browser. The default Apache page should display.

![{8F217F1F-F6F8-438E-B706-74EC3D520A33}](https://github.com/user-attachments/assets/0a7059b7-bba6-42a3-abbb-d9dd33ca3ae4)
***
# File Creation
Next, we started structuring the server by creating some files in the **/var/www/html** directory. Three files were created here for the purposes of this assignment: **index.html**, **page1.html**, and **page2.html**.

* **Note:** The default **index.html** for the server was removed prior to creation of the new file.

![{30EB89CF-9F61-4C39-8A81-66C96F045DFF}](https://github.com/user-attachments/assets/fc3116e4-e1ef-4b3c-b63f-5dc93344ae4e)

![{B7029BA9-1838-4E04-9D8D-344C285EC1D3}](https://github.com/user-attachments/assets/7657cc6d-c2eb-422a-af16-f019fdf2a019)

![{3A9BFDDC-CB5B-4E4F-93EA-A0B7C0F40E30}](https://github.com/user-attachments/assets/df6dd433-260b-4db4-958c-3f7616687aaa)

These pages should also be visible when typing in your IP address followed by the specified page in a browser.

![{DC6BE215-03E7-41D1-B7B9-69495EFDA27C}](https://github.com/user-attachments/assets/2ae4bdcb-73fe-4ae2-802b-8b05395cf13e)

![{6924997F-4237-4331-9131-39558F0C9F90}](https://github.com/user-attachments/assets/8cceb289-4e09-49c6-b6bb-dc5b2801d42e)

![{FD459272-9126-40B5-9D15-20EEB46D23BA}](https://github.com/user-attachments/assets/70a9220c-5d68-4c55-a81c-683c782d5240)

While here, install **curl** (```sudo apt-get curl```) so you can use it as a way to access your server.

Running the curl command in the same location should return the structure of your server.

![{D0AB3B6C-845D-429E-85ED-AF8833C17819}](https://github.com/user-attachments/assets/3a5acd3d-f529-4093-b1cb-49af097dcc82)
***
# Accessing Apache Logs
