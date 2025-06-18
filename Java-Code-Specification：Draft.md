## Java开发者阶段性代码规范学习清单

---

### **阶段1：基础规范（入门必备）**
| **主题**          | **关键规范**                                                                 | **学习资源**                                                                 |
|--------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **命名规范**       | - 类名：大驼峰（`MyClass`）<br>- 方法/变量：小驼峰（`calculateTotal()`）<br>- 常量：全大写+下划线（`MAX_SIZE`） | [Google Java Style Guide - Naming](https://google.github.io/styleguide/javaguide.html#s5.2-specific-identifier-names) |
| **基础格式**       | - 4空格缩进（非Tab）<br>- 行宽≤120字符<br>- `{}` 换行规范（K&R风格）                    | [Oracle Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) |
| **注释规范**       | - Javadoc用于公共API<br>- 避免`//`注释代码（用版本控制代替）<br>- 注释解释"为什么"而非"做什么" | [How to Write Doc Comments](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) |
| **异常处理**       | - 不捕获`Throwable`<br>- 不忽略异常（至少打印日志）<br>- 自定义业务异常                  | [Oracle异常教程](https://docs.oracle.com/javase/tutorial/essential/exceptions/) |
| **字符串操作**     | - 拼接用`StringBuilder`（循环中）<br>- **必须用`equals()`比较（非`==`）**              | [Java String Best Practices](https://www.baeldung.com/java-string) |

---

### **阶段2：进阶规范（健壮性提升）**
| **主题**            | **关键规范**                                                                 | **学习场景**                                                                 |
|----------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **国际化(I18N)**     | - **所有`toLowerCase()/toUpperCase()`必须指定`Locale`**<br>- 文本外部化（ResourceBundle） | 土耳其"I"问题、日期/数字格式化                                               |
| **资源管理**         | - 使用`try-with-resources`（实现`AutoCloseable`）<br>- 避免`finalize()`               | 文件/网络连接/DB连接泄露问题                                                 |
| **集合使用**         | - 初始化指定容量（`new ArrayList<>(200)`）<br>- 用`Collections.emptyList()`替代`null` | 避免频繁扩容、防御性编程                                                     |
| **日期时间**         | - 弃用`Date/Calendar`，用`java.time`包<br>- 时区显式处理（`ZoneId`）                  | [Java 8 Date Time API](https://www.oracle.com/technical-resources/articles/java/jf14-date-time.html) |
| **防御式编程**       | - 参数校验：`Objects.requireNonNull()`<br>- 使用`@Nullable/@NonNull`注解              | 公共API设计、防止NPE                                                        |

---

### **阶段3：高级规范（性能与安全）**
| **主题**            | **关键规范**                                                                 | **风险案例**                                                                |
|----------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **并发安全**         | - 同步区域最小化<br>- 用`java.util.concurrent`代替`synchronized`<br>- 理解`volatile`语义 | 竞态条件、死锁                                                              |
| **安全编码**         | - 防SQL注入（`PreparedStatement`）<br>- 敏感数据不打印日志<br>- 避免反射滥用           | OWASP Top 10漏洞                                                            |
| **性能陷阱**         | - 避免在循环中创建对象<br>- 缓存昂贵操作结果<br>- 使用原生类型集合（`IntStream`）        | 内存泄漏、GC频繁触发                                                        |
| **序列化**           | - 谨慎实现`Serializable`<br>- 自定义`serialVersionUID`<br>- 敏感字段`transient`        | 反序列化攻击（如Log4Shell）                                                 |

---

### **阶段4：工程化规范（团队协作）**
| **主题**            | **关键规范**                                                                 | **工具支持**                                                                |
|----------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **测试规范**         | - 单元测试覆盖率≥80%<br>- 测试数据隔离（`@BeforeEach`）<br>- 断言用AssertJ而非JUnit原生 | [JUnit 5](https://junit.org/junit5/), [Mockito](https://site.mockito.org/)   |
| **API设计**          | - 接口稳定性（`@Deprecated`迁移策略）<br>- 避免暴露实现细节<br>- 版本控制（SemVer）       | [RESTful API设计指南](https://restfulapi.net/)                               |
| **依赖管理**         | - 固定依赖版本（Maven`<dependencyManagement>`）<br>- 扫描漏洞（OWASP Dependency-Check） | [Maven Best Practices](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html) |
| **日志规范**         | - 使用SLF4J门面<br>- 日志级别合理（DEBUG/INFO/WARN）<br>- 结构化日志（JSON格式）         | [Logback配置指南](https://logback.qos.ch/manual/configuration.html)         |

---

### **学习路径建议**
1. **工具先行**（自动化检查）：
   - IDE插件：IntelliJ IDEA → `File > Settings > Editor > Inspections`
   - 静态分析：[SonarQube](https://www.sonarqube.org/)（免费版）、[SpotBugs](https://spotbugs.github.io/)
   - CI集成：Maven/Gradle + [Checkstyle](https://checkstyle.org/)、[PMD](https://pmd.github.io/)

2. **权威文档**（系统学习）：
   - [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)（业界黄金标准）
   - [Oracle Java SE规范](https://docs.oracle.com/javase/specs/)（语言基础）
   - [Effective Java 3rd](https://learning.oreilly.com/library/view/effective-java-3rd/)（实践圣经）

3. **场景化训练**：
   - 代码审计：在[GitHub Security Lab](https://securitylab.github.com/)分析真实漏洞
   - 重构练习：用[Refactoring Guru](https://refactoring.guru/)模式重构不良代码
   - 参与开源：贡献[Apache项目](https://projects.apache.org/)（强制规范审查）

> **关键原则**：规范不是教条，而是**降低认知负荷的工具**。  
> 初期通过工具强制执行，中期理解设计原理，后期能灵活权衡规范与场景需求。