1. 安装包准备
mysql <a href="https://cdn.mysql.com//Downloads/MySQL-5.7/mysql-5.7.19-linux-glibc2.12-x86_64.tar.gz">下载地址</a>
https://dev.mysql.com/downloads/mysql/

![选择linux版本](http://upload-images.jianshu.io/upload_images/2787821-bf8d576f2ad924ff.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![直接下载](http://upload-images.jianshu.io/upload_images/2787821-38e0e40dd0298d97.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2. 检查环境是否有mysql
```
rpm -qa | grep mysql
cat /etc/group | grep mysql
```
3. 检查mysql组和用户是否存在，如无创建
```
groupadd mysql
useradd -r -g mysql mysql
passwd mysql
```
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/2787821-972a5ab6cc5ec086.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


4. 解压TAR包，更改所属的组和用户
```
tar -xvf mysql-5.7.19-linux-glibc2.12-x86_64.tar.gz 
```
修改权限和组
```

```


