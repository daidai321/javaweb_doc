
例4-1 创建Servlet (71页)
========================================

在上一章中已经创建的java web项目上继续进行开发。项目结构应如下图所示：

.. image:: ../../_static/chapter02/firstproject.png


Servlet为后端技术，使用 **Java** 代码编写，一般存放在 **src** 目录下。在使用之前需要引入对应jar包。整个流程包含以下几个步骤：

1. 引入servlet-api.jar包，该包位于Tomcat的lib目录下。引入时，首先在菜单栏打开Project Structure，后续步骤如下图：

   .. image:: ../../_static/chapter02/addjar1.png

   .. image:: ../../_static/chapter02/addjar2.png

   .. image:: ../../_static/chapter02/addjar3.png 

2. 创建一个包，并在包中创建一个java类，继承自GenericServlet抽象类，并实现service方法，（不需包含main方法）。
   
   创建过程如下图：

   .. image:: ../../_static/chapter02/createservlet.png

   java类中的代码如下（注意自己的类名，我这里是FirstServlet）：
    
    .. code-block:: java

        package com.demo.serlvet;
        import javax.servlet.GenericServlet;
        import javax.servlet.ServletException;
        import javax.servlet.ServletRequest;
        import javax.servlet.ServletResponse;
        import java.io.IOException;
        import java.io.PrintWriter;

        public class FirstServlet extends GenericServlet {

            @Override
            public void service(ServletRequest servletRequest,
                                ServletResponse servletResponse) throws ServletException, IOException {
                PrintWriter out=servletResponse.getWriter();

                out.println("The First Servlet.");
            }
        }
    

3. 为Servlet配置访问路径，在web.xml文件中加入代码，整个代码如下：

    .. code-block:: xml

        <?xml version="1.0" encoding="UTF-8"?>
        <web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
                xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
                version="4.0">

            <servlet>
                <servlet-name>FirstServlet</servlet-name>
                <servlet-class>com.demo.servlet.FirstServlet</servlet-class>
            </servlet>

            <servlet-mapping>
                <servlet-name>FirstServlet</servlet-name>
                <url-pattern>/First</url-pattern>
            </servlet-mapping>

        </web-app>

    以上代码将创建的 **FirstServlet** 类映射到 **/First** 路径下，也就是说在浏览器中输入 工程路径+/First 就能访问到该Servlet下。

4. 运行并查看结果，运行后在浏览器输入对应路径，查看返回结果，如下图：
   
   .. image:: ../../_static/chapter02/firstresult.png
  








