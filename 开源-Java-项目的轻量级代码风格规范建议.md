# 开源 Java 项目的轻量级代码风格规范建议

考虑 RuyiSDK IDE 目前以快速迭代功能为首要目标的开源项目，在 Google Style 的基础上，建议采用一套**平衡开发效率和代码质量**的风格规范。以下是我根据实践经验总结的建议方案：

## 一、核心原则

1. **易读性优先**：让新手开发者能快速理解代码
2. **适度宽松**：减少不必要的格式限制
3. **关键约束**：保证基础一致性
4. **渐进式改进**：随着项目成熟逐步增加规范

## 二、具体风格规范建议

### 1. 基础格式规范

```java
// 缩进：4个空格（比Google的2空格更易读）
public class ExampleClass {
    // 成员变量与方法之间1个空行
    private int count;
    
    // 方法间2个空行
    /**
     * 简化的方法注释 - 只说明核心功能
     * @param input 输入字符串
     */
    public void process(String input) {
        // 逻辑块之间1个空行
        if (input == null) {
            throw new IllegalArgumentException();
        }
        
        String result = input.trim();
        System.out.println(result);
    }
    
    
    // 链式调用按点号换行
    public Builder createBuilder() {
        return new Builder()
            .setName("test")
            .setCount(10)
            .build();
    }
}
```

### 2. 注释规范（轻量级）

| 元素 | 注释要求 | 示例 |
|------|----------|------|
| 公开类 | 必须，说明职责 | `/** 处理用户认证相关逻辑 */` |
| 公开方法 | 必须，说明功能+参数 | `/** 验证用户密码，返回是否匹配 */` |
| 复杂私有方法 | 建议 | `// 使用XX算法计算权重` |
| 成员变量 | 仅需特殊变量 | `/* 缓存最近访问时间 */` |
| 代码块 | 按需添加 | `// 这里需要同步因为...` |

### 3. 命名规范

| 类型 | 规范 | 好例子 | 坏例子 |
|------|------|--------|--------|
| 类名 | UpperCamelCase | `UserService` | `user_service` |
| 方法名 | lowerCamelCase | `calculateTotal` | `CalculateTotal` |
| 变量名 | lowerCamelCase | `itemCount` | `item_count` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRIES` | `maxRetries` |
| 包名 | 全小写 | `org.ruyisdk.core` | `org.ruyisdk.Core` |

### 4. 推荐Checkstyle配置

创建`ruyisdk_checks.xml`：

```xml
<?xml version="1.0"?>
<!DOCTYPE module PUBLIC "-//Checkstyle//DTD Checkstyle Configuration 1.3//EN"
    "https://checkstyle.org/dtds/configuration_1_3.dtd">

<module name="Checker">
  <module name="TreeWalker">
    <!-- 基础格式 -->
    <module name="Indentation">
      <property name="basicOffset" value="4"/>
    </module>
    <module name="RegexpSingleline">
      <property name="format" value="\t"/>
      <property name="message" value="禁止使用制表符"/>
    </module>
    
    <!-- 命名规范 -->
    <module name="ConstantName"/>
    <module name="LocalVariableName"/>
    <module name="MemberName"/>
    <module name="MethodName"/>
    <module name="PackageName"/>
    <module name="ParameterName"/>
    <module name="TypeName"/>
    
    <!-- 关键质量规则 -->
    <module name="EmptyBlock"/>
    <module name="NeedBraces"/>
    <module name="AvoidStarImport"/>
    <module name="UnusedImports"/>
  </module>
  
  <!-- 文件长度宽松限制 -->
  <module name="FileLength">
    <property name="max" value="1500"/>
  </module>
  
  <!-- 行长度宽松限制 -->
  <module name="LineLength">
    <property name="max" value="120"/>
  </module>
</module>
```

## 三、工程化实践建议

### 1. 开发环境配置

1. **IDE模板**：共享团队代码模板
   - Eclipse: Window > Preferences > Java > Code Style
   - IDEA: File > Settings > Editor > Code Style

2. **编辑器配置**（项目根目录放`.editorconfig`）
   ```ini
   root = true
   
   [*.java]
   indent_style = space
   indent_size = 4
   end_of_line = lf
   charset = utf-8
   trim_trailing_whitespace = true
   insert_final_newline = true
   ```

### 2. 渐进式质量门禁

| 阶段 | 要求 | 工具 |
|------|------|------|
| 本地开发 | 基础格式检查 | IDE插件实时提示 |
| Git提交 | 禁止明显坏味道 | pre-commit hook + Checkstyle |
| CI构建 | 关键质量检查 | Maven/Gradle Checkstyle插件 |
| Code Review | 人工检查可读性 | PR模板中添加检查项 |

### 3. 文档建议

在项目`CONTRIBUTING.md`中包含：

````markdown
## 代码风格指南

### 基础规范
- 缩进：4个空格
- 行宽：不超过120字符
- 命名：见下表

| 元素类型 | 规范 |
|----------|------|
| 类 | `UpperCamelCase` |
| 方法 | `lowerCamelCase` |
| 常量 | `UPPER_SNAKE_CASE` |

### 快速格式化代码
```bash
mvn com.coveo:fmt-maven-plugin:format
```

### 检查风格问题
```bash
mvn checkstyle:check
```

**注意**：不确定时请保持与现有代码风格一致！
````

## 四、取舍建议

1. **必须严格执行**：
   - 基础缩进和命名规范
   - 禁止提交编译警告
   - 简单的Javadoc要求

2. **可以适当放宽**：
   - 方法行数限制
   - 类成员数量
   - 复杂的代码复杂度检查

3. **推荐工具链**：
   - 格式化：`fmt-maven-plugin`
   - 检查：Checkstyle + SpotBugs基础规则
   - 代码评审：GitHub PR模板中添加检查清单

这样的规范既保证了基础一致性，又不会给新手开发者造成太大负担，特别适合快速迭代的开源项目初期阶段。随着项目成熟，可以逐步增加更多规范要求。