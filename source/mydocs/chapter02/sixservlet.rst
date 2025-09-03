例4-6 熟悉ServletContext接口 (87页)
========================================

ServletContext与ServletConfig类似，都是用来存储Servlet的相关配置参数的。但是提供的信息的范围和使用方式有所不同。

最大的不同点在于：ServletContext应用于整个web应用程序，一个Web只有一个ServletContext，而ServletConfig应用于单个Servlet，一个Web程序可以有多个Servlet。

ServletContext实验参考书本87页中的内容:

1. 首先在Web.xml中加入一些配置参数，代码如下：

   .. code-block:: xml

        <context-param>
            <param-name>username</param-name>
            <param-value>admin</param-value>
        </context-param>

        <context-param>
            <param-name>password</param-name>
            <param-value>1234</param-value>
        </context-param>


2. 在src中创建一个名为FifServlet.java的类，工程目录如下图：
   
   .. image:: ../../_static/chapter02/sixjiegou.png



3. 实现 **doGet** 方法，在 **doGet** 中获取 ServletContext中的 username 和 password参数。并显示在页面上，代码如下：

.. code-block:: java

        package com.demo.servlet;

        import javax.servlet.ServletConfig;
        import javax.servlet.ServletContext;
        import javax.servlet.ServletException;
        import javax.servlet.annotation.WebServlet;
        import javax.servlet.http.HttpServlet;
        import javax.servlet.http.HttpServletRequest;
        import javax.servlet.http.HttpServletResponse;
        import java.io.IOException;
        import java.io.PrintWriter;
        import java.util.Enumeration;

        @WebServlet("/fifth")
        public class FifServlet extends HttpServlet {
            @Override
            protected void doGet(HttpServletRequest req,
                                HttpServletResponse resp) throws ServletException, IOException {

                //加上这句 <br/> 才会生效
                resp.setContentType("text/html;charset=GB18030");

                PrintWriter out = resp.getWriter();

                ServletContext context = this.getServletContext();

                String username = context.getInitParameter("username");

                String password = context.getInitParameter("password");

                out.println("username=" + username);
                out.println("<br/>");
                out.println("password=" + password);
            }
        }

