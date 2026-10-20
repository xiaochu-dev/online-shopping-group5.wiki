# 在线购物系统（第 5 组）项目 Wiki

> 《软件工程实践（Ⅰ）》2026-2027-1 学期 ｜ 项目主题：在线购物系统（挑战升级）
>   
> 组长：胡成溯 ｜ 组员：黄程宇、周到（产品经理）｜ 开发方式：Scrum，两周一个迭代，共 7 次评审

## 项目简介

基于统一基线需求的「单商品售卖」在线购物系统：卖家登录后台发布商品，买家免注册提交购买意向，系统按先到先得排队、口令码撤销、进入交易自动冻结、交易结果由卖家标记。本学期在此基线上按迭代逐步升级为多商品、多用户、在线支付的完整系统。

**当前进度（第 2 次迭代，2026-10-09 ~ 10-22）**：按课程要求将系统由 Python/FastAPI 迁移至 **Java 17 + Spring Boot 3 + MyBatis-Plus + Thymeleaf + SQLite**，数据库设计、页面结构与业务规则沿用迭代 1 并做功能增强——商品由「单件在售」升级为**多商品**，新增分类字典与分类筛选、关键词搜索、商品上下架状态流转、意向提交即入队与口令码撤销。迭代 1 的 Python 版本保留在仓库 `main` 分支，作为原型参考；迭代 2 的代码在 `iter2-java` 分支。

## 文档导航

### 需求基线

- [[需求规格说明书-第5组]] —— MVP 功能需求（FR-01~FR-08）与验收清单
- [[需求澄清结论-第5组]] —— 2026-10-04 助教访谈结论（开发与验收依据）
- [[Product-Backlog-第5组]] —— 27 条特性、优先级与故事点

### 设计与部署

#### 迭代 1 基线版（Python 3.12 + FastAPI，`baseline-v1.0`）—— 第 1 次成果验收的交付对象

- [[架构设计与数据库表结构]] —— 三表 DDL、FastAPI 分层、双状态机、队列递补算法、REST 接口清单
- [[构建过程手册]] —— `build.py` 构建步骤、产物 `dist/online-shopping-group5-1.0.0.zip`、Docker 镜像构建
- [[部署手册]] —— Python 环境、`pip install`、端口 8000、Docker 部署、评审演示动线
- [[口令码与队列规则说明]] —— 口令码生命周期与队列递补设计（8 位 `token_hex(4)`，FR-04 待细化项落地）

#### 迭代 2（Java 17 + Spring Boot 3.3.5，`iter2-java` 分支）

- [[架构设计与数据库表结构-迭代2]] —— Controller-Service-Mapper-Thymeleaf 四层、四表 DDL、接口清单与实现状态
- [[构建过程手册-迭代2]] —— JDK 17 + Maven、`mvnw clean package`、产物 `target/online-shopping-group5.jar`
- [[部署手册-迭代2]] —— JDK 17 环境、端口 8080、常见问题、评审演示动线
- [[口令码与队列规则说明-迭代2]] —— 32 位口令码（`TimeUtils.randomTokenCode()` + `UNIQUE` 兜底）与队列递补设计


## 评审报告

- [[第1次阶段性评审报告]] —— 2026-10-08（MVP 基线）
- [[第1次测试记录]] —— 交叉测试 14 条验收清单全通过（2026-10-07）

## 成果验收

- [[阶段性成果验收]] —— 成果验收**总入口**（课程要求的固定首页，各次验收记录都挂在这里，提交给助教的就是这个地址）
- [[第1次成果验收]] —— 基线需求验收（五类成果物清单）

## 快速入口

### 迭代 2（Java / Spring Boot，默认）

- 卖家登录：`http://localhost:8080/login`（初始账号 admin / admin12345，首登后请改密）
- 卖家后台：`http://localhost:8080/admin`
- 基座自检：`http://localhost:8080/admin/diagnostics`（实时查看四张表的结构与行数）
- 启动方式：双击仓库根目录 `run.bat`，或执行 `mvnw.cmd spring-boot:run`

### 迭代 1（Python / FastAPI 原型，保留对照）

- 买家页面：`http://127.0.0.1:8000/product`
- 卖家后台：`http://127.0.0.1:8000/admin`

- 仓库源代码：`https://github.com/xiaochu-dev/online-shopping-group5`

## 个人汇报

- [胡成溯：第2次个人汇报](https://github.com/xiaochu-dev/online-shopping-group5/wiki/胡成溯-第2次个人汇报) —— 平台基座与账号（T2-01~T2-06）
- [黄程宇：第1次个人汇报](https://github.com/xiaochu-dev/online-shopping-group5/wiki/黄程宇-第1次个人汇报) —— 商品发布、图片校验、买家提交
