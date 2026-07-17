# BLS-KOX Java Server

Spring Boot 3.3 后端，多租户 SaaS 管理框架。

## 仓库关系

本仓库是从 [BLS-KOX](https://github.com/npcxl/BLS-KOX) 总仓库拆分出的独立 Java 后端子项目，对应总仓库中的 `bls-java-server` 目录。

| 独立仓库 | 说明 | 总仓库路径 |
|---------|------|-----------|
| [BLS-KOX-Admin](https://github.com/npcxl/BLS-KOX-Admin) | React 前端 | `bls-admin/` |
| [BLS-KOX-Koa](https://github.com/npcxl/BLS-KOX-Koa) | Koa 后端 | `bls-server/` |
| **BLS-KOX-Java** (当前) | Java 后端 | `bls-java-server/` |
| [BLS-KOX-Event-Service](https://github.com/npcxl/BLS-KOX-Event-Service) | 事件微服务 | `bls-event-service/` |
| [BLS-KOX-Deploy](https://github.com/npcxl/BLS-KOX-Deploy) | 部署配置 | 根目录部署文件 |

## 快速开始

```bash
# 1. 复制配置文件
cp src/main/resources/application.example.yml src/main/resources/application.yml

# 2. 修改 application.yml 中的数据库和 Redis 连接信息
#    - spring.datasource.url / username / password
#    - spring.data.redis.host / port / password

# 3. 确保 MySQL 已初始化（使用 BLS-KOX-Deploy 仓库中的 sql/Init.sql）

# 4. 编译并启动
mvn clean package -DskipTests
java -jar target/bls-java-server-1.0.0.jar
```

启动后访问：
- **API**：http://localhost:8080
- **文档**：http://localhost:8080/doc.html
- **健康检查**：http://localhost:8080/internal/health
- **指标**：http://localhost:8080/internal/metrics

## 技术栈

- **Spring Boot 3.3.5** + **Java 21**
- **MyBatis-Plus 3.5.9**
- **Spring Security** + **JWT**
- **Redis** (Lettuce)
- **Knife4j 4.5** (API 文档)
- **Argon2** 密码加密
- **Micrometer** + **Prometheus** 监控

## 目录结构

```
src/main/java/com/bls/server/
├── common/           # ApiResponse、AppException、GlobalExceptionHandler
├── config/           # SecurityConfig、RedisConfig、Knife4jConfig
├── controller/       # 控制器层
│   ├── AuthController.java
│   ├── common/       # Excel 导入导出
│   └── system/       # 用户、角色、菜单、部门、字典等
├── core/             # BaseCrudController、BaseCrudService
├── distributed/      # 分布式能力（锁、幂等、限流、链路追踪）
│   ├── lock/
│   ├── idempotent/
│   ├── ratelimit/
│   ├── trace/
│   └── metrics/
├── entity/           # MyBatis-Plus 实体
├── mapper/           # MyBatis-Plus Mapper
├── security/         # JWT、Spring Security、TenantContext
├── service/          # 业务服务层
└── websocket/        # WebSocket 实时推送
```
