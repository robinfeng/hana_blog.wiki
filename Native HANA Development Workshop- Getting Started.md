## Native HANA Development Workshop: Getting Started

Thomas Jung

[视频地址](https://www.youtube.com/watch?v=eF_r74QCFsk&list=PLoc6uc3ML1JSzl5CQMw24ul0xe9OTG6pl&index=1)

Setting up SAP HANA Studio and creating a Repository Workspace as well as an initial XS Project.

### 设置 SAP HANA Studio
1. Window > Preferences >> SAP HANA Development >> Repository Access Always commit changes before activation and check: Yes Browse: C:\Program Files\sap\hdbclient\regi.exe
2. Help > Help Contents

### 新建一个 System

1. SAP HANA Development > Navigator >> Add System
    - Hostname: chid00520626a
    - Instance Number: 10
    - Use HTTPS: No
    - Description: Development Workshop
    - Locale:
    - Add to Folder:
    - Authentication by database user:
        - User Name
        - Password
    - Connect using SSL: No
2. XSE (WORKSHOP_01) Development Workshop > Catalog > SAP_HANA_EPM_DEMO
3. XSE (WORKSHOP_01) Development Workshop > Content > workshop > sessionx > 01

### 新建一个 Repository Workspace

1. SAP HANA Development > SAP HANA Repository
- XSE (WORKSHOP_01) Development Workshop
- Workspace Name: Workshop
- Workspace Root: C:\HDBStudioVidWS

2. Workshop > workshop > sessionx > 01, 右键 Checkout
3. 查看 C:\HDBStudioVidWS 文件夹

### 新建一个 XS Project

1. SAP HANA Development > Project Explorer
2. New XS Project
    - Project name: Exercises
    - Use default location: No
    - Location: C:\HDBStudioVidWS\Workshop\workshop\sessionx\01
3. 共享项目，Exercises 右键 Team > Share Project
4. 提交，Exercises 右键 Team > Commit
5. 激活，Exercises 右键 Team > Activate

### 创建项目文件夹

1. New > Folder
    - data
    - models
    - procedures
    - services
    - ui
2. 提交，Exercises 右键 Team > Commit
