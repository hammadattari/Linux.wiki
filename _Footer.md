# Step-by-step Guide to Create New Partition when we Add new hard disk within Linux

![MindMapLVM](https://github.com/hammadattari/Linux/assets/44769452/c499ae23-fddb-40a0-b752-7502beab51ea)

1. ## Start fdisk:
    - sudo fdisk /dev/sdb (replace /dev/sdb with your disk device)
2. ## To create a new partition, use the following parameters:
- n (create a new partition)
- p (make it a primary partition)
- 1 (assign it as partition number 1)
- 2048 (set the first sector)
- +100G (specify the partition size)
3. ## Set the partition type to LVM:
 - t (change partition type)
 - 8e (LVM partition type)
4. ## Write changes:
  - w (make revisions)