# Purpose
For this assignment, we used are Ubuntu VMs to send emails using Simple SMTP (ssmtp).
***
# Installing ssmtp
First, we updated the install packages and installed ssmtp using the following commands.

```
sudo apt-get update
sudo apt-get install ssmtp
```
***
# Editing ssmtp
With ssmtp installed, edit the configuration file (**/etc/ssmtp/ssmtp.conf**) to include the following information.

![{ABBC2723-68A3-4F9B-8567-06F06D3CC5BE}](https://github.com/user-attachments/assets/a7ee421d-ad1a-443e-8259-101b6c6bda40)
***
# Sending Emails
Running these commands should cause the following email to be sent to your Gmail account.

![{83368DEF-1856-4A94-9210-29A90B451111}](https://github.com/user-attachments/assets/3abf45c7-7d7f-4f6a-a49d-24d85e358422)

![{CA6581C3-F722-409B-8F7C-69915B8E5DBB}](https://github.com/user-attachments/assets/8ea1a9b8-e27b-4758-a0bf-7fde611fb178)
***
# Editing Scheduled Tasks
Using the command ```crontab -e```, we can use Vim or Nano to edit the file for scheduled tasks.

![image](https://github.com/user-attachments/assets/dc37fd89-d9ee-4db1-9468-19065621cc0c)

In the case of this assignment, the file was modified to run the script **userlogs-1.bash** daily at 4:00 pm.

![image](https://github.com/user-attachments/assets/92d1d76c-f93f-4fa7-8212-2add671476cf)

Running the command ```crontab -l``` should confirm that the task has been added successfully.

![image](https://github.com/user-attachments/assets/b5aabc1c-99d8-4570-97cd-689b1b2aa9f9)

In addition, the command ```chmod +x userlogs-1.bash``` was executed in case executable permissions needed to be given to the script for cron to be able to execute it when scheduled.

The script should then be executed at the following time which involves sending an email with the following failed login information.

![image](https://github.com/user-attachments/assets/3a9d0ada-7228-40d7-ab08-b91d6baff471)