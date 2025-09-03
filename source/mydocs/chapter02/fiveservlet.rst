例4-5 熟悉ServletConfig接口 (85页)
========================================

ServletConfig 是 Java Servlet API 中的一个接口，用于提供关于 Servlet 配置信息的访问。
每个Servlet都有一个与之关联的 ServletConfig 对象，该对象包含了有关 Servlet 的初始化参数和配置信息（例如编码信息、数据库的访问路径等）。

实验参考书本85页中的内容，

1. 首先创建一个名为FourthServlet.java的类，如下图：
   
   .. image:: ../../_static/chapter02/450.png
   
2. 该类继承自HttpServlet，在 **doGet()** 方法中实现读取ServletConfig中 **编码信息（encoding）** 参数，并返回给页面的功能。代码如下：

   .. code-block:: java

        package com.demo.servlet;

        import javax.servlet.ServletConfig;
        import javax.servlet.ServletException;
        import javax.servlet.annotation.WebServlet;
        import javax.servlet.http.HttpServlet;
        import javax.servlet.http.HttpServletRequest;
        import javax.servlet.http.HttpServletResponse;
        import java.io.IOException;
        import java.io.PrintWriter;

        public class FourthServlet extends HttpServlet {

            @Override
            protected void doGet(HttpServletRequest req,
                                HttpServletResponse resp) throws ServletException, IOException {
                PrintWriter out = resp.getWriter();
                // 获取该Servlet的 ServletConfig对象
                ServletConfig config = this.getServletConfig();

                // 获取编码信息(encoding) 参数
                String param = config.getInitParameter("encoding");

                //输出到网页
                out.println("encoding = " + param);
            }
        }


3. 还要配置该servlet的encoding参数，和访问路径，在web.xml文件中可以进行配置，配置时在web.xml中加入以下代码：

    .. code-block:: xml

        <servlet>
            <servlet-name>FourthServlet</servlet-name>
            <servlet-class>com.demo.servlet.FourthServlet</servlet-class>
            <init-param>
                <param-name>encoding</param-name>
                <param-value>GB18030</param-value>
            </init-param>
        </servlet>

        <servlet-mapping>
            <servlet-name>FourthServlet</servlet-name>
            <url-pattern>/Fourth</url-pattern>
        </servlet-mapping>
    
在以上代码中加入了对FourthServlet初始化参数的配置以及访问路径为/Fourth，运行后可以看到如下结果：

    .. image:: ../../_static/chapter02/servletconfig1.png




