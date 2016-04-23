## Native HANA Development Workshop: Exercise 1

[视频地址](https://www.youtube.com/watch?v=pt9A1UyTkmo&index=2&list=PLoc6uc3ML1JSzl5CQMw24ul0xe9OTG6pl)

在这个练习, 我们会学习基本的 SAP HANA Extended Application Services 访问控制并创建我们的第一个简单的 Hello World 应用程序.

1. Exercise 右键 New > File
    - .xsapp
    - .xsaccess
    - HelloWorld.html
2. .xsaccess 的内容如下

```
{
  "exposed" : true,
  "authentication" : [
    {
      "method" : "LogonTicket"
    },
    {
      "method" : "Basic"
    }
  ]
}
```

3. HelloWorld.html 的内容如下

```
<!DOCTYPE HTML><html><head><meta http-equiv="X-UA-Compatible" content="IE=edge"><meta charset="utf-8"><title>SAP HANA Native Development Workshop - Hello World</title><script id="sap-ui-bootstrap" type="text/javascript"  src="/sap/ui5/1/resources/sap-ui-core.js"  data-sap-ui-libs="sap.ui.ux3,sap.ui.commons"  data-sap-ui-theme="sap_goldreflection"></script><script type="text/javascript">  var myButton = new sap.ui.commons.Button("btn");  myButton.setText("Hello World");  myButton.attachPress(function(){$("#btn").fadeOut();});  myButton.placeAt("content");</script></head><body class="sapUiBody" role="application">  <div id="content"></div></body></html>
```

> 译者, 原视频没有这一行

```
 <meta charset="utf-8">
```

4. 提交，Exercises 右键 Team > Commit
5. 激活，Exercises 右键 Team > Activate
6. 使用 Google Chrome 浏览器测试 HelloWorld，输入网址 http://chid00520626a.sap.corp:8010
7. 输入网址 http://chid00520626a.sap.corp:8010/workshop/sessionx/01/HelloWorld.html
	- User Name: WORKSHOP_01
	- Password:

> 注意: 请替换成您自己的服务器, 且网址大小写敏感

