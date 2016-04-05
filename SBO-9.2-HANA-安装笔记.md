
# SAP Business One 9.2 for HANA 安装笔记

---

## 目录

* [下载安装文件][download-files]
* [安装 VMware][Install-VMWare]
* [安装 SUSE Linux Enterprise 11 64 bit][Install-SUSE-Linux-11]
* [安装 Windows Server][Install-Windows-Server]
* [申请许可证][Apply-License]
* [遇到过的问题][Install-Issues]
* [安装截屏 SUSE][SUSE-ScreenShot]
* [安装截屏 Windows][Windows-ScreenShot]
 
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
|Share Name|HANA_DATA_UNITS|
|Share Type|Directory|
|Share Path|/hana/DATA_UNITS|
|Read Only|No|

路径: Computer > YaST > System Services (Runlevel)
找到 smb, 点击 Enable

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
  - /Product_920.003.00_CD_1442273_HANA.rar
```

* 用 SAPCAR 将以上 SAR 文件解压

```
hana-demo1:/hana/DATA_UNITS # chmod 755 SAPCAR_617-80000935.EXE
hana-demo1:/hana/DATA_UNITS # ./SAPCAR_617-80000935.EXE -manifest SIGNATURE.SMF -xvf HANA_SERVER100_102_5-70000738.SAR
hana-demo1:/hana/DATA_UNITS # ./SAPCAR_617-80000935.EXE -manifest SIGNATURE.SMF -xvf HANA_AFL100_102P_50-70000758.SAR
hana-demo1:/hana/DATA_UNITS # ./SAPCAR_617-80000935.EXE -manifest SIGNATURE.SMF -xvf HANA_CLIENT100_102_5-70000737.SAR
```

* 将 Product_920.003.00_CD_1442273_HANA.rar 解压

* 目录结构如下:

```
- /DATA_UNITS
  - /SAP_HANA_AFL
  - /SAP_HANA_DATABASE
  - /SAP_HANA_CLIENT
  - /SAP_HANA_STUDIO
  - /Product_920.003.00_CD_1442273_HANA
```

### 在 SUSE 上安装 SAP HANA PLATFORM EDIT.1.0 FOR B1

* 1 安装 SAP_HANA_DATABASE

```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_DATABASE
hana-demo1:/hana/DATA_UNITS/SAP_HANA_DATABASE # chmod +x hdbsetup
hana-demo1:/hana/DATA_UNITS/SAP_HANA_DATABASE # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_DATABASE # ./hdbsetup
```

| | |
|---|---|
|SID| DB1|
|Instance Number| 00|
|Instance Directory| /usr/sap/DB1/HDB00|
|Database Mode|single_container|
|System Usage|development|
|SA Home Directory|/usr/sap/DB1/home|
|SA User ID|1000|
|SA Login Shell|/bin/sh|
|ID of User Group(sapsys)|79|
|Location of Data Volumes|/hana/shared/DB1/global/hdb/data|
|Location of Log Volumes|/hana/shared/DB1/global/hdb/log|
|Restrict maximum memory allocation?|n|
|Version| 1.00.102.05.1455873859|

```
Summary before execution:
   Installation Path: /hana/shared
   SAP HANA System ID: DB1
   Instance Number: 00
   Database Mode: single_container
   System Usage: development
   System Administrator Home Directory: /usr/sap/DB1/home
   System Administrator Login Shell: /bin/sh
   System Administrator User ID: 1000
   ID of User Group (sapsys): 79
   Location of Data Volumes: /hana/shared/DB1/global/hdb/data
   Location of Log Volumes: /hana/shared/DB1/global/hdb/log
   Local Host Name: hana-demo1
   Restart instance after machine reboot?: Yes
