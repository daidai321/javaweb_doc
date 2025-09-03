例4-7 实现多个Servlet间的数据共享 (89页)
========================================

多个Servlet的数据共享还是使用ServletContext对象

之前提到过在一个Web应用中1只有一个 **ServletContext** ，因此它非常适合进行数据共享

前一个例子主要时读取ServletContext中的参数值，其实Servlet中也可以将参数写入ServletContext，供其它Servlet读取，从而实现数据共享。

因此，数据共享的思路时，在一个Servlet中将参数写入 **ServletContext** , 在另一个Servlet中进行读取即可。过程如下：

1. 在工程中创建两个Servlet类，分别为SixServlet01.java 和 SixServlet02.java 工程结构如下图：

   .. image:: ../../_static/chapter02/sevenjiegou.png

2. 第一个类负责写参数，代码如下：
   
   .. code-block:: java

        package com.demo.servlet;

        import javax.servlet.Servlet;
        import javax.servlet.ServletContext;
        import javax.servlet.ServletException;
        import javax.servlet.annotation.WebServlet;
        import javax.servlet.http.HttpServlet;
        import javax.servlet.http.HttpServletRequest;
        import javax.servlet.http.HttpServletResponse;
        import java.io.IOException;
        import java.io.PrintWriter;

        @WebServlet("/Six1")
        public class SixthServlet01 extends HttpServlet {
            @Override
            protected void doGet(HttpServletRequest req, HttpServletResponse resp)
                    throws ServletException, IOException {
                PrintWriter out = resp.getWriter();

                ServletContext context = this.getServletContext();

                context.setAttribute("name", "tf");
                context.setAttribute("gender", "男");

                out.println("write ok");
            }
        }  

上述代码将名为name和gender的参数写入了ServletContext，此外还配置了访问路径为 /Six1
   
3. 第二个类负责读参数，并显示，与上一个例子中的代码类似，如下：

   .. code-block:: java

        package com.demo.servlet;

        import javax.servlet.ServletContext;
        import javax.servlet.ServletException;
        import javax.servlet.annotation.WebServlet;
        import javax.servlet.http.HttpServlet;
        import javax.servlet.http.HttpServletRequest;
        import javax.servlet.http.HttpServletResponse;
        import java.io.IOException;
        import java.io.PrintWriter;

        @WebServlet("/Six2")
        public class SixthServlet02 extends HttpServlet {
            @Override
            protected void doGet(HttpServletRequest req, HttpServletResponse resp)
                    throws ServletException, IOException {

                // 设置utf-8字符集 防止中文乱码
                resp.setContentType("text/html;charset=utf-8");

                PrintWriter out = resp.getWriter();
                ServletContext context = this.getServletContext();
                String username = context.getAttribute("name").toString();
                String password = context.getAttribute("gender").toString();

                out.println("姓名为：" + username);
                out.println("<br/>");
                out.println("性别为：" + password);
            }
        }

上述代码中，读取了 **ServletContext** 的参数，此外还定义了 访问路径为 **/Six2**。此外，为了防止中文乱码，还加入了代码： **resp.setContentType("text/html;charset=utf-8");**


4. 运行时，首先运行第一个类进行参数写入，然后第二个进行参数读取，运行结果分别如下：
   
   .. image:: ../../_static/chapter02/sevenrun1.png

   .. image:: ../../_static/chapter02/sevenrun2.png