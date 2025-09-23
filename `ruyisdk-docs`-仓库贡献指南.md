## `ruyisdk/docs` 仓库贡献指南
### Docusaurus技术方案
`ruyisdk/docs` 仓库的 `zh 分支`，是作为 `ruyisdk-website` 仓库（官网）的一个文档模块存在的。需要配合 `ruyisdk-website` 仓库整体技术方案去撰写文档。

1.   `ruyisdk-website/package.json` 文件：
    - 在 `ruyisdk-website` 仓库的根目录下，肯定存在一个 `package.json` 文件。
    - 打开这个文件，查看 `dependencies` 或 `devDependencies` 字段。一般会定义诸如 `"@docusaurus/core"` 和 `"@docusaurus/preset-classic"`（或其他 Docusaurus Preset）等包依赖。
    - **示例**：
      ```json
      {
        "name": "ruyisdk-website",
        "version": "1.0.0",
        "dependencies": {
          "@docusaurus/core": "3.4.0",
          "@docusaurus/preset-classic": "3.4.0",
          // ... 其他依赖
        }
      }
      ```

2.  配置文件`docusaurus.config.js`（或 `.ts`）文件
    - Docusaurus 项目根目录下必然存在一个 `docusaurus.config.js`（或 `.ts`）文件。这个文件是项目的核心配置，定义了站点的标题、主题、导航栏、插件等。

3.  目录结构：`ruyisdk-website` 仓库基本采用的就是标准的 Docusaurus 项目常用的结构
    - 标准的 Docusaurus 项目通常有以下几个目录：
        - `docs/`: 存放文档的 `.md` 或 `.mdx` 文件。
        - `src/`: 存放 React 组件、自定义页面 (`src/pages`)、CSS 样式等。
        - `static/`: 存放静态资源，如图片、favicon、下载文件等。
        - `sidebars.js`: 定义文档侧边栏导航结构的文件。

---

### 文档贡献指南与注意事项
#### 贡献流程指南

1.  **Fork & Clone**:
    - Fork `ruyisdk/docs` 仓库到您自己的 GitHub 账户。
    - 将 fork 后的仓库克隆到本地：`git clone https://github.com/your-username/docs.git`
    - **注意：** 您直接贡献的是 `docs` 仓库，而不是 `ruyisdk-website`。

2.  **选择正确分支**:
    - 根据您要修改的文档语言，切换到对应的分支。例如，修改中文文档就在 `zh` 分支上进行：
      ```bash
      git checkout zh
      ```

3.  **本地预览（强烈推荐）**:
    - 为了确保修改正确，最好能在本地运行主网站 (`ruyisdk-website`) 来进行预览。这意味着您需要同时克隆 `docs` 和 `ruyisdk-website` 两个仓库。
    - **本地预览步骤**：
      - Clone `ruyisdk/ruyisdk-website`。
      - 在 `ruyisdk-website` 目录下，按照它的 README 安装依赖 (`npm install`)。
      - 将您本地正在修改的 `docs` 仓库目录，**复制或软链接**到 `ruyisdk-website` 的根目录下，覆盖原有的 `docs` 文件夹。
      - 在 `ruyisdk-website` 目录下运行 `npm start`。
      - 打开 `http://localhost:3000/docs/` 即可实时预览您的更改效果。这是避免出错的最有效方式。
    - **实战技巧**：
      - **软链接方法**（推荐，避免重复复制）：在 `ruyisdk-website` 根目录执行 `ln -s /path/to/your/local/docs docs`（Linux/macOS）或 `mklink /J docs \path\to\your\local\docs`（Windows）。
      - **常见问题**：如果预览时页面空白或报错，请检查浏览器控制台。很可能是 `docs` 目录下的文档语法错误（如 Front Matter 格式错误）导致构建失败。

4.  **进行修改并提交**:
    - 进行您的文档重构工作（调整目录、修改内容等）。
    - 使用 `git add` 和 `git commit` 提交更改。**注意 DCO**：如果项目要求，需要在 commit 消息中加上 `-s` 参数来签署提交（`git commit -s -m "你的提交信息"`）。
    - 将更改推送到您 fork 的仓库：`git push origin zh`
    - **实战技巧**：
      - 提交前务必使用 `git status` 确认修改的文件符合预期，避免提交无关文件。
      - 大规模重构时，建议按功能模块拆分多个小提交，便于 review 和回滚。

