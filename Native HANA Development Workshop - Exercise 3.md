## Native HANA Development Workshop: Exercise 3

[视频地址](https://www.youtube.com/watch?v=a0UeD0r4dqQ#t=1.240626511)

创建 Repository 角色
类似的, 目录对象现在有一个 Repository 代表性, 角色也有类似的脚本。在这个练习中我们将使用这种新方法授予我们实验室用户的角色.

### 创建角色

1. Project Explorer > Exercises >> New >> Other 

- .xsprivileges

```
{
  "privileges":[
    {
      "name":"Basic",
      "description":"Basic usage privilege"
    },
    {
      "name":"Admin",
      "description":"Administration privilege"
    }
  ]
}
```

2. Project Explorer > Exercises >> data >> New >> Other >> SAP HANA Development >> Role

- Container: /Exercises/data
- Role name: workshopUser
- workshopUser.hdbrole 文件内容

```
role workshop.sessionx.01.data::workshopUser{
  catalog schema "WORKSHOPX_01": SELECT;
  application privilege: workshop.sessionx.01::Basic;
}
```

- 提交，Exercises 右键 Team > Commit
- 激活，Exercises 右键 Team > Activate

3. Project Explorer > Exercises >> data >> New >> Other >> SAP HANA Development >> Role

- Container: /Exercises/data
- Role name: workshopAdmin
- workshopAdmin.hdbrole 文件内容

```
role workshop.sessionx.01.data::workshopAdmin
    extends role workshop.sessionx.01.data::workshopUser
{
  catalog schema "WORKSHOPX_01": SELECT, INSERT, UPDATE, DELETE, DROP;
  application privilege: workshop.sessionx.01::Admi;
}
```

- 提交，Exercises 右键 Team > Commit
- 激活，Exercises 右键 Team > Activate

### 检查角色

### 授予用户角色

Navigator > Security > Users > WORKSHOP_01

### 检查表结构