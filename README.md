# DiskPartitioning_LVM

Overview
This project demonstrates disk partitioning using fdisk and dynamic storage management using Logical Volume Manager (LVM) on Linux, including creating, extending, shrinking, and migrating Logical Volumes (LVs) while maintaining data integrity.

Prerequisites
Linux Virtual Machine (e.g., Ubuntu)
Secondary virtual disk attached (e.g., /dev/sdb or /dev/nvme0n2)
lvm2 package installed:
sudo apt update && sudo apt install -y lvm2


Implementation Steps
1. Identify Attached Disks
lsblk
sudo fdisk -l
(Replace /dev/sdb below with your actual secondary disk name.)

2. Partition Disk with fdisk
sudo fdisk /dev/sdb
Create partitions (n -> primary -> +4G for sdb1, +3G for sdb2).
Set partition type (t -> 8e for Linux LVM).
Write changes (w) and refresh partition table:
sudo partprobe /dev/sdb


3. Configure LVM (PV, VG, LV)
# Create Physical Volume
sudo pvcreate /dev/sdb1

# Create Volume Group
sudo vgcreate vg_project /dev/sdb1

# Create Logical Volume (2 GB)
sudo lvcreate -L 2G -n lv_data vg_project

# Format and Mount
sudo mkfs.ext4 /dev/vg_project/lv_data
sudo mkdir -p /mnt/lvm_data
sudo mount /dev/vg_project/lv_data /mnt/lvm_data


4. Extend, Shrink, and Migrate Volumes

Extend LV & Filesystem (+1 GB):

sudo lvextend -r -L +1G /dev/vg_project/lv_data


Shrink LV & Filesystem (to 2 GB):

sudo umount /mnt/lvm_data
sudo e2fsck -f /dev/vg_project/lv_data
sudo resize2fs /dev/vg_project/lv_data 2G
sudo lvreduce -L 2G /dev/vg_project/lv_data
sudo mount /dev/vg_project/lv_data /mnt/lvm_data


Migrate Data Between Physical Volumes:

sudo pvcreate /dev/sdb2
sudo vgextend vg_project /dev/sdb2
sudo pvmove /dev/sdb1 /dev/sdb2
sudo vgreduce vg_project /dev/sdb1


5. Validate Data Integrity

# Generate test file & checksum before storage changes
echo "LVM Integrity Check" > /mnt/lvm_data/test.txt
sha256sum /mnt/lvm_data/test.txt > /tmp/checksum.txt

# Verify checksum after extend/shrink/migration
sha256sum -c /tmp/checksum.txt


Verification Commands

lsblk
sudo pvs && sudo vgs && sudo lvs
df -h /mnt/lvm_data

Contributors Shina Katoch Shwet Diwedi Soumya Ranjan

💿Acknowledgment L&T EduTech provided the needed coursework for this group project.

