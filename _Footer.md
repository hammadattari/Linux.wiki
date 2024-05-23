# Step-by-step Guide to Create New Partition when we Add new hard disk within Linux

![MindMapLVM](https://github.com/hammadattari/Linux/assets/44769452/6e159643-83a7-4bc7-8fa3-1f1af3fe1c8c)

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
## When adding a new hard drive to an Ubuntu server, the best way to create partitions with LVM (Logical Volume Manager) is to follow these steps:

1. ### Install LVM:
    - sudo apt-get install lvm2 (if not already installed)
2. ### Create a physical volume (PV):
    - sudo pvcreate /dev/sdb (replace /dev/sdb with your new disk device)
3. ###  Create a volume group (VG):
    - sudo vgcreate myvg /dev/sdb (replace myvg with your desired VG name)
4. ### Create logical volumes (LVs):
    - sudo lvcreate -n mylv -l +100%FREE  myvg
    - sudo lvcreate -n mylv -L 100G myvg (replace mylv with your desired LV name and 100G with your desired size)
5. ### Format and mount the LV:
    - sudo mkfs.ext4 /dev/myvg/mylv
    - sudo mount /dev/myvg/mylv /mnt
6. ### Add the LV to the fstabe for persistent mount:
    - sudo lsblk -o +UUID (get the UUID of the LV)
    - sudo UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx\t/mnt/data\text4\tdefaults\t0\t0 (\t means press a tab)
    - e.g. UUID=30dbec69-b3d0-4ac3-9619-cf4a534bca09       /mnt    ext4    defaults        0       0
7. ### Verify the deletion or mounted on /mnt
    - df -h
    - ls -al /mnt (files are shown)
