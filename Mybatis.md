#### 什么是mybatis?
mybatis的官网定义如下：
> MyBatis is a first class persistence framework with support for custom SQL, stored procedures and advanced mappings. MyBatis eliminates almost all of the JDBC code and manual setting of parameters and retrieval of results. MyBatis can use simple XML or Annotations for configuration and map primitives, Map interfaces and Java POJOs (Plain Old Java Objects) to database records.

简而言之：就是讲Java对象通过SQL语句持久化到数据库中，并将查询到的数据转换为Java对象。关键点：Java对象、SQL语句。
***
#### mybatis的优点
1. 消除了大量的冗余代码，屏蔽掉了底层的JDBC操作(创建连接、statement、设置参数、处理结果集、关闭资源等)
2. 能够最大限度的发挥数据库的灵活性
3. 很低的学习曲线
4. 能够很好的与Spring等框架进行集成
5. 更好的性能， 可以google搜索 mybatis VS hibernate performance
6. 在代码中写大量的sql语句是很差的编码实践，mybatis可以消除这种编码实践
***
#### mybatis的如何工作
1. 需要包括数据库连接信息及全局设置信息等的配置文件，以及执行sql语句的文件（非注解方式）
2. 通过配置文件得到回话工厂：SqlSessionFactory
3. 通过sqlSessionFactory得到访问数据库的单次回话sqlSession，执行数据库操作,然后关闭回话

> 注：针对每个数据库环境生成一个单例的SqlSessionFactory，其可以是全局级别；
sqlSession不是线程安全的，作用域最好在方法级别

***
#### mybatis的使用方式
1. unique identifier statement
2. mapper interface
3. annotation
4. 与spring集成