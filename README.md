# 图书馆检索与借阅系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/50199) · [GitHub](https://github.com/ouyangxiaobai/library-reader-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/library-reader-ssm)

读者通过书目检索查看馆藏，管理员管理图书和读者档案。BookController、ReaderController 与 LendController 分别处理书目、读者和借还业务。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 图书馆登录

![图书馆登录](docs/1.jpg)

### 馆藏检索

![馆藏检索](docs/2.jpg)

### 图书详情

![图书详情](docs/3.jpg)

### 馆藏维护

![馆藏维护](docs/4.jpg)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 6 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE library CHARACTER SET utf8mb4;
USE library;
SOURCE schema.sql;
~~~

## 部署应用

修改 [db.properties](src/main/resources/db.properties)。使用 JDK 8 和 Maven 3，在 pom.xml 所在目录运行 `mvn clean package`，将 target 下的 WAR 部署至 Tomcat 8.5，按实际上下文路径访问。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

请勿将本机数据库口令提交到仓库。

## 功能检查

创建虚构读者和一本测试书，检索书名后登记借出，再执行归还，对照借阅历史与库存。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
aopalliance-1.0.jar
commons-dbcp-1.4.jar
commons-logging-1.2.jar
commons-pool-1.5.4.jar
jackson-annotations-2.9.0.jar
jackson-core-2.9.9.jar
jackson-databind-2.9.9.jar
javax.servlet-api-3.1.0.jar
jstl-1.2.jar
mybatis-3.4.1.jar
mybatis-spring-1.3.0.jar
mysql-connector-java-5.1.29.jar
spring-aop-4.2.2.RELEASE.jar
spring-beans-4.2.2.RELEASE.jar
spring-context-4.2.2.RELEASE.jar
spring-core-4.2.2.RELEASE.jar
spring-expression-4.2.2.RELEASE.jar
spring-jdbc-4.2.2.RELEASE.jar
spring-tx-4.2.2.RELEASE.jar
spring-web-4.2.2.RELEASE.jar
spring-webmvc-4.2.2.RELEASE.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
