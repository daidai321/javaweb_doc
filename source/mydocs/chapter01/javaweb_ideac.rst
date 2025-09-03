
第一个Java web项目（IDEA 社区版）
========================================




新建java工程
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

打开IDEA,新建工程——New Project（左上角）——填写工程名称（Name）——工程保存位置（Location）——选择JDK——Create

   .. image:: ../../_static/chapter02/ideac_newproject.png


在IDEA中安装Smart Tomcat插件
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

创建好工程之后依次点击 顶部菜单栏中的File——Settings——在弹出的窗口内的右侧菜单中选择Plugins——搜索Smart Tomcat——点击安装

   .. image:: ../../_static/chapter02/smarttomcat.png


添加web模块
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. 安装完Tomcat后，回到主界面，右键工程名称，添加一个名为web的目录；在web目录下添加WEB-INF目录和index.jsp页面；在WEB-INF目录下添加lib目录和web.xml文件，最终的文件结构如下图：
   
   .. image:: ../../_static/chapter02/webdir.png

#. 在web.xml里加入相关的配置代码，代码如下：

   .. code-block:: xml

         <?xml version="1.0" encoding="UTF-8"?>
         <web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                  xmlns="http://xmlns.jcp.org/xml/ns/javaee"
                  xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
                  http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd" id="WebApp_ID" version="4.0">
            <display-name>study01</display-name>
            <welcome-file-list>
               <welcome-file>index.jsp</welcome-file>
               <welcome-file>index.html</welcome-file>
               <welcome-file>index.htm</welcome-file>
               <welcome-file>default.html</welcome-file>
               <welcome-file>default.jsp</welcome-file>
               <welcome-file>default.htm</welcome-file>
            </welcome-file-list>
         </web-app>

#. 在index.jsp中加入以下代码：

   .. code-block:: jsp

      <%@ page contentType="text/html;charset=UTF-8" language="java" %>
      <html>
      <head>
         <title>Title</title>
      </head>
      <body>
      <h1> Hello World </h1>
      </body>
      </html>

在idea中配置tomcat
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

接下来运行代码，需要事先配置好tomcat，配置方法如下：

1. 在IDEA顶部菜单中依次点击 Run——Edit Configurations——在弹出啊的窗口中点击+号——选择Smart Tomcat。

   .. image:: ../../_static/chapter02/selecttomcat1.png

2. 配置tomcat的相关信息：首先在Tomcat Server选项中配置tomcat的地址，运行的路径（一定要选择web文件夹），以及Use classpath of Modules。

   .. image:: ../../_static/chapter02/tomcatset1.png

运行java web项目
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

点击idea中右上角的运行按钮，等待运行完成，在浏览器中输入对应地址即可看到index.jsp页面

   .. image:: ../../_static/chapter02/runjavaweb1.png



参考信息：https://www.bilibili.com/video/BV1VD4y1c79Y/?spm_id_from=333.337.search-card.all.click&vd_source=6a8f45f4f811ca2f8acfaba232596c4a
