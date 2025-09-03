例4-8 使用Servlet对象读取资源文件 (90页)
========================================

**ServletContext** 还可以读取资源文件，该文件的扩展名为(.properties)，该文件中可以存放大量参数。

读取过程请参考书本90页实验说明

1. 首先需要在 **/WEB-INF/classes/** 放置一个 **yzpc.properties** 文件，该文件内写入对应的参数。如下图：

   .. image:: ../../_static/chapter02/48_1.png

2. 创建一个 **SeventhServlet.java** 的类，结构如下图：

   .. image:: ../../_static/chapter02/48_2.png

3. 在SeventhServlet.java 中实现使用ServletContext读取资源文件中参数并显示，代码如下：

   .. code-block:: java

        package com.demo.servlet;

        import javax.servlet.ServletContext;
        import javax.servlet.ServletException;
        import javax.servlet.annotation.WebServlet;
        import javax.servlet.http.HttpServlet;
        import javax.servlet.http.HttpServletRequest;
        import javax.servlet.http.HttpServletResponse;
        import java.io.IOException;
        import java.io.InputStream;
        import java.io.PrintWriter;
        import java.util.Properties;

        @WebServlet("/seventh")
        public class SeventhServlet extends HttpServlet {
            @Override
            protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
                resp.setContentType("text/html;charset=utf-8");

                ServletContext context = this.getServletContext();

                PrintWriter out = resp.getWriter();

                InputStream in = context.getResourceAsStream("/WEB-INF/classes/yzpc.properties");

                Properties pros = new Properties();
                pros.load(in);

                out.println("username=" + pros.getProperty("username") + "<br/>");
                out.println("password=" + pros.getProperty("password") + "<br/>");
            }
        }

上述代码中，使用了ServletContext自带的getResourceAsStream读取，配置文件，并使用java自带的Properties类对配置文件中的参数进行解析。最后还设置了访问路径为 **/seventh**。

4. 运行后的结果如下图所示：
   
   .. image:: ../../_static/chapter02/48_3.png


