- 查找未挂载的云盘
```
$ fdisk -l

Disk /dev/xvdb: 200 GiB, 214748364800 bytes, 419430400 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```
/dev/xvdb即为要挂载的设备

- 分区
```
$ fdisk -S 56 /dev/xvdb
```
对数据盘进行分区；根据提示，依次输入“n”，“p”“1”，两次回车，最后“wq”

- 查看分区情况
```
$ fdisk -l

Device     Boot Start       End   Sectors  Size Id Type
/dev/xvdb1       2048 419430399 419428352  200G 83 Linux
```

- 格式化磁盘
```
$ mkfs.ext4 /dev/xvdb1
```

- 挂载
```
$ mkdir /data_0
$ mount /dev/xvdb1 /data_0
```
- 检查挂载
```
$ df -h

Filesystem      Size  Used Avail Use% Mounted on
/dev/xvdb1      197G   60M  187G   1% /data_0
```

- 设置开机自动挂载
```
$ vim /etc/fstab

/dev/xvdb1      /data_0         ext4    defaults                 0       0
```