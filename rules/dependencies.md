## 五. 依赖管理策略 (Dependency Management Strategy)

19. **依赖引入审查 (Dependency Introduction Vetting):**
    *   **规则:** 添加任何新的第三方依赖包前，必须审查其**维护状态**、**开源许可证**、**已知安全漏洞**和**社区声誉**。

20. **依赖版本与文档查阅 (Dependency Version & Documentation Review):**
    *   **规则:** 开发过程中引入的依赖包必须是经过社区验证的稳定版本。在开发和集成过程中，必须通过官方渠道或指定工具（如 context7 mcp server）查阅其最新文档，以确保正确使用并遵循最佳实践。

21. **定期依赖更新与审计 (Regular Dependency Updates & Audits):**
    *   **规则:** 项目应建立定期审查和更新其依赖包的机制，并使用自动化工具扫描所有依赖中的已知安全漏洞。

22. **最小化依赖原则 (Principle of Minimal Dependencies):**
    *   **规则:** 优先使用语言/框架的内置标准库或项目中已有的依赖来解决问题。只有在显著收益时才引入新依赖。

23. **强制使用版本锁定文件 (Mandatory Use of Lock Files):**
    *   **规则:** 项目必须使用并提交版本锁定文件（如 `package-lock.json`, `poetry.lock`），以确保可复现的、确定性的依赖安装。
