# 校园二手交易平台

这是一个面向校园场景的二手物品交易平台，采用前后端分离架构。系统提供闲置物品发布、浏览搜索、收藏、留言沟通、下单交易、收货地址管理以及后台管理等功能，适合作为软件工程与 UML 课程设计、Java Web 综合实训或二手交易系统学习项目。

## 项目简介

校园二手交易平台旨在帮助校内用户更方便地发布和流转闲置物品。普通用户可以注册登录、发布商品、查看商品详情、收藏商品、留言咨询、下单购买并管理个人订单；管理员可以登录后台，对用户、商品和订单进行统一管理。

## 技术栈

### 后端

- Java 8
- Spring Boot 2.4.0
- MyBatis
- MySQL 8.0
- Maven
- Lombok
- Hutool
- Fastjson

### 前端

- Vue 2
- Vue Router
- Element UI
- Axios
- jQuery
- Vue CLI

## 功能模块

- 用户模块：用户注册、登录、退出、个人信息维护、密码修改
- 商品模块：闲置商品发布、商品列表、商品详情、分类/关键词查询、商品状态更新
- 收藏模块：收藏商品、取消收藏、查询我的收藏
- 留言模块：商品留言、留言列表、我的留言、删除留言
- 订单模块：创建订单、订单详情、更新订单、我买到的、我卖出的
- 地址模块：收货地址新增、修改、删除、查询
- 文件模块：商品图片上传与图片访问
- 管理后台：管理员登录、用户管理、商品管理、订单管理、管理员账号管理

## 目录结构

```text
.
├── README.md
├── 运行必看.txt
├── 数据库sql/
│   └── DB_School_Trade.sql
└── 代码/
    ├── pic/                         # 示例图片资源
    ├── school-trade-backend/        # Spring Boot 后端
    │   ├── pom.xml
    │   └── src/main/
    │       ├── java/com/shanzhu/st/
    │       │   ├── controller/      # 接口控制层
    │       │   ├── service/         # 业务接口
    │       │   ├── service/impl/    # 业务实现
    │       │   ├── mapper/          # MyBatis Mapper 接口
    │       │   ├── entity/          # 实体类
    │       │   ├── config/          # Web 配置
    │       │   └── utils/           # 工具类
    │       └── resources/
    │           ├── application.yml
    │           └── mapper/          # MyBatis XML
    └── school-trade-frontend/       # Vue 前端
        ├── package.json
        ├── vue.config.js
        ├── public/
        └── src/
            ├── api/
            ├── assets/
            ├── components/
            ├── router/
            └── utils/
```

## 环境要求

- JDK 1.8+
- Maven 3.6+
- MySQL 8.0+
- Node.js 16 左右版本
- npm
- 推荐开发工具：IntelliJ IDEA、Navicat 或其他 MySQL 管理工具

## 启动步骤

### 1. 初始化数据库

1. 新建 MySQL 数据库：

```sql
CREATE DATABASE DB_School_trade DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

2. 导入数据库脚本：

```text
数据库sql/DB_School_Trade.sql
```

### 2. 配置后端

打开后端配置文件：

```text
代码/school-trade-backend/src/main/resources/application.yml
```

根据本地环境修改数据库连接信息：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/DB_School_trade?characterEncoding=UTF-8&useSSL=false&serverTimezone=GMT&allowPublicKeyRetrieval=true
    username: root
    password: root
```

图片上传目录默认配置为：

```yaml
userFilePath: D:/pic
```

可以将 `代码/pic` 中的示例图片复制到 `D:/pic`，也可以修改 `userFilePath` 为自己的本地图片目录。

### 3. 启动后端

进入后端目录：

```bash
cd 代码/school-trade-backend
mvn spring-boot:run
```

后端默认服务地址：

```text
http://localhost:8080
```

### 4. 启动前端

进入前端目录：

```bash
cd 代码/school-trade-frontend
npm install
npm run serve
```

前端访问地址通常为：

```text
http://localhost:8081
```

如果端口被占用，请以终端实际输出的地址为准。

## 默认账号

### 管理员

```text
账号：11
密码：123123
```

### 普通用户

```text
账号：18777777777
密码：123456
```

## 常用接口概览

- 用户接口：`/user`
- 管理员接口：`/admin`
- 商品接口：`/idle`
- 收藏接口：`/favorite`
- 留言接口：`/message`
- 订单接口：`/order`
- 订单地址接口：`/order-address`
- 收货地址接口：`/address`
- 文件上传接口：`/file`
- 图片访问接口：`/image`

## 注意事项

- 项目中原始运行说明文件可能存在编码显示问题，推荐优先参考本文档。
- 前端依赖请通过 `npm install` 安装，不建议将 `node_modules` 提交到仓库。
- 后端启动前请确保 MySQL 已启动，并且数据库名、账号、密码与 `application.yml` 一致。
- 图片目录路径尽量不要包含中文或特殊字符，避免本地文件访问异常。

## 项目地址

[https://github.com/ZXZ05/second-hand-trading-platform](https://github.com/ZXZ05/second-hand-trading-platform)
