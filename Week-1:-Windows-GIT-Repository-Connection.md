### Purpose
For this assignment, we used a GitHub repository for the class to generate keys and upload a file using the Git program on our Windows virtual machine (similar to the [Ubuntu](https://github.com/AidanP017/Aidan-SYS-320/wiki/Week-1:-Ubuntu-GIT-Repository-Connection) exercise).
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
### File and Folder Creation and Connection
Create a folder called **week1** and a file called **firstfile.ps1** with a line of text in it. Then, similar to the Ubuntu exercise, upload the folder and file to your GitHub repository to access on the browser.

```git add firstfile.ps1```

```git commit -m "Initial commit for week1"```

```git config --global user.email "Your GitHub email here"```

```git config --global user.name "champuser"```

```cd ..``` (backtrack to the previous directory)

Recommit: ```git commit -m "Initial commit for week1```

Push changes: ```git push``` (you will be prompted for authentication; ignore this for the moment)

In the GitHub settings on your browser, navigate to Developer Settings > Personal access tokens > Tokens (classic). Then generate a new personal access token giving it a note, expiration, and checking off the following scopes:

![image](https://github.com/user-attachments/assets/ac84d9df-3149-4165-bf0f-8ea0bef2d949)

After generating the token, copy it to the authentication window from earlier and sign in. This should complete the Git push and make the changes visible in the browser.

![image](https://github.com/user-attachments/assets/7b79289b-122d-4482-95e3-06ae0f97331a)