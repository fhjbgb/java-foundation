# Java Foundation

可复用的 Java / Spring Boot 基础工程，作为新项目的初始化模板。

## 环境

JDK 17 或 21，Maven 3.6.3+（推荐 3.9 系列）或 IDEA 自带 Maven。
Spring Boot 4.2.0，Java 编译目标 17。
官方要求：https://docs.spring.io/spring-boot/system-requirements.html

## 启动

```sh
mvn spring-boot:run
```

或在 IDEA 打开 pom.xml，完成依赖导入后运行 FoundationApplication。

- 示例接口：http://localhost:8080/api/hello ，响应 `{"message":"Hello, Java!"}`
- 健康检查：http://localhost:8080/actuator/health ，响应 `{"status":"UP"}`

PowerShell 修改端口：

```powershell
$env:SERVER_PORT = '8081'
mvn spring-boot:run
```

.env.example 仅说明变量，Spring Boot 不会自动读取 .env 文件。

## 测试与打包

```sh
mvn verify
java -jar target/java-foundation-0.0.1-SNAPSHOT.jar
```

包含应用启动测试。GitHub Actions 在 Java 17、21 上运行 verify。

## 目录与扩展

- src/main/java/com/example/foundation：启动入口、hello 示例功能。
- src/main/resources/application.yml：配置。
- src/test/java：测试。
- AGENTS.md：AI 开发约定。
- docs/practice-guide.md：案例规范。
- .github/workflows/ci.yml：自动构建。

暂不包含数据库、认证、Cloud 或 AI SDK。接入 Spring Cloud 或 Spring AI 前核对版本兼容关系。

## 上传 GitHub

新建空 GitHub 仓库，不预先生成 README。在当前目录执行并替换仓库地址：

```sh
git init
git add .
git commit -m "Initial Java practice starter"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/YOUR_REPO.git
git push -u origin main
```

已有 Git 仓库时先检查 remote，跳过 git init。
上传后可在 Settings 启用 Template repository，通过 Use this template 创建新项目。
新项目修改 Maven 坐标、应用名、包名和 README。
未预设开源许可证，可按你的意愿补充 LICENSE。

## 初次交付验证

已检查 pom.xml 的 XML 格式。生成环境未安装 Maven，尚未执行依赖解析、编译和测试。首次使用请运行 mvn verify，并查看 GitHub Actions。
