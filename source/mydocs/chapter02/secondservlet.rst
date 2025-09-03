
例4-2 Servlet的生命周期 (76页)
========================================

servlet包含了初始化 **init()** 、处理请求 **service()** 、以及销毁 **destroy()** 的方法。三种方法依次执行
通过修改例4-1中FirstServlet.java类中的代码可以查看这三个方法的执行过程。注意，原始Servlet中已经定义了这三个方法，我们只需实现即可。

.. note:: 
    
    掌握生命周期很重要，了解了生命周期后，可以把初始化的内容放在init方法中（比如数据库连接），然后在destroy中放置销毁的内容，降低系统资源浪费。


修改后的代码如下：

    .. code-block:: java

        package com.demo.servlet;
        import javax.servlet.GenericServlet;
        import javax.servlet.ServletException;
        import javax.servlet.ServletRequest;
        import javax.servlet.ServletResponse;
        import java.io.IOException;
        import java.io.PrintWriter;

        public class FirstServlet extends GenericServlet {

            @Override
            public void init() throws ServletException {
                System.out.println("调用初始化方法");
            }

            @Override
            public void service(ServletRequest servletRequest,
                                ServletResponse servletResponse) throws ServletException, IOException {

                System.out.println("处理请求");

                PrintWriter out=servletResponse.getWriter();
                out.println("The First Servlet.");
            }

            @Override
            public void destroy() {
                System.out.println("调用销毁方法");
            }
        }

运行该代码后，可以在控制台看到相关输出结果：

   .. image:: ../../_static/chapter02/42result.png

   当访问Servlet时会首先调用init方法，之后调用service方法，最后在调用destroy方法。

