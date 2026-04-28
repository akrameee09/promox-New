# promox-New

## Proxmox-Notes

#For disable/enable protection from VM

```
qm set <VMID> -protection 1   # Enable protection
qm set <VMID> -protection 0   # Disable protection
```

# Auto apt update disable command 

```
systemctl disable --now apt-daily.service
systemctl disable --now apt-daily.timer
systemctl disable --now apt-daily-upgrade.service
systemctl disable --now apt-daily-upgrade.timer

```

# If you want to format the disk  please follow the below steps 
```
lsblk
```
![image](https://github.com/user-attachments/assets/c0f37e54-bc2b-46eb-837d-8deacf0ade56)

![image](https://github.com/user-attachments/assets/4eb1f0ce-d355-4240-bc0e-f8a0438e3a1d)

![image](https://github.com/user-attachments/assets/10684672-e546-426c-a7d5-eff093a4df5d)

# To remove a node from a Proxmox cluster
```
systemctl stop pve-cluster corosync
systemctl disable pve-cluster corosync
rm -rf /etc/pve/corosync.conf
rm -rf /etc/corosync/*
systemctl stop pve-cluster
rm -rf /var/lib/pve-cluster/
systemctl restart pve-cluster
reboot

```
#To delete a specific Node from your Proxmox cluster, you can use the following commands step by step.Here I am removing node 4

```
systemctl stop pve-cluster
systemctl stop corosync
pvecm delnode node-04
rm -rf /etc/pve
rm -rf /etc/corosync
reboot
```

# process of removing  a Ceph OSD for Proxmox Cluster
```
ceph osd out osd.0
ceph osd crush remove osd.0
ceph auth del osd.0
ceph osd rm osd.0
```
#Node remove OSD
```
ceph mon remove node-04
ceph osd crush remove node-04
```

```
#cluster restart command
```
systemctl restart pve-cluster
systemctl restart pvedaemon
systemctl restart pveproxy

```

## Increasing volume with LVM (Logical Volume Manager) involves extending the logical volume and resizing the filesystem
#Here sda3 (which means : specific directory name)
```
parted /dev/sda print
parted /dev/sda
print
resizepart 3 100%
pvresize /dev/sda3
lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
resize2fs /dev/ubuntu-vg/ubuntu-lv
```
### When shifting a VM from one Proxmox node to another, especially with a CD disk, there might be a need to adjust the OS bootloader configuration depending on the Proxmox version you're using. Here's how you can handle.

### Here 183 means VM ID (after restoration ) and you need to configure it from proxmox shell 

![image](https://github.com/user-attachments/assets/351d0ebb-3d2f-490b-ac26-58674df77e98)

### Proxmox High Availability (HA) encountered an issue when trying to stop the HA service for a specific VM-ID. Here VM 119 ( my running VM ID ) 
```
ha-manager set vm:141 --state disabled
qm stop 141
ha-manager set vm:141 --state started
ha-manager remove 141
qm destroy 141 --purge
```
### reverse copy (SCP from one proxmox to another in a different method ) takes data from 151.81 servers and transfers to 172.30.30.14 servers. so command execute from 172.31.31.14 
```
rsync -avzP -e "ssh -p 60222" root@103.57.151.81:/var/lib/vz/dump/vzdump-qemu-103-2024_12_17-10_35_56.vma.zst /var/lib/vz/dump/
```
```
ceph mon remove node-01
```
```
ceph mon dump
```
```
nano /etc/ceph/ceph.conf
```
remove node
```
rm -rf /etc/pve/nodes/node-03
```
```
ceph osd crush remove node-03
```
```
nano /etc/ceph/ceph.conf
```
```
/var/lib/ceph/mon
```

```
nano /etc/ssh/sshd_config.d/
```

```
#From New OS remove disk old
```
````
lsblk
```
dmsetup remove ceph--448ed526--086d--47ca--a94c--ef2146536c75-osd--block--01f713d6--1965--468e--86f2--b24a51cc8a71
```
