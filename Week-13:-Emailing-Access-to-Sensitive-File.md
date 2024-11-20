# Purpose
For this assignment, we used our Ubuntu VMs to install Incron for creating an IN-ACCESS rule for the file **userlogs-1.bash** that will email sensitive file content.
***
# Installing Incron
First, we installed Incron by running the command ```apt-get install incron```.

In order to use Incron as a root user, we added **root** to the line in the **/etc/incron.allow** file.

The command ```incrontab -l``` should output the following.

![image](https://github.com/user-attachments/assets/13957f52-e6c3-486c-a17f-1630fc02fd52)
***
