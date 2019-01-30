# 现象
* [root@bogon ~]# yum install gcc-c++
* 已加载插件：langpacks, product-id, search-disabled-repos, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.
没有已启用的源。
执行 "yum repolist all" 查看您拥有的源。
您可以用 yum-config-manager --enable &lt;源名&gt; 来启用源
# 解决
## 一下载并安装yum包
 1. 查找所安装的yum包
* [root@bogon ~]# rpm -qa|grep yum
* yum-utils-1.1.31-34.el7.noarch
* PackageKit-yum-1.0.7-5.el7.x86_64
* yum-3.4.3-132.el7.noarch
* yum-metadata-parser-1.1.4-10.el7.x86_64
* yum-rhn-plugin-2.0.1-5.el7.noarch
* yum-langpacks-0.4.2-4.el7.noarch
2. 卸载这些包
* [root@bogon ~]# rpm -qa|grep yum|xargs rpm -e --nodeps
* 警告：/etc/yum/pluginconf.d/langpacks.conf 已另存为 /etc/yum/pluginconf.d/langpacks.conf.rpmsave
3. 检查是否卸载完
* [root@bogon ~]# rpm -qa|grep yum

4. 下载所需的rpm包
http://mirrors.kernel.org/centos/ 到此目录下查找yum、yum-plugin-fastestmirror、yum-metadata-parser、python-urlgrabber这四个软件包下载。
依次运行：
*  wget https://mirrors.edge.kernel.org/centos/7.6.1810/os/x86_64/Packages/yum-metadata-parser-1.1.4-10.el7.x86_64.rpm 
*  wget https://mirrors.edge.kernel.org/centos/7.6.1810/os/x86_64/Packages/python-urlgrabber-3.10-9.el7.noarch.rpm 
*  wget https://mirrors.edge.kernel.org/centos/7.6.1810/os/x86_64/Packages/yum-plugin-fastestmirror-1.1.31-50.el7.noarch.rpm
*  wget https://mirrors.edge.kernel.org/centos/7.6.1810/os/x86_64/Packages/yum-3.4.3-161.el7.centos.noarch.rpm 
下载完成：
* [root@bogon download]# ll
* 总用量 1444
* -rw-r--r--. 1 root root  110944 11月 12 23:19 python-urlgrabber-3.10-9.el7.noarch.rpm
* -rw-r--r--. 1 root root 1296152 11月 12 23:27 yum-3.4.3-161.el7.centos.noarch.rpm
* -rw-r--r--. 1 root root   28348 7月   4 2014 yum-metadata-parser-1.1.4-10.el7.x86_64.rpm
* -rw-r--r--. 1 root root   34500 11月 12 23:27 yum-plugin-fastestmirror-1.1.31-50.el7.noarch.rpm
5. 安装
依次运行
* rpm -ivh yum-metadata-parser-1.1.4-10.el7.x86_64.rpm
*  rpm -ivh --force python-urlgrabber-3.10-9.el7.noarch.rpm 
*  rpm -ivh yum-plugin-fastestmirror-1.1.31-50.el7.noarch.rpm yum-3.4.3-161.el7.centos.noarch.rpm 
其中运行第三条汇报如下问题
* [root@bogon download]# rpm -ivh yum-plugin-fastestmirror-1.1.31-50.el7.noarch.rpm yum-3.4.3-161.el7.centos.noarch.rpm 
* 警告：yum-plugin-fastestmirror-1.1.31-50.el7.noarch.rpm: 头V3 RSA/SHA256 Signature, 密钥 ID f4a80eb5: NOKEY
* 错误：依赖检测失败：
* 	rpm >= 0:4.11.3-22 被 yum-3.4.3-161.el7.centos.noarch 需要
解决方法如下
* wget http://mirrors.163.com/centos/7/os/x86_64/Packages/rpm-4.11.3-35.el7.x86_64.rpm  
* rpm -Uvh rpm-4.11.3-35.el7.x86_64.rpm --nodeps
然后再次运行
*  rpm -ivh yum-plugin-fastestmirror-1.1.31-50.el7.noarch.rpm yum-3.4.3-161.el7.centos.noarch.rpm 
## 二更新yum源

在里面找到对应版本下载repo文件，把它放在/etc/yum.repos.d/下面，然后打开文件将里面$releasever全部修改为版本号6








