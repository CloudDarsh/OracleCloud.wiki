# Steps to Resize Block Volumes

Initially, we will resize the block volume in OCI


## Step 1 : Increase size in console


Select the **Edit** option on the **Block Volume** page.

<img width="1280" height="720" alt="darsh  (33)" src="https://github.com/user-attachments/assets/8c9f322d-a8db-4fc4-8185-b9be62ad014d" />




Enter the **new size** you want for the volume

and click on **save changes**.


<img width="1280" height="720" alt="darsh  (34)" src="https://github.com/user-attachments/assets/683766bf-ee36-4957-b165-2be15703f39d" />



## Step 2 : Increase Disk Size 

"Next, 
we will receive a **rescan commands** that needs to be **run in PuTTY** to increase the size of the block volume.


![image](https://github.com/user-attachments/assets/a7a20102-69b6-4c13-bb63-f8a816fec186)


But before running this command, 
we will **check the size** of **block volume**

```
lsblk
```


![image](https://github.com/user-attachments/assets/bae26e16-a894-4e53-ae8b-8366cc142b25)


and we also check the **current size of the specific disk** we want to increase


```
lsblk -ap /dev/sdb | head -2
```


![image](https://github.com/user-attachments/assets/6fc52372-c464-4b86-b9e3-cab3b46a029a)




Now,
**Edit** the copied **rescan command** according to the **current requiremen**t (i.e., which disk we want to upgrade)


```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```


```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan1
```

and then run lsblk command to check disk size is increased or not

```
lsblk
```

```
lsblk -ap /dev/sdb | head -2
```


here we can see
**disk size** is **increased**

![image](https://github.com/user-attachments/assets/07c538d4-6e0a-4ad4-8b21-9dfc5be2fa2e)


But **logical volume** is still **not increased**


![image](https://github.com/user-attachments/assets/e79f4cbe-f0da-458c-8388-095074f5c026)


## Step 3 : Verify whether the partition exists




```
sudo parted /dev/sdb print
```

In the screen below, 
we can see that the **size** of the partition remains the **same as before**.


![image](https://github.com/user-attachments/assets/7abb09c9-c8bb-4178-ba22-1f5bb53b4252)



## Step 4 : Increase the partition to new size


Now **grow** the **partition**


```
sudo growpart /dev/sdb 1
```

below
we can see **old and new size** of partition


![image](https://github.com/user-attachments/assets/f1500698-3ef1-432e-92d5-8ab670db6501)



Again **run** the **partition command** and **check the size** of part


```
sudo parted /dev/sdb print
```

Now **size of the partition** is **increased**



![image](https://github.com/user-attachments/assets/79b5f13c-d3f5-46b7-94aa-57810a580399)


Run **lsblk** command and **check size** of **disk and partition**

```
lsblk
```


As we can see,
the **size** has **increased**

![image](https://github.com/user-attachments/assets/d220272d-73f4-4250-8c5d-b39e3db2e0a9)



Now,
run the command to **display** detailed information about a **specific logical volume** (lv_u01) in a volume group (vg_u01)


```
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```



The **logical volume** is **still the same** as before; it has not increased yet



![image](https://github.com/user-attachments/assets/e8b36eb9-bcd1-4682-903c-4030a5c13e02)


next, we **Resize the Physical Volume**

```
pvresize /dev/sdb1
```

```
pvdisplay /dev/sdb1
```


**Physical volume** still display the **old volume** in **allocated PE**



![image](https://github.com/user-attachments/assets/9ed2bf65-4443-4ce8-947c-a78662601ec6)


we can check **volume group allocated PE** also


```
vgdisplay vg_u01
```

in below screen, we can see **total PE,allocated PE and free PE**



![image](https://github.com/user-attachments/assets/3ee214b0-3642-4f39-be9b-406db1d5efab)


As we can see below, **Logical volume** is **still not increased**


![image](https://github.com/user-attachments/assets/f95ae70d-6df4-4f9c-a157-c51ab699ac6d)



![image](https://github.com/user-attachments/assets/f6c20766-fcb2-44c0-9a5f-efd437d3c81b)


Now, 
we **Extend** the **Logical volume**

```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```


![image](https://github.com/user-attachments/assets/0a458d70-5a9b-4017-a01b-83b4f822167d)



**Logical volume** is increased now 

![image](https://github.com/user-attachments/assets/928a0ffe-cb92-4fa9-9f52-70864040ebea)


But **df –h** still **shows** the **old value**

![image](https://github.com/user-attachments/assets/67de4bd9-7c3e-423a-910d-0582e8503f8a)


The **last step** is to **resize the file system** to **extended 10 gb with right file format**

```
resize2fs /dev/mapper/vg_u01-lv_u01
```


![image](https://github.com/user-attachments/assets/d517a152-bac8-4410-855a-8a740688bc46)


Finally, as shown in the screen below,
 running **df -h** confirms that the **logical volume** has been **extended** to the **required size**


![image](https://github.com/user-attachments/assets/b6e31967-dfe8-4629-9f46-39420a7e4c32)