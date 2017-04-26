# 1.注意
 rbd-nbd 二进制必须替换为有锁增强的版本(do_map 自带加锁)

 patch:

```c++
// rbd-nbd.cc
static int do_map()
{
   ....
  read_only = snapname.empty() ? 0 : 1;
  r = ioctl(nbd, BLKROSET, (unsigned long) &read_only);
  if (r < 0) {
    r = -errno;
    goto close_nbd;
  }
   r = ioctl
   .....
//Peng add exclusive lock during map
   r = image.lock_exclusive("db");
   if (r < 0) {
     cerr << " rbd-nbd: peng image.exclusive_lock fail " << std::endl;
     dout(0) <<" rbd-nbd terminating due to peng image.exclusive_lock fail "<<dendl;
     goto close_nbd;
   }
   .....
} 
```

# 2. 编译rpm包

```shell
$ git clone https://github.com/yanghonggang/rbd-docker-plugin-nbd.git rbd-docker-plugin
$ cd rbd-docker-plugin
$ make rpms
...
$ls rpmbuild/RPMS/x86_64/
rbd-docker-plugin-1.5.2-1.el7.centos.x86_64.rpm  rbd-docker-plugin-debuginfo-1.5.2-1.el7.centos.x86_64.rpm
```

 # 3. 安装使用

```shell
rpm -ivh *.rpm
systemctl enable
systemctl start rbd-docker-plugin
```

需要重新启动使用了rbd卷的container 或者重启docker daemon 

# 4. docker container 创建参数说明

```shell 
# docker run --name disk22 --volume-driver rbd -v mpool/disk2@1000:/root/hehe -it anna /bin/bash

--volume-driver rbd // 表示要使用 rbd-docker-plugin作为volume的后端
-v 中 mpool 为用于创建 image 的 ceph pool
     disk2为image的名字
     1000为1000MB
/root/hehe 为container内部的映射目录
```

# 5.所有可配置条目

```shell
# rbd-docker-plugin -h
Usage of rbd-docker-plugin:
 -cluster string
    xtao ceph cluster (default "xtao")
 -config string
    Xtao ceph cluster config (default "/etc/ceph/xtao.conf")
 -create
    Can auto Create RBD Images (default true)
 -debug
    Debug output
 -fs string
    FS type for the created RBD Image (must be xfs now) (default "xfs")
 -go-ceph
    Use go-ceph library
 -logdir string
    Logfile directory (default "/var/log")
 -mount string
    Mount directory for volumes on host (default "/var/lib/docker-volumes")
 -name string
    Docker plugin name for use on --volume-driver option (default "rbd")
 -plugins string
    Docker plugin directory for socket (default "/run/docker/plugins")
 -pool string
    Default Ceph Pool for RBD operations (default "rbd")
 -remove value
    Action to take on Remove: ignore, delete or rename (default ignore)
 -size int
    RBD Image size to Create (in MB) (default: 20480=20GB) (default 20480)
 -use-nbd
    Use rbd-nbd to map RBD Image (default true)
 -user string
    Ceph user (default "admin")
 -version
    Print version
```