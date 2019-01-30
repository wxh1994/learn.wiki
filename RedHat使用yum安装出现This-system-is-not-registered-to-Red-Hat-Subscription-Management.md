# 现象
* [root@bogon ~]# yum install gcc-c++
* 已加载插件：langpacks, product-id, search-disabled-repos, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.
没有已启用的源。
执行 "yum repolist all" 查看您拥有的源。
您可以用 yum-config-manager --enable &lt;源名&gt; 来启用源
# 解决
## 查找所安装的yum包
* [root@bogon ~]# rpm -qa|grep yum
* yum-utils-1.1.31-34.el7.noarch
* PackageKit-yum-1.0.7-5.el7.x86_64
* yum-3.4.3-132.el7.noarch
* yum-metadata-parser-1.1.4-10.el7.x86_64
* yum-rhn-plugin-2.0.1-5.el7.noarch
* yum-langpacks-0.4.2-4.el7.noarch
## 卸载这些包
* [root@bogon ~]# rpm -qa|grep yum|xargs rpm -e --nodeps
* 警告：/etc/yum/pluginconf.d/langpacks.conf 已另存为 /etc/yum/pluginconf.d/langpacks.conf.rpmsave
## 检查是否卸载完
* [root@bogon ~]# rpm -qa|grep yum
