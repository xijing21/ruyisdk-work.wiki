## 使用Checkstyle Eclipse 插件对代码进行规范检查

---

### **1. 安装 Checkstyle 插件**
#### **方法 1：通过 Eclipse Marketplace（推荐）**
1. 打开 Eclipse，点击 `Help > Eclipse Marketplace`。
2. 搜索 **"Checkstyle"**，选择 **"Checkstyle Plug-in"** 安装。
3. 重启 Eclipse。

#### **方法 2：手动安装（离线或特定版本）**
1. 下载插件包：访问 [Checkstyle 官网](https://checkstyle.org/eclipse-cs-update-site/) 获取更新站点 URL。
2. 在 Eclipse 中点击 `Help > Install New Software`，输入更新站点 URL 安装。

---

### **2. 配置 Checkstyle 规则**
#### **步骤 1：选择或导入规则文件**
1. 打开配置页面：  
   `Window > Preferences > Checkstyle`。
2. **默认规则**：  
   - 内置规则（如 `Google Checks`、`Sun Checks`）可直接使用。
3. **自定义规则**（推荐）：  
   - 点击 **"New"**，选择 **"External Configuration File"**，导入团队的 `.xml` 规则文件（如 [Google Java Style](https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/google_checks.xml)）。

#### **步骤 2：启用实时检查**
1. 在 `Checkstyle` 配置页勾选：  
   - `Run Checkstyle on file save`（保存文件时自动检查）。  
   - `Run Checkstyle on full build`（全量构建时检查）。

---

### **3. 对已有代码进行规范检查**
#### **方式 1：单文件/项目检查**
1. 右键项目或文件，选择 `Checkstyle > Check Code with Checkstyle`。
2. 检查结果会显示在 **"Problems" 视图** 中，格式如下：  
   ```
   [Checkstyle] Method name 'doSomething' must match pattern '^[a-z][a-z0-9][a-zA-Z0-9]*$'.
   ```

#### **方式 2：批量检查整个工作空间**
1. 点击菜单 `Checkstyle > Check all projects`。
2. 查看 **"Violations" 视图**（需手动打开：`Window > Show View > Other > Checkstyle > Violations`），按严重性分类展示问题。

---

### **4. 修复检查出的问题**
#### **自动修复（部分支持）**
1. **快速修复**：  
   - 在代码编辑器中，光标移动到有问题的行，按 `Ctrl+1`（Quick Fix），选择 Checkstyle 提供的修复建议（如重命名方法、添加注释等）。
   - **示例**：  
     ```java
     public void DoSomething() {} // 违反命名规范
     ```
     快速修复后：  
     ```java
     public void doSomething() {} // 符合驼峰命名
     ```

#### **手动修复**
1. **批量修改命名规范**：  
   - 使用 Eclipse 重构工具（`Alt+Shift+R`）重命名变量/方法。  
2. **格式化代码**：  
   - 按 `Ctrl+Shift+F` 使用 Eclipse 格式化（需提前配置格式规则与 Checkstyle 一致）。

#### **忽略特定问题**
1. 使用 `@SuppressWarnings("checkstyle:规则名")` 注解：  
   ```java
   @SuppressWarnings("checkstyle:MethodName")
   public void LegacyMethod() {} // 跳过该方法名检查
   ```
2. 在规则文件中配置排除文件/目录：  
   ```xml
   <module name="SuppressionFilter">
     <property name="file" value="config/suppressions.xml"/>
   </module>
   ```

---

### **5. 导出报告（可选）**
1. 右键项目，选择 `Checkstyle > Generate Report`。
2. 报告格式为 **HTML/XML**，包含所有违规项及位置。

---

### **6. 与团队共享配置**
1. **导出规则文件**：  
   - 在 `Checkstyle` 配置页面，选择规则后点击 **"Export"**，保存为 `.xml` 文件。  
2. **团队统一配置**：  
   - 将规则文件放入项目根目录（如 `config/checkstyle.xml`），通过版本控制（Git）共享。  
   - 在 Eclipse 中引导团队成员导入同一规则文件。

---

### **7. 高级技巧**
#### **与 Maven 集成（确保构建时检查）**
1. 在 `pom.xml` 中添加插件：  
   ```xml
   <plugin>
       <groupId>org.apache.maven.plugins</groupId>
       <artifactId>maven-checkstyle-plugin</artifactId>
       <version>3.2.1</version>
       <configuration>
           <configLocation>config/checkstyle.xml</configLocation>
       </configuration>
   </plugin>
   ```
2. 运行检查：  
   ```bash
   mvn checkstyle:check
   ```

#### **批量修复重复代码**
- 使用 **Eclipse 重构工具**：  
  - `Extract Method`（提取重复代码为方法）。  
  - `Inline`（合并冗余变量）。

---

### **常见问题解决**
1. **问题：规则不生效？**  
   - 检查 Eclipse 中是否启用了正确的规则文件（`Window > Preferences > Checkstyle > Active Checkstyle`）。  
2. **问题：误报太多？**  
   - 调整规则文件，关闭不相关检查（如注释检查 `JavadocMethod`）。  
3. **问题：性能卡顿？**  
   - 在配置中排除测试代码目录：  
     ```xml
     <module name="BeforeExecutionExclusionFileFilter">
         <property name="fileNamePattern" value=".*Test\.java"/>
     </module>
     ```

---

### **总结流程图**
```mermaid
graph TD
    A[安装插件] --> B[配置规则]
    B --> C[运行检查]
    C --> D{问题类型?}
    D -->|自动修复| E[Quick Fix]
    D -->|手动修复| F[重构/格式化]
    D -->|忽略| G[@SuppressWarnings]
    E & F & G --> H[导出报告/共享配置]
```

通过以上步骤，您可以高效地对已有代码进行规范检查和修复，确保团队代码风格统一！
<img width="1042" height="861" alt="image" src="https://github.com/user-attachments/assets/8242f184-f7ec-4989-83a6-e5cf5418293f" />
https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/google_checks.xml

---
### **配置 GoogleStyle Formatter**
1. 下载 https://google.github.io/styleguide/eclipse-java-google-style.xml
2. Window > Preferences > Java > Code Style > Formatter > Import 中导入上述 eclipse-java-google-style.xml 文件
<img width="1226" height="861" alt="image" src="https://github.com/user-attachments/assets/1b329a69-1152-478f-923c-b59a766c5e00" />


### **使用 GoogleStyle Formatter 格式化Java 代码**
- 右键 > Source > Format 或者 Ctrl+Shift+F 执行格式化；
- 在 Problem View中查看存在的问题，并对照进行解决.

---
## Java 代码常见格式问题
### import 典型规范要求：
* import 语句应该按特定逻辑分组（通常顺序是：Java标准库 > 第三方库 > 项目内部包）
* 每组之间只允许一个空行分隔
* 同一组内不允许有空行
