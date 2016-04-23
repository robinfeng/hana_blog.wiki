## Native HANA Development Workshop: Exercise 3

[视频地址](https://www.youtube.com/watch?v=a0UeD0r4dqQ#t=1.240626511)

Building Repository Roles
Similar to the way that catalog objects now have a repository representation, roles have a similar artifact. In this exercise we will create roles using this new approach and grant this role to our workshop users.

### 创建角色

1. Project Explorer > Exercises >> New >> Other 
.xsprivileges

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

提交，Exercises 右键 Team > Commit
激活，Exercises 右键 Team > Activate

1. Project Explorer > Exercises >> data >> New >> Other >> SAP HANA Development >> Role
- Container: /Exercises/data
- Role name: workshopUser
workshopUser.hdbrole 文件内容

```
role workshop.sessionx.01.data::workshopUser{
  catalog schema "WORKSHOPX_01": SELECT;
  application privilege: workshop.sessionx.01::Basic;
}
```

1. 提交，Exercises 右键 Team > Commit
2. 激活，Exercises 右键 Team > Activate

- Container: /Exercises/data
- Role name: workshopAdmin
workshopAdmin.hdbrole 文件内容

```
role workshop.sessionx.01.data::workshopAdmin
    extends role workshop.sessionx.01.data::workshopUser
{
  catalog schema "WORKSHOPX_01": SELECT, INSERT, UPDATE, DELETE, DROP;
  application privilege: workshop.sessionx.01::Admi;
}
```

1. 提交，Exercises 右键 Team > Commit
2. 激活，Exercises 右键 Team > Activate

### 检查角色

### 授予用户角色

Navigator > Security > Users > WORKSHOP_01

### 检查表结构