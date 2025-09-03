例4-3 验证doGet()以及doPost()方法 (81页)
========================================

**doGet** 和 **doPost** 方法是HttpServlet中提供的方法。
HttpServlet还是抽象类，它继承自GenericServlet，提供了更好的封装，在实际应用中HttpServlet更常用。
也就是说，在做项目时我们写的类一般会继承自HttpServlet而不是像例4-1和4-2那样继承自GenericServlet。

1. 首先创建一个java类，继承自HttpServlet，并实现 **doGet** 和 **doPost** 方法。
   这里我创建了SecondServlet.java 类，如下图：

   .. image:: ../../_static/chapter02/43dir.png

   
   在 **SecondServlet.java** 类中分别实现 **doGet** 和 **doPost** 方法，代码如下:

   .. code-block:: java

        package com.demo.servlet;

        import javax.servlet.ServletException;
        import javax.servlet.annotation.WebServlet;
        import javax.servlet.http.HttpServlet;
        import javax.servlet.http.HttpServletRequest;
        import javax.servlet.http.HttpServletResponse;
        import java.io.IOException;

        @WebServlet("/Second")
        public class SecondServlet extends HttpServlet {
            @Override
            protected void doGet(HttpServletRequest req,
                                HttpServletResponse resp) throws ServletException, IOException {
                System.out.println("do get is ok");
            }

            @Override
            protected void doPost(HttpServletRequest req,
                                HttpServletResponse resp) throws ServletException, IOException {
                System.out.println("do post is ok");
            }
        }

上述代码中，还包含了 **@WebServlet("/Second")**，该代码通过注解的方式制定了SecondServlet的访问路径，比起例4-1中直接在web.xml中配置更简介。

2. 验证 **doGet**， **doGet** 方法直接在浏览器中输入路径即可访问，如下图：

   .. image:: ../../_static/chapter02/43doget.png


3. 验证 **doPost**，doPost方法要通过表单进行提交，首先在index.jsp中加入以下代码：

   .. code-block:: html

    <form action="/chapter04_Web_exploded/Second" method="post">
        姓名: <input type="text" name=""><br>
        <input type="submit" value="提交">
    </form>

上述方法定义了表单的 **method** 为 **post** 方法，并指定了 **action** 路径，因此该表单会通过post方法提交到SecondServlet.java类中的doPost方法中。

4. 在页面上点击 提交按钮查看运行结果：

   .. image:: ../../_static/chapter02/43dopost.png

   


