Welcome to the afan wiki!

# win10上linux子系统的开启、升级及使用

## 开启win10内置linux子系统

1. “设置”->“更新和安全”->“开发者选项”->选择“开发人员模式”。
2. “控制面板”->“程序”->点选“启用或关闭Windows功能”->选中“适用于Linux的Windows子系统”->点“确定”。
3. 重启计算机后，若无预装系统，则先通过Windows应用商店下载一个Linux分发版。
4. 下载完成后，点击启动，启动完成后按照提示输入用户名和密码，之后就进入Linux系统了。
5. 系统软件更新，apt-get。
6. 子系统环境(lxss目录)备份：`xcopy %localappdata%\lxss %localappdata%\lxss.bak /D`。

## Linux子系统升级

* 查看当前Linux系统版本：`lsb_release -a`
* 使用lxrun移除旧版（注意不是在Bash中），命令提示符下：`lxrun /uninstall /full /y`
> 将卸载Windows中的Linux系统，包括删除Linux系统环境以及所有应用程序和用户数据。
* 通过Windows应用商店下载新的Linux分发版

# Linux子系统安装图形化界面

## 使用本机远程桌面连接方式

* 准备：使用国内软件源
1. 在资源管理器中打开：C:\Users\<你的username>\AppData\Local\Packages\<你安装的Linux分发版>\LocalState\rootfs\etc\apt\sources.list
2. “#”号注释掉官方源，追加国内源。（参考：[中科大源镜像](https://mirrors.ustc.edu.cn/repogen/)）
* 安装Linux图形化界面（根据个人喜好apt-get）
* 安装并配置xrdp
> Xrdp允许Windows或Linux系统通过远程桌面的方式来访问另外一台主机。
1. 安装xrdp：`sudo apt-get install xrdp`
2. 设置使用3390端口：`sudo sed -i 's/port=3389/port=3390/g' /etc/xrdp/xrdp.ini`
3. 重启xrdp服务：`sudo service xrdp restart`
> 可能有防火墙提示，允许就好
* 启动远程桌面
1. 点击“显示选项”->填入“本机IP:3390”->填入Linux子系统用户名->点击“连接”
2. 输入Linux子系统密码，点击“确定”
3. 享受吧
4. 再买个显示器
5. 享受吧！！！