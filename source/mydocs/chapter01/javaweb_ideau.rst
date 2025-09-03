
第一个Java web项目（IDEA 商业版）
========================================



新建java工程
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

打开IDEA,新建工程————New Project（左上角）————填写工程名称（Name）————工程保存位置（Location）————选择JDK————Create

   .. image:: ../../_static/chapter01/newjavaproject.png



添加web模块
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. 工程新建完成后，依次点击顶部菜单栏中的File————Project Structure 弹出工程结构面板。

#. 在工程结构面板中添加Web模块。依次点击左侧菜单栏Modules————选择工程名称————点击+号————在弹出的模块列表中选择Web

   .. image:: ../../_static/chapter02/addmodule.png

#. 之后在右下角点击Create Artifact，新建一个artifact——————点击ok。

   .. image:: ../../_static/chapter02/create_artifact.png

#. 此时，项目中多了一个web文件夹，文件夹内包含 WEB-INF/web.xml文件，相关的web配置都会写在这里。

#. 右键web文件夹————New————JSP/JSPX Page新建一个JSP文件，命名为index。

   .. image:: ../../_static/chapter02/newindex.png

#. JSP内部的大部分写法与html相同，在index.jsp中添加代码： <h1>Hello World</h1>。

   .. image:: ../../_static/chapter02/newjsp.png

在idea中配置tomcat
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

接下来运行代码，在idea中配置好tomcat后，idea会自动将web相关代码放置到tomcat容器中，这样在本地的浏览器中就可以访问了。

1. 在IDEA顶部菜单中依次点击 Run————Edit Configurations————在弹出啊的窗口中点击+号————选择Tomcat Server/Local。

   .. image:: ../../_static/chapter02/selecttomcat.png

2. 配置tomcat的相关信息：首先在Server菜单中分别配置 tomcat的地址，运行的默认浏览器，以及JRE的地址（就是JDK的目录）

   .. image:: ../../_static/chapter02/tomcatset.png

3. 接着切换到Deployment选项卡，点击+号————选择Artifact 添加fact，添加完成后点击ok

   .. image:: ../../_static/chapter02/deployment.png

运行java web项目
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

点击idea中右上角的运行按钮，等待加载完成，自动弹出浏览器并定位到index.jsp页面。

   .. image:: ../../_static/chapter02/runjavaweb.png


参考信息：https://www.bilibili.com/video/BV1yg411a7GN/?spm_id_from=333.337.search-card.all.click&vd_source=6a8f45f4f811ca2f8acfaba232596c4a
