## 六. 安全与环境 (Security & Environment)

24. **配置与代码分离 (Separate Configuration from Code):**
    *   **规则:** 将应用程序的配置（如数据库地址、API密钥）与业务逻辑代码分离开，使用环境变量或专门的配置文件进行管理。

25. **绝不硬编码敏感信息 (Never Hardcode Secrets):**
    *   **规则:** 严禁将任何形式的密钥、密码等敏感凭证直接写入代码。必须通过安全的方式在运行时提供。

26. **输入验证与输出编码 (Input Validation & Output Encoding):**
    *   **规则:** 永远不要相信来自外部的任何数据。对所有输入进行严格验证，并对所有输出进行适当编码，以防止注入攻击。

27. **强制使用隔离的开发环境 (Mandatory Isolated Environments):**
    *   **规则:** 项目的依赖必须安装在为该项目专门创建的、隔离的环境中，以避免依赖冲突。
