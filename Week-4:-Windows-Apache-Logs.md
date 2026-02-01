# Purpose
For this assignment, we used our Windows virtual machine to install XAMPP and inspect Apache logs associated with the tool.
***
# Installing and Configuring XAMPP on Windows
We began by installing XAMPP on our Windows VM. Navigate to https://www.apachefriends.org/ and select the Windows installer for XAMPP.

![{2E4AE0BA-00A4-46F3-9AB6-D0555CEA4892}](https://github.com/user-attachments/assets/b541ac13-ef8d-4282-8895-94488db4a4ae)

In the installer, select only the following components:

![{7AB21E20-C394-4A3A-95FD-5B11EF97AE0D}](https://github.com/user-attachments/assets/c9e69d93-3637-4e3d-9a08-93801c4f8376)

After installing, open the XAMPP Control Panel and start Apache and MySQL, allowing both services through the private and public networks.

![{EAEB2429-02E5-4771-97DF-F0F8D4565FCC}](https://github.com/user-attachments/assets/460810f8-eb72-4ff2-9bf3-40c548e66ed5)

Navigating to http://localhost in the browser should bring you to the XAMPP default page indicating a successful installation.

![{01F65075-B8B3-418B-ADF7-533DE7744E98}](https://github.com/user-attachments/assets/a37bc8cd-85ce-426c-ac29-65846b9e77f5)

In File Explorer, go to **C:\xampp\htdocs** and delete all of the files in the folder.

![{A76FD81F-2298-4A45-A868-E7D38F3DE715}](https://github.com/user-attachments/assets/77cad000-0bd7-49ce-a19b-5625be81dc10)

Then create a new file called **index.html** and add the following content:

![{C24ABF7C-79F7-4384-AF93-A27421416FB3}](https://github.com/user-attachments/assets/e727955d-21a2-4ea4-b410-2c99ae12b428)

Next, create files called **page1.html**, **page2.html**, and **page3.html** that link back to your main page. Below is an example of **page1.html**. For the other two files, you can replace the instances of the number 1 with the numbers 2 and 3, respectively.

![{9D003F01-D1E6-415F-93D8-CF0A57935C2C}](https://github.com/user-attachments/assets/f7ec43b7-7fc3-48fe-8664-01b7f8ffec19)

Using your IP address, navigate to **"Your IP address here"/index.html** in the browser and you should see your main page with the other files.

![{5537A97C-982F-461F-90EC-E1BCA14589CE}](https://github.com/user-attachments/assets/20b547c8-a760-4007-8cab-95ed9b42ca1c)