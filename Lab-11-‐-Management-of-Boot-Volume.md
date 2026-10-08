# What is a Boot Volume in a Server?

A boot volume is the storage volume that contains the files required for a server/instance to start (boot) and run its operating system.

When you create an OCI Compute Instance, you generally have:

<img width="527" height="252" alt="image" src="https://github.com/user-attachments/assets/197823ed-e1e1-4c2c-89b7-7f48f3d13319" />


Boot volume contains Root directory

<img width="797" height="501" alt="Screenshot 2026-10-09 020949" src="https://github.com/user-attachments/assets/301c66ad-6c5d-4cb9-ae6b-dd91b450f946" />



# Boot Volume contains:


1. Bin Directory

In a Linux server, the bin folder contains executable commands and programs that the operating system uses to perform basic tasks.

Commands stored in bin are ls, mv, mkdir, cat, cp etc

Here, bin stands for binary.

To view the bin folder, connect to the instance and list the bin in root.

<img width="796" height="483" alt="Screenshot 2026-10-09 021141" src="https://github.com/user-attachments/assets/3a9a85f5-acca-4477-81d5-cde8e66db42d" />


2. Boot Directory

The /boot folder contains important files required to start (boot) the Linux operating system.

In your OCI Compute Instance, these files are stored on the boot volume, which holds the operating system.

Do not manually delete files from /boot. Removing the required startup files can prevent the server from booting correctly.

<img width="815" height="507" alt="Screenshot 2026-10-09 021246" src="https://github.com/user-attachments/assets/e0aca12b-5581-4cb6-b398-fef8a1851465" />


3. Dev folder

The /dev folder contains special files that represent devices and allow Linux to interact with them.

In Linux, dev stands for devices.

For your OCI Compute Instance, these device files help Linux interact with storage disks, terminals, and other virtual or physical devices.

<img width="802" height="502" alt="Screenshot 2026-10-09 021337" src="https://github.com/user-attachments/assets/a7151819-1603-4249-8cd2-560b54d25b2e" />



4. etc folder

The /etc folder contains configuration files used by the Linux operating system, services, and applications.

For your OCI Compute Instance, /etc is where you will find many settings that control how the server behaves, how networking works, which users exist, and how services start.

<img width="812" height="510" alt="Screenshot 2026-10-09 021509" src="https://github.com/user-attachments/assets/9a3f76bb-eb34-49cb-9944-2b4921f3522e" />


5. Home folder

The /home folder contains the personal directories of regular users on a Linux server.

Think of it like the Users folder in Windows, where each user has their own space to store files and folders.

<img width="797" height="502" alt="Screenshot 2026-10-09 021614" src="https://github.com/user-attachments/assets/9fd029ce-a10f-4c6e-8451-273fba8fbd61" />


6. Lib folder

The /lib folder contains essential libraries required by Linux programs and the operating system.

Think of a library as a collection of pre-written code that programs can use instead of having to contain all that code themselves.

<img width="801" height="507" alt="Screenshot 2026-10-09 021847" src="https://github.com/user-attachments/assets/56d32e83-0a3b-4cd4-8258-199b05efb299" />


7. Media folder

The /media folder is used as a mount point for removable storage devices such as USB drives, CDs/DVDs, or other removable media.

Think of it as a temporary access point where Linux attaches external storage.

<img width="795" height="506" alt="Screenshot 2026-10-09 021944" src="https://github.com/user-attachments/assets/74c37f6b-ec30-412e-b51a-8d32e30afab5" />


8. Mount - Mnt folder

In Linux, a disk or partition is not automatically accessible just because the operating system can see it.

Mounting means connecting a filesystem to a directory so that you can access its files.

When you mount another filesystem onto directory, that directory becomes the access point to the other storage.

<img width="795" height="507" alt="Screenshot 2026-10-09 022333" src="https://github.com/user-attachments/assets/03604bf6-b85b-41f6-b741-5cdcd8a68fc0" />


9. srv folder

The /srv folder is intended to store data that is served by a server to other systems or users over a network.

/srv stands for service.

suppose your Linux server is running a website:

<img width="597" height="132" alt="image" src="https://github.com/user-attachments/assets/586596d5-3e8d-4440-b693-4bbad4e6184e" />

The web server could serve these files to users accessing your website.

<img width="797" height="515" alt="Screenshot 2026-10-09 022449" src="https://github.com/user-attachments/assets/f867f2d7-6cfe-4871-8da3-abd2f72596df" />


10. TMP folder

The /tmp folder is used to store temporary files created by the operating system, applications, and users.

tmp stands for temporary.

Think of it as a temporary workspace on your Linux server. Programs can create files there while performing tasks and remove them when those files are no longer needed.

<img width="802" height="510" alt="Screenshot 2026-10-09 022641" src="https://github.com/user-attachments/assets/3a7939c2-5045-4ed5-944a-06fce7feaa49" />


11. Run folder

The /run folder stores temporary runtime information about the Linux system and its running services.

It contains information that programs and services need while the server is running, such as process IDs, socket files, and service status information.

<img width="802" height="512" alt="Screenshot 2026-10-09 022544" src="https://github.com/user-attachments/assets/2c974e35-c167-4e09-82c3-a36f02cc0aa1" />



12. User - Usr folder

The /usr folder contains many applications, commands, libraries, and read-only data used by the Linux operating system and installed software.

One important point: /usr does not mean the current user's personal folder. It is a system directory.

<img width="802" height="516" alt="Screenshot 2026-10-09 022926" src="https://github.com/user-attachments/assets/39eefd08-38a4-4795-97a9-b2ee90b68016" />



13. var folder

The /var folder stores data that frequently changes while the Linux server is running.

var stands for variable.

<img width="801" height="507" alt="Screenshot 2026-10-09 022811" src="https://github.com/user-attachments/assets/8b10d063-2e76-4a96-a0e9-15a05f91767b" />








