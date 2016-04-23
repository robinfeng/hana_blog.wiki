# SAP Business One 9.2 for HANA 安装笔记

_感谢 Will Weng 的帮助_

---

## 目录

* [下载安装文件][download-files]
* [安装 VMware][Install-VMWare]
* [安装 SUSE Linux Enterprise 11 64 bit][Install-SUSE-Linux-11]
* [安装 Windows Server][Install-Windows-Server]
* [申请许可证][Apply-License]
* [安装截屏 SUSE][SUSE-ScreenShot]
* [安装截屏 Windows][Windows-ScreenShot]
* [遇到过的问题][Install-Issues]

---

## 下载安装文件 [download-files]

* 下载 SUSE Linux Enterprise 11 64 bit

用浏览器访问 https://www.suse.com/slesb1hana, 下载 SUSE Linux Enterprise 11 64 bit 安装镜像 ISO 文件 (SLES11_SP3_B1.x86_64–1.0.31.preload.iso). 

* 下载 SAP 9.2 for HANA 及相关工具

用浏览器访问 [SAP ONE Support Launchpad](https://launchpad.support.sap.com/#/softwarecenter):

- 安装与升级 > By Alphabetical Index (A-Z) > B > SAP B1 ANALYTICS ON SAP HANA > 下载 > SAP B1 ANALYTICS 1.2 ON HANA > 下载 > INSTALLTION: 51050558

- 安装与升级 > By Alphabetical Index (A-Z) > B > SAP BUSINESS ONE PRODUCTS > SAP B1 VERSION FOR SAP HANA > 下载

		- SAP B1 9.2 for HANA > 下载

			- INSTALLTION: 51050324 (51050324_1, 51050324_2)

		- SAP B1 9.2 for HANA > 下载 > SAP HANA PLATFORM EDIT. 1.0 FOR B1 > 下载

			- SAP HANA AFL 1.0 FOR B1:  HANA_AFL100_102P_50-70000758.SAR

			- SAP HANA CLIENT 1.0 FOR B1: 

				- LINUX SUSE ON X86_64 64BIT:  HANA_CLIENT100_102_5-70000737.SAR
				
				- Linux SUSE on IA32 32bit:  HANA_CLIENT100_102_5-70000784.SAR

				- WINDOWS SERVER ON X64 64BIT:  HANA_CLIENT100_102_5-70000783.SAR

			- SAP HANA DATABASE 1.0 FOR B1:  HANA_SERVER100_102_5-70000738.SAR

			- SAP HANA STUDIO 1.0 FOR B1:

				- LINUX SUSE ON X86_64 64BIT:  HANA_STUDIO100_102_5-70000739.SAR

				- WINDOWS SERVER ON IA32 32BIT:  HANA_STUDIO100_102_5-70000781.SAR

				- WINDOWS ON X64 64BIT:  HANA_STUDIO100_102_5-70000740.SAR

- 支持包与补丁 > By Alphabetical Index (A-Z) > SAPCAR > SAPCAR 7.21

		- LINUX ON X86_64 64BIT:  SAPCAR_617-80000935.EXE

		- WINDOWS SERVER ON IA32 32BIT:  SAPCAR_617-80000936.EXE

		- WINDOWS ON X64 64BIT:  SAPCAR_617-80000938.EXE

> **注意**
> 可以根据你所安装的环境, 自行下载相应的版本.

---

## 安装 VMware [Install-VMWare]

VMware Workstation 12 Pro, 并为 SUSE 虚拟机设置:

| | |
|---|---|
|CPU| 8|
|内存| 28GB (不低于 24GB)|
|硬盘| 300GB|
|网络链接| 桥接模式|

---

## 安装 SUSE Linux Enterprise 11 64 bit [Install-SUSE-Linux-11]

使用 ISO 映像文件 **SLES11_SP3_B1.x86_64-1.0.31.preload.iso**

### 网络设置

|  |  |
|---|---|
|Hostname| hana-demo1|
|Domain Name| tech-sonic.net|
|Name Server 1| 202.96.209.133|
|Default Gateway| 192.168.1.8|
|Statically assigned IP Address| 192.168.1.44|
|Subnet Mask| 255.255.255.0|
|Hostname| hana-demo1.tech-sonic.net|

### SAP HANA 分区

| | |
|---|---|
|/usr/sap/|50GB|
|/hana/shared/|1xRAM, 32GB|
|/hana/data/|3xRAM, 96GB|
|/hana/log/|1xRAM, 32GB|

### Samba for SUSE 安装

为了便于传输安装文件, 建议在 SUSE 系统安装 Samba Server

路径: Computer > YaST > Samba Server

| | |
|---|---|
|Samba Server Type|Not a Domain Controller| 
|Share Name|HANA_DATA_UNITS|
|Share Type|Directory|
|Share Path|/hana/DATA_UNITS|
|Read Only|No|

路径: Computer > YaST > System Services (Runlevel)
找到 smb, 点击 Enable

修改此目录的权限

### 安装 zip 工具

路径: Computer > YaST > Software Management
搜索 zip, 并安装 zip 工具

> 需要用到 SLES-11-SP3-DVD-x86_64-GM-DVD1.ISO

### 调整 SUSE 服务器时间

> 重要:
> 调整 SUSE 服务器时间, 确保其与其它服务器的时间差异小于 180秒

### HANA for SUSE 安装

* 将下载文件复制到 SUSE 的 /hana/DATA_UNITS 目录中, 如下:

```
- /DATA_UNITS
  - /SAPCAR_617-80000935.EXE
  - /HANA_SERVER100_102_5-70000738.SAR
  - /HANA_AFL100_102P_50-70000758.SAR
  - /HANA_CLIENT100_102_5-70000737.SAR
  - /HANA_CLIENT100_102_5-70000784.SAR
  - /Product_920.003.00_CD_1442273_HANA.rar
```

* 用 SAPCAR 将以上 SAR 文件解压

```
hana-demo1:/hana/DATA_UNITS # chmod 755 SAPCAR_617-80000935.EXE
hana-demo1:/hana/DATA_UNITS # ./SAPCAR_617-80000935.EXE -xvf HANA_SERVER100_102_5-70000738.SAR
hana-demo1:/hana/DATA_UNITS # ./SAPCAR_617-80000935.EXE -xvf HANA_AFL100_102P_50-70000758.SAR
hana-demo1:/hana/DATA_UNITS # ./SAPCAR_617-80000935.EXE -xvf HANA_CLIENT100_102_5-70000737.SAR
hana-demo1:/hana/DATA_UNITS # ./SAPCAR_617-80000935.EXE -xvf HANA_CLIENT100_102_5-70000784.SAR
```

* 将 Product_920.003.00_CD_1442273_HANA.rar 解压

* 目录结构如下:

```
- /DATA_UNITS
  - /SAP_HANA_AFL
  - /SAP_HANA_DATABASE (来自于 HANA_SERVER100_102_5-70000738)
  - /SAP_HANA_CLIENT_LINUX32
  - /SAP_HANA_CLIENT_LINUX64
  - /SAP_HANA_STUDIO
  - /Product_920.003.00_CD_1442273_HANA
  - /51050558-SAP_B1_ANALYTICS_ON_SAP_HANA
```

### 在 SUSE 上安装 SAP HANA PLATFORM EDIT.1.0 FOR B1

* 1 安装 SAP_HANA_CLIENT 32bit/64bit

```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_CLIENT_LINUX32
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT_LINUX32 # chmod +x hdbsetup
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT_LINUX32 # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT_LINUX32 # ./hdbinst
```

```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_CLIENT_LINUX64
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT_LINUX64 # chmod +x hdbsetup
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT_LINUX64 # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT_LINUX64 # ./hdbinst
```

* 2 安装 SAP_HANA_DATABASE

```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_DATABASE
hana-demo1:/hana/DATA_UNITS/SAP_HANA_DATABASE # chmod +x hdbsetup
hana-demo1:/hana/DATA_UNITS/SAP_HANA_DATABASE # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_DATABASE # ./hdbinst
```

* SID: DB1
* Instance Number: 00
* Instance Directory: /usr/sap/DB1/HDB00
* Version: 1.00.102.05.1455873859

| | |
|---|---|
|Host Name|hana-demo1|
|Installation Path|/hana/shared|
|SAP HANA System ID|DB1|
|Instance Number|00|
|Database Mode|1 single_container|
|System Usage|2 test|
|System Administrator (db1adm)|q1w2e3Q!W@E#|
|System Administrator Home Directory|/usr/sap/DB1/home|
|System Administrator Login Shell|/bin/sh|
|System Administrator User ID|1000|
|ID of User Group(sapsys)|79|
|Location of Data Volumes|/hana/shared/DB1/global/hdb/data|
|Location of Log Volumes|/hana/shared/DB1/global/hdb/log|
|Restrict maximum memory allocation?|n|
|Database User (SYSTEM) Password|q1w2e3Q!W@E#|
|Restart instance after machine reboot?|y|

* 3 安装 SAP_HANA_AFL
```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_AFL
hana-demo1:/hana/DATA_UNITS/SAP_HANA_AFL # chmod +x hdbinst
hana-demo1:/hana/DATA_UNITS/SAP_HANA_AFL # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_AFL # ./hdbinst
```

| | |
|---|---|
|SAP HANA System ID| DB1|

* 4 安装 HANA Studio

```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_STUDIO
hana-demo1:/hana/DATA_UNITS/SAP_HANA_STUDIO # chmod +x hdbsetup
hana-demo1:/hana/DATA_UNITS/SAP_HANA_STUDIO # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_STUDIO # ./hdbinst
```

| | |
|---|---|
|Installation Path|/usr/sap/hdbstudio|
|Select features to install|1 all All features|

* 5 配置 Script server
	* 打开 HANA studio
	* 打开 'Configuration' 页签
	* 展开 'daemon.ini' 配置文件
	* 展开 'scriptserver' 章节
	* 将参数 'instances' 从 0 改为 1
	* 打开 'Landscape' 页签, 在 'scriptserver' 上点击右键菜单 'Reconfigure Service' 

* 6 安装 Product_920.003.00_CD_1442273_HANA

```
hana-demo1:/hana/DATA_UNITS # cd Product_920.003.00_CD_1442273_HANA
hana-demo1:/hana/DATA_UNITS/Product_920.003.00_CD_1442273_HANA/Packages.Linux/ServerComponents # chmod +x install
hana-demo1:/hana/DATA_UNITS/Product_920.003.00_CD_1442273_HANA/Packages.Linux/ServerComponents # ./install

```

| | |
|---|---|
|Installation Folder|/usr/sap/SAPBusinessOne|
|Network Address|IP Address: 192.168.1.44|
|Port Number|40000|
|Site User Password|
|Specify Security Certificate|Use a self-signed certificate|
|SAP HANA Server| localhost|
|SLD Schema Name|SLDData|
|Database User Name|SYSTEM|
|Password| |
|Port| 30015|
|Restart Database Server|Automatic Restart|
|Backup Folder|/hana/shared/backup.service/backups|
|Log File Folder|/hana/shared/backup.service/logs|
|Working Folder|/tmp/backup.service|
|Maximum Backup Folder Size(MB)| |
|Compress company schema exports|False |
|Windows Domain User Authenticaiton (Single Sign-On)|Do not need domain user authentication|

> 注意
> 若没有配置 Script Server 直接安装 SAP Business One, 会出现以下警告
> Warning: The script server is not running. Start the script server before proceeding (see the Administrator's Guid for details)

* 手工启动 HANA 服务 (可选)

```
# su - db1adm
hana-demo1:/usr/sap/DB1/HDB00> HDB stop
hana-demo1:/usr/sap/DB1/HDB00> HDB start
```

---

### 检查 SUSE 上安装 SAP HANA PLATFORM EDIT.1.0 FOR B1

* 管理 HANA
http://192.168.1.44:8000/sap/hana/xs/formLogin/login.html?x-sap-origin-location=%2Fsap%2Fhana%2Fadmin%2Fcockpit%2F

* 管理 B1
https://192.168.1.44:40000/ControlCenter/

---

## 安装 Windows Server [Install-Windows-Server]

---

### 准备安装 SAP B1 9.2 for HANA（Product_920.003.00_CD_1442273_HANA）

将 51050324 解压缩后, 再将 Product_920.003.00_CD_1442273_HANA.rar 解压至 F:\B1_9.2_onHANA\51050324

* JDK 1.6 / 1.7
http://www.oracle.com/technetwork/java/javase/archive-139210.html

### 安装 HANA Client for Windows

### 准备安装 SAP B1 9.2 for HANA
在 Windows Server 上, 安装 SAP B1 9.2 for HANA.
将 51050324 解压缩后, 再将 Product_920.003.00_CD_1442273_HANA.rar 解压至 F:\B1_9.2_onHANA\51050324

* JDK 1.6 / 1.7
http://www.oracle.com/technetwork/java/javase/archive-139210.html

* HANA Client (32 bit/ 64 bit)

> **注意**
> 32 位和 64 位两个版本都要安装

### 安装 Windows 下的 HANA Studio 

### 安装 Windows 下的 SAP B1 9.2 for HANA
F:\B1_9.2_onHANA\51050324\Setup.exe

> 参见以下截屏

### 安装 SAP B1 Client for HANA

访问以下两个路径安装 32位和 64位 B1 客户端:
\\192.168.1.44\b1_shf\Client, \\192.168.1.44\b1_shf\Client.x64

--- 

## 安装后的工作

### 初始化 B1 分析平台

访问 Analytics Platform, https://192.168.1.44:40000/Enablement/

选择 公司"OEC Computers", 点击"初始化"按钮

---

## 申请许可证 [Apply-License]

### SAP HANA 许可证

* 删除当前的临时 HANA 许可证
SAP HANA Studio > DB1 > 右键菜单 > Properties >> License
点击 Delete License Key

* 安装正式的永久 HANA 许可证
SAP HANA Studio > DB1 > 右键菜单 > Properties >> License
点击 Install License Key

* 重新启动 HANA 服务
SAP HANA Studio > DB1 > 右键菜单 > Stop...
SAP HANA Studio > DB1 > 右键菜单 > Start...

### SAP B1 许可证

打开浏览器访问 https://192.168.1.44:40000/LicenseControCenter/ (大小写敏感), 以 B1SiteUser 用户登录, 申请 SAP B1 许可证.

---

### 重启 Linux 下的 SAP Business One 服务
如果以下的服务发生错误, 你需要重新启动 server tools:· SLD service· License service· SBO Mailer service· Analytics Platform service (SAP Business One analytics powered by SAP HANA) NoteFor release 8.82 as well as release 9.0 PL10 and lower, you can stop and start the analytics platform service using the following commands:o Stop:/etc/init.d/b1adstopo Start:/etc/init.d/b1adstartTo restart the server tools, log on to the Linux server as root or the <sid>adm user (for example, ndbadm) andthen run the following command:/etc/init.d/sapb1servertools restartIn addition, to stop or start the server tools, run the following commands respectively:· /etc/init.d/sapb1servertoolsstop 
· /etc/init.d/sapb1servertoolsstart

---

## 设置 HANA Studio 客户端


---

## 安装过程截屏 (SUSE Linux) [SUSE-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_01.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_02.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_03.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_04.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_05.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_06.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_07.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_08.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_09.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_10.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_11.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_12.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_13.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_14.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_15.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_16.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_17.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_18.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_19.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_20.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_21.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_22.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_23.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_24.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/suse_install_25.jpg)

---

## 安装过程截屏 (HANA Platform Edition) [HANA-Platform-Edit-ScreenShot]

### DNS 配置 [HANA-DNS-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/dns-configuration_01.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/dns-configuration_02.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/dns-configuration_03.png)

### 在 SUSE 上安装 HANA 客户端 [HANA-Client-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/hana-client-install-01.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/hana-client-install-02.jpg)

### 在 SUSE 上安装 HANA Server [HANA-Server-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/hana-servier-install-01.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/hana-servier-install-02.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/hana-servier-install-03.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/hana-servier-install-04.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/hana-servier-install-05.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/hana-servier-install-06.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/hana-servier-install-07.jpg)

### 在 SUSE 上安装 AFL [HANA-AFL-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/afl_01.png)
![title](http://robinfeng.files.wordpress.com/2016/04/afl_02.png) 

### 在 SUSE 上安装 Studio [HANA-Studio-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/studio-01.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-02.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-03.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-04.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-05.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-06.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-07.jpg)
![title](http://robinfeng.files.wordpress.com/2016/04/studio-08.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-09.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-10.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/studio-11.jpg)

### 在 SUSE 上安装 SAP Business One 9.2 [HANA-SBO-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_01.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_02.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_03.jpg)
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_04.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_05.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_06.jpg)
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_07.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_08.jpg)
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_09.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_10.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_11.jpg)
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_12.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_13.jpg)
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_14.jpg) 
![title](http://robinfeng.files.wordpress.com/2016/04/sap_b1_9-2_15.jpg)

---

## 安装过程截屏 (Windows Server) [Windows-ScreenShot]

### 在 Windows 上安装 HANA 客户端 [Windows-HANA-Client-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/3010-hana-client-windows_01.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/3010-hana-client-windows_02.png)

### 在 Windows 上安装 HANA SAP Business One 9.2 [Windows-HANA-SBO-ScreenShot]

![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_01.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_02.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_03.png)
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_04.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_05.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_06.png)
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_07.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_08.png)
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_09.png)
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_10.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_11.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_12.png)
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_13.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_14.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_15.png)
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_16.png) 
![title](http://robinfeng.files.wordpress.com/2016/04/30-windows_server_sbo9-0_17.png)


> 注意：
> 1、若客户机需要通过服务器名连接SAP HANA Studio，必须先配置HOST文件。C:\Windows\System32\drivers\etc

---

## 遇到过的问题 [Install-Issues]

* 无法连接许可证服务器，请输入有效密码
需要安装 32 位客户端: HANA_CLIENT100_102_5-70000782.SAR

* 登录 B1 后无法打开仪表盘, 并显示错误: Signature validation of SAML2Assertion failed.
重新启动 HANA 服务

* SUSE 服务器报错: The volume "Filesystem root" has only 0 bytes disk space remaining.

* 登录 SBO 出现错误: {"status":"-1","message":"AUTHEN_FAILED"}

* SUSE 服务器和 Windows 服务器的时间得保持同步, 差异不得大于 180 秒

* 配置 Script server

* Backup Service 安装失败

* 不要安装 SAP B1 Analytics on SAP HANA

---

## 参考:

[How to install SAP Business One 9.1, version for SAP HANA](https://www.youtube.com/watch?v=vTTaKC_gaUM)

[SAP B1 on SCN](http://scn.sap.com/community/business-one)

---

2016.3.25 Shanghai