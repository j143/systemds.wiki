
Increase EC2 volume size:

More info

```console
$ df -i
Filesystem      Inodes IUsed   IFree IUse% Mounted on
udev           7842708   308 7842400    1% /dev
tmpfs          7846365   452 7845913    1% /run
/dev/xvda1     1024000 89060  934940    9% /
tmpfs          7846365     1 7846364    1% /dev/shm
tmpfs          7846365     3 7846362    1% /run/lock
tmpfs          7846365    18 7846347    1% /sys/fs/cgroup
/dev/loop0         474   474       0  100% /snap/snapd/11588
/dev/loop1          16    16       0  100% /snap/amazon-ssm-agent/3552
/dev/loop2       10790 10790       0  100% /snap/core18/1997
tmpfs          7846365    11 7846354    1% /run/user/1000
```

after volume to `30 GB`

see https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html

```console
~$ df -hT
Filesystem     Type      Size  Used Avail Use% Mounted on
udev           devtmpfs   30G     0   30G   0% /dev
tmpfs          tmpfs     6.0G  744K  6.0G   1% /run
/dev/xvda1     ext4      7.7G  7.7G     0 100% /
tmpfs          tmpfs      30G     0   30G   0% /dev/shm
tmpfs          tmpfs     5.0M     0  5.0M   0% /run/lock
tmpfs          tmpfs      30G     0   30G   0% /sys/fs/cgroup
/dev/loop0     squashfs   33M   33M     0 100% /snap/snapd/11588
/dev/loop1     squashfs   56M   56M     0 100% /snap/core18/1997
/dev/loop2     squashfs   34M   34M     0 100% /snap/amazon-ssm-agent/3552
tmpfs          tmpfs     6.0G     0  6.0G   0% /run/user/1000
```


```
$ lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
loop0     7:0    0 32.3M  1 loop /snap/snapd/11588
loop1     7:1    0 55.5M  1 loop /snap/core18/1997
loop2     7:2    0 33.3M  1 loop /snap/amazon-ssm-agent/3552
xvda    202:0    0   30G  0 disk
└─xvda1 202:1    0    8G  0 part /
```

```

$ sudo growpart /dev/xvda 1
sudo: unable to resolve host ip-10-0-0-14: Resource temporarily unavailable
mkdir: cannot create directory ‘/tmp/growpart.1598’: No space left on device
FAILED: failed to make temp dir

```

DHCP option sets:

https://docs.aws.amazon.com/vpc/latest/userguide/VPC_DHCP_Options.html#CreatingaDHCPOptionSet

https://stackoverflow.com/questions/33441873/aws-error-sudo-unable-to-resolve-host-ip-10-0-xx-xx


**Expanding volume:**

Amazon EC2 - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html
Google Cloud VM - https://cloud.google.com/compute/docs/disks/working-with-persistent-disks#resize_pd