5.  **创建 Pull Request (PR)**:
    - 在 GitHub 上，从您 fork 的 `zh` 分支向官方的 `ruyisdk/docs` 仓库的 `zh` 分支发起 Pull Request。
    - PR 会自动触发 `PR checks` 工作流检查 DCO。
    - **实战技巧**：
      - PR 描述中清晰说明修改目的、测试情况，如有界面变化最好附上预览截图。
      - 如果 DCO 检查失败，需要重新提交签署，可以使用 `git commit --amend -s` 然后 `git push --force-with-lease`。

#### 重要注意事项

- **链接处理（重中之重！）**:
    - **绝对不要使用绝对路径**：不要写 `https://github.com/ruyisdk/docs/blob/zh/...`。
    - **使用相对路径**：Docusaurus 在构建时会处理相对路径。
    - **在同一目录下**：链接到同目录下的文件，直接写 `[链接文本](./filename.md)`。
    - **链接到上级或下级目录**：使用 `../` 和 `文件夹/`。
        - 例如，从 `docs/package-manager/install.md` 链接到 `docs/package-manager/advanced/config.md`，应写 `[配置](./advanced/config.md)`。
        - 链接到 `docs/getting-started.md`，应写 `[快速上手](../getting-started.md)`。
    - **使用文档 ID（推荐）**：Docusaurus 支持为每个文档定义一个唯一的 `id`（在文档的 Markdown 元数据中）。链接时使用 `[链接文本](namespace:doc-id)` 的方式更不容易出错。请参考现有文档的写法。
    - **实战技巧**：
      - **链接验证**：本地预览时务必点击每个链接确认跳转正确。
      - **锚点链接**：链接到章节时使用 `[链接文本](./file.md#章节标题)`，Docusaurus 会自动生成锚点。

- **目录结构调整**:
    - 移动或重命名文件后，**必须更新 `sidebars.js` 文件**。这个文件定义了导航侧边栏的结构，它与文件的实际路径是独立的。如果你移动了文件但没改 `sidebars.js`，链接会 404。
    - **建议**：调整目录结构时，最好一次只完成一个小的改动，然后通过本地预览确认导航和链接都正确，再继续下一步。
    - **实战技巧**：
      - **批量重命名**：使用 IDE 的重构功能，可以自动更新文件内的链接引用。
      - **侧边栏结构**：`sidebars.js` 中的每个条目对应一个文档的 `id`，而不是文件路径。确认文档的 Front Matter 中 `id` 字段与侧边栏配置一致。

- **Front Matter**:
    - 每个 Markdown 文件顶部都有元数据（Front Matter），通常包括 `id`, `title`, `sidebar_label`, `sidebar_position` 等。修改文件时注意保留这些信息，它们是生成导航和页面标题的关键。
    - **实战技巧**：
      - `sidebar_position` 控制排序，数字越小位置越靠前。可以使用小数如 `2.5` 在 2 和 3 之间插入新文档。
      - `slug` 字段可自定义 URL 路径，但一般不建议修改，以免旧链接失效。

- **图片等静态资源**:
    - 图片文件应放在 `docs` 仓库的特定目录下（如 `docs/assets/images/`），使用相对路径引用：`![图片描述](./assets/images/example.png)`。
    - **注意**：不要放在 `ruyisdk-website/static/` 下，因为部署时只会使用 `docs` 仓库的内容。

---

### 文档常见的规范说明
#### 代码块
1. 代码块加上语言定义，比如bash、c、xml 等；
2. bash 代码块中命令前缀统一要求如下：
```
$  引导代表以普通用户运行代码行
#  引导为注释
无前导为输出
```

3. 代码块内部不要缩进，比如：

- 推荐：
```c
#include <stdio.h>
```

- 不推荐：
```c
    #include <stdio.h>
```

4. **实战技巧**：
   - 对于需要高亮特定行的代码块，可以使用 `{numberLines}` 或 `{numberLines: 5}`（从第5行开始编号）：
     ````c {numberLines: 3}
     #include <stdio.h>
     
     int main() {
         printf("Hello World\n"); // 这行会被高亮显示行号
         return 0;
     }
     ````

#### 文档元数据（Front Matter）规范
每个文档开头应该包含标准的 Front Matter：
```yaml
---
id: unique-document-identifier  # 唯一标识，侧边栏引用依据
title: 文档标题  # 浏览器标签和正文标题显示
sidebar_label: 侧边栏显示名称  # 可选，如不设置则使用 title
sidebar_position: 1  # 在侧边栏中的排序位置
description: 页面描述  # 用于SEO
---
```

---

### 多架构标签页的实现

