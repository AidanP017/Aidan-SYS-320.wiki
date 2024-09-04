### Purpose
For this assignment, we used a GitHub repository for the class to generate keys and upload a file using the Git program on our Ubuntu virtual machine.

![image](https://github.com/user-attachments/assets/03cdf441-0e02-4bc1-a43a-221ee362d17d)
***
### Creation of SSH Keys
Using our Ubuntu virtual machine, we began by accessing the terminal emulator and creating SSH keys as a super user.

```sudo su``` (elevates the user to a super user)

```ssh-keygen -t ed25519 -C "your school email here"``` (creates SSH keys with the ed25519 algorithm for the email provided)

