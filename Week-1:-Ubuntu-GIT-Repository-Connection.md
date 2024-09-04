### Purpose
For this assignment, we used a GitHub repository for the class to generate keys and upload a file using the Git program on our Ubuntu virtual machine.

![image](https://github.com/user-attachments/assets/03cdf441-0e02-4bc1-a43a-221ee362d17d)
***
### Creation of SSH Keys
Using our Ubuntu virtual machine, we began by accessing the terminal emulator and creating SSH keys as a super user.

```sudo su``` (elevates the user to a super user)

```ssh-keygen -t ed25519 -C "your GitHub email here"``` (creates SSH keys with the ed25519 algorithm for the email provided)

Press the ENTER key when prompted to enter a file in which to save the key to accept the default file location of /root/.ssh/id_ed25519.

Enter a passphrase for the keys and then the latter will be generated.

![image](https://github.com/user-attachments/assets/11796e00-0d23-41b9-b0f6-6666d37f2779)
***
### Adding SSH Keys to the SSH Agent
Next, the SSH keys were added to the SSH agent. To ensure that the agent was running, we ran the following command: ```eval "$(ssh-agent -s)"```

Then, the private key was added to the agent.

```ssh-add /root/.ssh/id_ed25519``` (entering your passphrase will be required here)
***
### Adding the SSH Key to the GitHub Account
After adding the private key to the agent, we added it to the GitHub account. To speed up the process, we entered the command ```cat /root/.ssh/id_ed25519.pub``` to display the contents of the file in that location and copy the key to our GitHub account within the Ubuntu VM's web browser.

In GitHub's settings, navigate to Access > SSH and GPG keys. Then add a new SSH key and indicate its title and key type as an authentication key. Paste the contents of the key from earlier into the box below.

![image](https://github.com/user-attachments/assets/410f0c7a-b0d4-472a-9f4a-e517133d1ac6)
***
### Testing the SSH Connection
Back in the terminal emulator, test your SSH connection to GitHub using the command ```ssh -T git@github.com```. A successful output should indicate that your connection is successfully authenticated.

Now, update the install packages on your system and install Git.

```apt-get update```

```apt-get install git```

Then, try to clone your GitHub repository.

```git clone <Your repository's SSH link>``` (this should create a folder in your directory with the name of your repository which you can verify by typing ```ls```)

Finally, move to and create a file to transfer in the Git directory.

```cd <name of directory>```

```echo "Hello" > firstfile.txt```

Commit the file: ```git commit -m "Uploaded test file"```

Identify yourself as instructed by Git.

```git config --global user.email "Your GitHub email here"```

```git config --global user.name "champuser"```

Added the file to the commit: ```git add .```

Attempt to commit the file again and push the changes.

```git commit -m "Uploaded test file"```

```git push```

If done successfully, the file should now be visible in your GitHub repository with the associated information.

![image](https://github.com/user-attachments/assets/035a35f4-08ab-4146-a213-737e743f9575)