### Purpose
For this assignment, we used a GitHub repository for the class to generate keys and upload a file using the Git program on our Windows virtual machine (similar to the Ubuntu exercise).
***
### Git Installation
Using our Windows virtual machine, we began by installing Git from its official website (https://git-scm.com/download/win) including Git Bash and other default selections in the installation wizard.
***
### Directory Creation
After completing the installation, launch Git Bash and type ```pwd``` to view your current working directory.

Now, in the web browser within your Windows VM, navigate to your GitHub repository and copy the HTTPS field under **<> Code**.

![image](https://github.com/user-attachments/assets/7f24042c-0efc-4047-80bb-f19e6bae5e7d)

Back in Git Bash, paste the link and clone the repository.

```git clone <link of repository>```

If done successfully, you should now receive objects and be able to access your repository directory.

```cd <name of repository```

```ls``` (should show **firstfile.txt** as created in the Ubuntu exercise)
***
