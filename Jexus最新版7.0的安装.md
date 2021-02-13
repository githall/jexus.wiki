Jexus最新版7.0的安装
Jexus的手工安装或更新步骤（以Jexus v7.0为例）：
1、获取：cd /tmp && wget https://linuxdot.net/down/jexus-7.0.x-x64.tar.gz
2、解压：sudo tar -zxvf jexus-7.0.x-x64.tar.gz
3、移动：sudo mv jexus /usr/
4、初始：cd /usr/jexus && sudo ./jws init
强调：如果之前安装有其它版本的Jexus，在安装新版前应该停止旧版Jexus运行，并将 /usr/jexus 文件夹更名备份。
关于Jexus的系统服务操作要点
之前，Jexus开机自启动的实现是在 /etc/rc.local 中添加 “/usr/Jexus/jws start” 启动命令实现的，为了更符合当代linux操作习惯，新版Jexus添加了systemd 服务脚本（jws.service），以方便大家将Jexus作为系统服务进行管理。

一、有关操作：
1，服务安装：sudo systemctl enable /usr/jexus/jws.service

2，服务卸载：sudo systemctl disable jws.service

3，服务启动：sudo systemctl start jws

4，服务重启：sudo systemctl restart jws

5，服务停止：sudo systemctl stop jws

二、要点：
1、服务安装前一定要注意：

1）查看 /usr/jexus文件夹中是否存在jws.service 文件，如果没有这个文件，请重新安装Jexus。

2）一定要运行一次初始化命令：sudo /usr/Jexus/jws init

2、安装为服务后，下列命令不要再使用：

sudo /usr/Jexus/jws start

sudo /usr/Jexus/jws stop

sudo /usr/Jexus/jws restart