用标签页（Tabs）来展示 x86、ARM、RISC-V 的安装指南是一个非常棒的用户体验优化。Docusaurus 官方完美支持这一功能。

#### 实现方案：使用 Docusaurus Tabs 组件

Docusaurus 内置了 `@docusaurus/theme-common` 包，其中包含了 `<Tabs>` 和 `<TabItem>` 组件。您可以直接在 Markdown (.md) 或 MDX (.mdx) 文件中使用它们。

**具体步骤：**

1.  **确认环境**：确保您的 Docusaurus 版本是 v2.0+（从您的配置看肯定是）。

2.  **编写文档**：
    - 在相应的安装文档中（例如 `install.md`），使用以下语法：

      ````markdown
      ## 安装指南

      请根据您的系统架构选择对应的安装方式：

      import Tabs from '@theme/Tabs';
      import TabItem from '@theme/TabItem';

      <Tabs groupId="arch">
        <TabItem value="x86" label="x86_64" default>
          ### 对于 x86_64 架构

          这里是 x86 系统的安装命令和说明。
          ```bash
          curl -fsSL https://ruyisdk.com/install-x86.sh | sh
          ```
        </TabItem>

        <TabItem value="arm" label="ARM64 (aarch64)">
          ### 对于 ARM64 架构

          这里是 ARM 系统的安装命令和说明。
          ```bash
          curl -fsSL https://ruyisdk.com/install-arm.sh | sh
          ```
        </TabItem>

        <TabItem value="riscv" label="RISC-V">
          ### 对于 RISC-V 架构

          这里是 RISC-V 系统的安装命令和说明。
          ```bash
          curl -fsSL https://ruyisdk.com/install-riscv.sh | sh
          ```
        </TabItem>
      </Tabs>

      安装完成后，您可以...
      ````

3.  **关键参数解释**：
    - `<Tabs groupId="arch">`：`groupId` 非常重要。如果多个标签页组设置了相同的 `groupId`，那么在一个组内切换标签，其他相同 `groupId` 的组也会同步切换。这非常适合在同一个页面里有多处需要根据架构切换内容的地方（例如，安装命令一组，配置说明另一组），能保持状态同步。
    - `<TabItem value="x86" label="x86_64" default>`：
        - `value`：是该标签项的唯一标识符。
        - `label`：是显示在标签页上的文字。
        - `default`：指定这个标签是默认选中的。

#### 最佳实践建议

1.  **一致性**：在所有涉及架构差异的页面（安装、配置、故障排除等）都使用相同的 `groupId="arch"` 和 `value`（如 `x86`, `arm`, `riscv`）。这样用户在"安装"页面选择了 `ARM64`，然后跳到"配置"页面时，配置的标签页会自动显示 ARM64 的内容，体验极佳。

2.  **MDX 文件**：如果标签页内的内容非常复杂（包含多个组件、自定义样式等），可以考虑将文件后缀从 `.md` 改为 `.mdx`，以获得更强大的 JSX 编写能力。

3.  **默认值设置**：将用户群体最庞大的架构（很可能是 `x86`）设置为 `default`，提供最直接的默认体验。

4.  **清晰的标签**：`label` 要清晰易懂，可以使用 `x86_64`、`ARM64 (aarch64)` 这种既专业又通俗的写法。

5.  **实战技巧**：
    - **内容差异化**：确保不同架构的内容有实质差异，避免只有命令中的URL不同。可以补充架构特定的注意事项、依赖包等。
    - **嵌套使用**：可以在 TabItem 内部再嵌套使用其他组件，如警告框、代码块等。
    - **URL 同步**：Docusaurus 会自动将选中的 Tab 状态同步到 URL 的 hash 中，用户可以通过链接直接分享特定架构的文档视图。

通过这种方式，您就可以在一个文档文件中，优雅地组织三种不同架构的安装说明，用户通过点击标签即可切换，无需滚动长长的页面或跳转到不同文件，体验非常好。

---

### 排错与求助

如果在贡献过程中遇到问题：
1. **首先检查**：本地预览是否正常，浏览器控制台是否有错误信息
2. **查阅文档**：[Docusaurus 官方文档](https://docusaurus.io/zh-CN/docs) 
3. **参考现有代码**：查看 `ruyisdk/docs` 仓库中类似功能的实现方式
4. **提交 Issue**：在 `ruyisdk/docs` 仓库提交详细的问题描述，包括环境信息、错误日志和复现步骤

这些补充内容基于实际贡献经验，应该能帮助贡献者避免常见的陷阱，提高贡献效率。