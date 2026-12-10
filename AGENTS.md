# 开发约定

- 使用 Java 17 兼容语法和 Maven，不随意升级依赖。
- 按功能组织包，需要时在功能内部拆分 controller、service 等层。
- 数据库、Redis、Spring Cloud 和 AI SDK 按需引入。
- 配置及密钥通过环境变量注入，不提交真实密钥。
- 新案例补充问题、原理、运行方式、预期结果和常见追问。
- 修改后执行 mvn verify，无法执行时明确说明。
