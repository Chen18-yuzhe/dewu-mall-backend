# Dewu Style Mall Backend

一个仿得物 App 核心业务流程的 Spring Boot 电商后端项目，覆盖用户、商品、商品详情、订单、支付记录等模块。项目适合作为 Java 后端学习、Spring Boot + MyBatis 实战、简历项目和二次开发模板。

> 说明：本项目为学习和技术演示项目，与“得物”官方无关，不包含官方代码、素材或商业数据。

## 项目亮点

- 商品分页查询：支持商品列表分页接口，适合首页、列表页场景。
- 商品详情：支持按商品 ID 查询尺码、价格、库存等详情信息。
- 用户系统：包含注册、登录、登出基础流程。
- 订单模块：支持创建订单、查询近期支付成功订单。
- 支付流程：封装支付请求、支付流水记录、支付状态枚举。
- 分层结构清晰：Controller/API、Service、DAO、Model、Param、DataObject 分层明确。
- 常见后端技术栈：Spring Boot、MyBatis、MySQL、Redis、Druid、PageHelper、支付宝 SDK。

## 技术栈

| 分类 | 技术 |
|---|---|
| 语言 | Java 8/11 |
| 框架 | Spring Boot 2.3 |
| ORM | MyBatis |
| 数据库 | MySQL |
| 缓存 | Redis / Redisson |
| 分页 | PageHelper |
| 数据源监控 | Druid |
| 支付 | Alipay SDK |
| 构建 | Maven / Maven Wrapper |

## 目录结构

```text
src/main/java/com/youkeda/dewu
├── api              # 对外 REST API
├── control          # 页面/控制器入口
├── dao              # MyBatis DAO
├── dataobject       # 数据库映射对象
├── model            # 业务模型和枚举
├── param            # 请求参数对象
├── service          # 业务服务接口
├── service/impl     # 业务服务实现
└── util             # 工具类
```

## 核心接口

| 模块 | 方法 | 路径 | 说明 |
|---|---|---|---|
| 用户 | POST | `/api/user/reg` | 用户注册 |
| 用户 | POST | `/api/user/login` | 用户登录 |
| 用户 | GET | `/api/user/logout` | 用户登出 |
| 商品 | GET | `/api/product/page` | 商品分页查询 |
| 商品详情 | GET | `/api/productdetail/productId` | 根据商品 ID 查询详情 |
| 订单 | POST | `/api/order/add` | 创建订单 |
| 订单 | GET | `/api/order/queryrecentpaysuccess` | 查询近期支付成功订单 |
| 支付 | POST | `/api/alipay/pay` | 发起支付并记录支付流水 |

## 本地运行

### 1. 环境准备

- JDK 8 或 JDK 11
- Maven 3.6+
- MySQL 5.7/8.0
- Redis

### 2. 配置数据库和 Redis

复制示例配置：

```bash
cp src/main/resources/application-example.properties src/main/resources/application.properties
```

或直接通过环境变量覆盖默认配置：

```bash
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_DATABASE=dewudb
MYSQL_USERNAME=root
MYSQL_PASSWORD=your_password
```

### 3. 启动项目

Windows:

```bash
mvnw.cmd spring-boot:run
```

macOS / Linux:

```bash
./mvnw spring-boot:run
```

默认服务地址：

```text
http://localhost:8080
```

## API 调用示例

商品分页：

```bash
curl "http://localhost:8080/api/product/page?page=1&pageSize=10"
```

用户注册：

```bash
curl -X POST "http://localhost:8080/api/user/reg" \
  -d "userName=test_user" \
  -d "pwd=123456"
```

创建订单：

```bash
curl -X POST "http://localhost:8080/api/order/add" \
  -H "Content-Type: application/json" \
  -d '{"userId":"1","productId":"1","amount":1}'
```

## 适合继续完善的方向

- 增加数据库初始化 SQL，降低新用户运行成本。
- 增加 Swagger/OpenAPI 文档，让接口更容易体验。
- 增加 Docker Compose，一键启动 MySQL、Redis 和应用。
- 增加单元测试和接口测试，提高项目可信度。
- 增加前端截图、接口演示 GIF 或在线 Demo。
- 增加商品搜索、购物车、收藏、优惠券、库存扣减等电商核心能力。

## GitHub 获取 Star 的建议

想让项目更容易获得 Star，建议重点做这几件事：

1. README 第一屏讲清楚“这是一个什么项目、解决什么问题、技术栈是什么”。
2. 上传 2-4 张截图或 GIF，包括接口调试、数据库表、项目结构、运行效果。
3. 提供一键运行方式，最好补充 Docker Compose。
4. 加上 GitHub Topics：`spring-boot`、`mybatis`、`java`、`ecommerce`、`mall`、`redis`、`mysql`、`backend`、`learning-project`。
5. 写一篇配套文章，比如《从 0 到 1 仿得物后端项目实战》，把 GitHub 链接放在文章开头。
6. 在 README 放清楚学习路线和适合人群，让别人知道为什么要收藏。
7. 保持 commit 清晰，给每个模块单独提交，项目会显得更可信。

## License

MIT License
