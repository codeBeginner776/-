# -
这是一个作业管理系统的设计代码和对应文件的仓库
# 作业管理系统

## 项目简介
基于 Spring Boot + MyBatis-Plus + JWT 的作业管理平台，支持教师发布作业、学生提交作业、教师评分审核及基于角色的权限控制。

## 技术栈
- 后端框架：Spring Boot
- ORM 框架：MyBatis-Plus
- 身份认证：JWT
- 数据库：MySQL
- 接口文档：Swagger 3.0
- 工具类：Hutool

## 核心功能
- 用户登录与注册，密码采用 MD5 加密存储
- 基于角色的权限控制，支持管理员、教师、学生三种角色
- 动态菜单加载，不同角色登录后看到不同菜单
- 教师发布作业，支持上传作业文件和填写作业要求
- 学生提交作业，同一作业不可重复提交
- 教师对已提交的作业进行评分和审核
- 文件上传与下载，基于 MD5 实现文件去重

## 数据库核心表
- sys_user：用户表，存储用户账号、密码、角色等信息
- sys_role：角色表，定义系统角色
- sys_menu：菜单表，存储系统菜单信息
- sys_role_menu：角色菜单关联表，控制不同角色的菜单权限
- user_file：教师发布的作业表
- student_file：学生提交的作业表，包含提交内容和评分
- sys_file：通用文件表，用于文件存储和去重
- sys_dict：字典表，存储图标等系统常量

## 项目结构
- src/main/java/com.rabbiter.hwm/common：通用类，包含常量定义和统一返回结果封装
- src/main/java/com.rabbiter.hwm/config：配置类，包含拦截器、跨域、Swagger 等配置
- src/main/java/com.rabbiter.hwm/controller：控制层，接收并处理前端请求
- src/main/java/com.rabbiter.hwm/entity：实体类，与数据库表一一对应
- src/main/java/com.rabbiter.hwm/exception：全局异常处理
- src/main/java/com.rabbiter.hwm/mapper：数据访问层，操作数据库
- src/main/java/com.rabbiter.hwm/service：业务接口层
- src/main/java/com.rabbiter.hwm/service/impl：业务实现层，编写核心业务逻辑
- src/main/java/com.rabbiter.hwm/utils：工具类，包含 Token 生成解析、路径处理等
- src/main/resources：配置文件目录
- HomeworkManagerApplication.java：项目启动类

## 快速启动
1. 导入项目根目录下的 db.sql 文件创建数据库表结构
2. 修改 application.yml 或 application-dev.yml 中的数据库连接配置
3. 运行 HomeworkManagerApplication.java 的 main 方法启动服务
4. 启动成功后访问 http://localhost:8080/swagger-ui/ 查看接口文档

## 默认账号
- 管理员：admin / 123456
- 教师：teacher / 123456
- 学生：student / 123456