```
 
* 2 安装 SAP_HANA_AFL

```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_AFL
hana-demo1:/hana/DATA_UNITS/SAP_HANA_AFL # chmod +x hdbinst
hana-demo1:/hana/DATA_UNITS/SAP_HANA_AFL # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_AFL # ./hdbinst
```

* 3 安装 SAP_HANA_CLIENT

```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_CLIENT
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT # chmod +x hdbsetup
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_CLIENT # ./hdbsetup
```

* 4 安装 Product_920.003.00_CD_1442273_HANA

```
hana-demo1:/hana/DATA_UNITS # cd Product_920.003.00_CD_1442273_HANA
hana-demo1:/hana/DATA_UNITS/Product_920.003.00_CD_1442273_HANA/Packages.Linux/ServerComponents # chmod +x install
hana-demo1:/hana/DATA_UNITS/Product_920.003.00_CD_1442273_HANA/Packages.Linux/ServerComponents # ./install
```

| | |
|---|---|
|Database server for SLD| |
|SAP HANA Server| localhost|
|Port| 30115|
|SLD Schema name| SLDData|

Warning: The script server is not running. Start the script server before proceeding (see the Administrator's Guid for details)

* 5 安装 Studio

```
hana-demo1:/hana/DATA_UNITS # cd SAP_HANA_STUDIO
hana-demo1:/hana/DATA_UNITS/SAP_HANA_STUDIO # chmod +x hdbsetup
hana-demo1:/hana/DATA_UNITS/SAP_HANA_STUDIO # chmod +x ./instruntime/sdbrun
hana-demo1:/hana/DATA_UNITS/SAP_HANA_STUDIO # ./hdbsetup
```

* 6 启动 SUSE 下的 HANA 及 SBO 相关服务

Computer > YaST > 


**可选**
> 手工启动 HANA 服务

```
# su - db1adm
hana-demo1:/usr/sap/DB1/HDB00> HDB start
```

---

## 安装 Windows Server [Install-Windows-Server]

### 安装 HANA Client for Windows



### 安装 SAP B1 9.2 for HANA
在 Windows Server 上, 安装 SAP B1 9.2 for HANA.
将 51050324 解压缩后, 再将 Product_920.003.00_CD_1442273_HANA.rar 解压至 F:\B1_9.2_onHANA\51050324

* JDK 1.6 / 1.7
http://www.oracle.com/technetwork/java/javase/archive-139210.html

* HANA Client (32 bit/ 64 bit)

> **注意**
> 32 位和 64 位两个版本都要安装

* HANA Studio

* SAP B1 Client for HANA

访问以下两个路径安装 32位和 64位 B1 客户端:
\\192.168.1.44\b1_shf\Client, \\192.168.1.44\b1_shf\Client.x64

* 安装 安装 SAP B1 9.2 for HANA
F:\B1_9.2_onHANA\51050324\Setup.exe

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

## 设置 HANA Studio 客户端


---

## 安装过程截屏 (SUSE Linux) [SUSE-ScreenShot]

![title](10-SUSE_Install/SUSE_Install_01.jpg)
![title](10-SUSE_Install/SUSE_Install_02.jpg)
![title](10-SUSE_Install/SUSE_Install_03.jpg)
![title](10-SUSE_Install/SUSE_Install_04.jpg)
![title](10-SUSE_Install/SUSE_Install_05.jpg)
![title](10-SUSE_Install/SUSE_Install_06.jpg)
![title](10-SUSE_Install/SUSE_Install_07.jpg)
![title](10-SUSE_Install/SUSE_Install_08.jpg)
![title](10-SUSE_Install/SUSE_Install_09.jpg)
![title](10-SUSE_Install/SUSE_Install_10.jpg)
![title](10-SUSE_Install/SUSE_Install_11.jpg)
![title](10-SUSE_Install/SUSE_Install_12.jpg)
![title](10-SUSE_Install/SUSE_Install_13.jpg)
![title](10-SUSE_Install/SUSE_Install_14.jpg)
![title](10-SUSE_Install/SUSE_Install_15.jpg)
![title](10-SUSE_Install/SUSE_Install_16.jpg)
![title](10-SUSE_Install/SUSE_Install_17.jpg)
![title](10-SUSE_Install/SUSE_Install_18.jpg)
![title](10-SUSE_Install/SUSE_Install_19.jpg)
![title](10-SUSE_Install/SUSE_Install_20.jpg)
![title](10-SUSE_Install/SUSE_Install_21.jpg)
![title](10-SUSE_Install/SUSE_Install_22.jpg)
![title](10-SUSE_Install/SUSE_Install_23.jpg)
![title](10-SUSE_Install/SUSE_Install_24.jpg)
![title](10-SUSE_Install/SUSE_Install_25.jpg)

---

![title](20-HANA_PLATFORM/10-Preparation/DNS%20Configuration_01.png)
![title](20-HANA_PLATFORM/10-Preparation/DNS%20Configuration_02.png) 
![title](20-HANA_PLATFORM/10-Preparation/DNS%20Configuration_03.png) 

---

![title](20-HANA_PLATFORM/2010-HDB_SERVER_LINUX_X86_64/HANA-SERVIER-INSTALL-01.jpg) 
![title](20-HANA_PLATFORM/2010-HDB_SERVER_LINUX_X86_64/HANA-SERVIER-INSTALL-02.jpg) 
![title](20-HANA_PLATFORM/2010-HDB_SERVER_LINUX_X86_64/HANA-SERVIER-INSTALL-03.jpg) 
![title](20-HANA_PLATFORM/2010-HDB_SERVER_LINUX_X86_64/HANA-SERVIER-INSTALL-04.jpg) 
![title](20-HANA_PLATFORM/2010-HDB_SERVER_LINUX_X86_64/HANA-SERVIER-INSTALL-05.jpg) 
![title](20-HANA_PLATFORM/2010-HDB_SERVER_LINUX_X86_64/HANA-SERVIER-INSTALL-06.jpg) 
![title](20-HANA_PLATFORM/2010-HDB_SERVER_LINUX_X86_64/HANA-SERVIER-INSTALL-07.jpg)

---

![title](20-HANA_PLATFORM/2010-HDB_CLIENTONSERVER_LINUX_X86_64/HANA-CLIENT-INSTALL-01.jpg)
![title](20-HANA_PLATFORM/2010-HDB_CLIENTONSERVER_LINUX_X86_64/HANA-CLIENT-INSTALL-02.jpg) 

---

![title](20-HANA_PLATFORM/AFL/AFL_01.png)
![title](20-HANA_PLATFORM/AFL/AFL_02.png) 

---

![title](20-HANA_PLATFORM/Studio/Studio-01.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-02.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-03.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-04.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-05.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-06.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-07.jpg)
![title](20-HANA_PLATFORM/Studio/Studio-08.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-09.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-10.jpg) 
![title](20-HANA_PLATFORM/Studio/Studio-11.jpg)

---

![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_01.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_02.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_03.jpg)
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_04.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_05.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_06.jpg)
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_07.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_08.jpg)
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_09.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_10.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_11.jpg)
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_12.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_13.jpg)
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_14.jpg) 
![title](20-HANA_PLATFORM/SAP_B1_9.2/SAP_B1_9.2_15.jpg)

---

## 安装过程截屏 (Windows Server) [Windows-ScreenShot]

![title](30-WINDOW_SERVER_SBO9.2/3010-HANA_Client_WINDOWS/3010-HANA-CLIENT-WINDOWS_01.png) 
![title](30-WINDOW_SERVER_SBO9.2/3010-HANA_Client_WINDOWS/3010-HANA-CLIENT-WINDOWS_02.png)

---

![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_01.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_02.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_03.png)
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_04.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_05.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_06.png)
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_07.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_08.png)
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_09.png)
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_10.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_11.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_12.png)
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_13.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_14.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_15.png)
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_16.png) 
![title](30-WINDOW_SERVER_SBO9.2/3020-HANA-WINDOWS-SERVER/30-WINDOWS_SERVER_SBO9.0_17.png)


注意：
1、若客户机需要通过服务器名连接SAP HANA Studio，必须先配置HOST文件。C:\Windows\System32\drivers\etc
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

---

2016.3.25 Shanghai