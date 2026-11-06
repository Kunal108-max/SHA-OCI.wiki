# What is Block Volume

In OCI, a Block Volume is virtual storage that you can attach to a Compute Instance (server). It works like an additional hard disk installed in your computer or server.

A Block Volume Backup is a copy of that storage, which you can use to restore your data if the original volume is damaged, deleted, or lost.


# Create a Block Volume in OCI


Click on storage in menu then click on block volume under block storage.

Select compute and storage compartment and click on create block volume

<img width="1912" height="597" alt="image" src="https://github.com/user-attachments/assets/dd6212d2-ed07-458b-9b6e-533422934225" />


Create block volume name, select AD (instance created and block volume must have same AD), user can select size by clicking on custom

<img width="1390" height="692" alt="image" src="https://github.com/user-attachments/assets/a964d502-e658-4952-a808-ef054e1e697b" />


Select Backup policy as Gold

Gold - Daily incremental backups at midnight. Retain 7 days. Weekly incremental backups. at midnight sunday. Retain 4 weeks. Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 years.

Silver - Weekly incremental backups. at midnight sunday. Retain 4 weeks. Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 years.

Bronze - Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 years.


User can enable toggle switch to replicate same block volume in another AD.

Select oracle managed keys - oracle will protect the data stored in block volume using encryption key that oracle maintains internally.


<img width="1387" height="592" alt="image" src="https://github.com/user-attachments/assets/d9971ce9-b1cc-4011-b3b1-7ce2c6425740" />


Click on create.

<img width="1585" height="747" alt="image" src="https://github.com/user-attachments/assets/69f5b998-e71d-4fbe-8c7c-5373516a236f" />


Open created instance and click on attach block volume.

select compartment and block volume name

<img width="1002" height="695" alt="image" src="https://github.com/user-attachments/assets/976da9ce-ab99-4f1e-aed0-d38a1ea287b7" />


Select attachment type as ISCSI that support connection to all operating system except windows and other paravirtualized supports only oracle-linux

Select access type as read/write

<img width="1292" height="672" alt="image" src="https://github.com/user-attachments/assets/347e3d6f-5e97-4337-b094-4b195b507ce9" />

Click on create

<img width="1320" height="297" alt="image" src="https://github.com/user-attachments/assets/70fcde8c-ac91-4388-b723-41037adfe75b" />



Now following are the steps to connect in linux
1.Attach block volume
2.Mounting block volume
3.Create new partition
4.Create physical volume
5.Create volume group
6.Create logical volume
7.Format logical volume
8.Mounting logical volume


Copy ISCSI command to attach the block volume in server

<img width="1057" height="652" alt="image" src="https://github.com/user-attachments/assets/f1faabcb-03c0-4654-a0f7-8e231b167cb1" />


Paste the command in server to attach the block volume

<img width="802" height="497" alt="image" src="https://github.com/user-attachments/assets/b65936de-d0f9-46a2-9913-dee2fd411a6b" />


<img width="802" height="500" alt="image" src="https://github.com/user-attachments/assets/20b72c95-f49e-4154-ae80-485b7aed0881" />


Check disk space used in server if 50gb of block volume is attached

<img width="772" height="502" alt="image" src="https://github.com/user-attachments/assets/6ad42bee-3b8d-425f-b399-bebddcfed3f2" />


Creating partition

<img width="1846" height="1007" alt="image" src="https://github.com/user-attachments/assets/742c276c-ca93-43ed-9997-657232e22a3f" />


<img width="1786" height="1017" alt="image" src="https://github.com/user-attachments/assets/f93babee-fb7d-45bf-8f27-9899e9e62eba" />


Create Physical volume

<img width="797" height="506" alt="image" src="https://github.com/user-attachments/assets/20d99fc8-dfe5-4757-9d02-700096ce01ad" />


Create physical volume group

<img width="792" height="446" alt="image" src="https://github.com/user-attachments/assets/39f7d2e9-a007-4911-bde3-c6ab45cb21db" />


Create logical volume

<img width="792" height="507" alt="image" src="https://github.com/user-attachments/assets/cda93f7c-7084-4f50-ac3e-d78a0a127e72" />


Mapping logical volume under logical volume group

<img width="777" height="505" alt="image" src="https://github.com/user-attachments/assets/dc206498-7fe5-4dd4-a61d-ce92decb136c" />


Creating file system

<img width="781" height="507" alt="image" src="https://github.com/user-attachments/assets/a72e3d87-9e1b-48de-baa4-708755c05d71" />



Create new folder and mount logical volume under this folder

<img width="797" height="512" alt="image" src="https://github.com/user-attachments/assets/13c6be91-a544-4b8f-acdb-69c23785b2de" />


Now to fix permanently

<img width="1002" height="1012" alt="image" src="https://github.com/user-attachments/assets/58bc432c-8de0-45d7-883e-82146da246fc" />




Always reboot server.

<img width="1892" height="812" alt="image" src="https://github.com/user-attachments/assets/d3e060b1-1b59-400a-be0d-87cdb81553d4" />


Now, open duplicate session of linux and check again

<img width="1362" height="746" alt="image" src="https://github.com/user-attachments/assets/3ed5540a-224a-4c4f-b7fd-2da4ec6ec3fe" />





















