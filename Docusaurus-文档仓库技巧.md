
docusaurus：https://docusaurus.io/zh-CN/docs/next

基于 Docusaurus 技术方案的文档仓库建设还有很多重要的方法和技巧。以下是一些关键补充：

## 文档组织与架构设计

### 1. 版本化管理策略
```markdown
# 版本化文档结构
docs/
├── docs/
│   ├── current/          # 最新开发版文档
│   ├── 1.0/             # 1.0 稳定版文档
│   └── 0.9/             # 0.9 历史版本文档
```
- **多版本支持**：Docusaurus 内置版本管理，适合 SDK/API 文档
- **版本切换器**：自动生成版本下拉菜单，用户可切换不同版本文档
- **当前版本标记**：明确标识哪个是最新稳定版

### 2. 国际化(i18n)最佳实践
```javascript
// docusaurus.config.js
module.exports = {
  i18n: {
    defaultLocale: 'zh',
    locales: ['zh', 'en', 'ja'],
  },
};
```
- **目录结构**：`i18n/zh/docusaurus-plugin-content-docs/current/`
- **翻译同步**：使用 Crowdin 或类似工具管理翻译流程
- **语言切换器**：在导航栏显示语言选择器

## 内容创作增强技巧

### 3. 高级 Markdown/MDX 功能

#### 3.1 警告和提示框
````markdown
:::note 基本信息
这是普通提示信息
:::

:::tip 技巧提示
这里有实用的技巧
:::

:::important 重要内容
需要特别注意的内容
:::

:::caution 警告
操作可能存在风险
:::

:::danger 危险操作
可能导致严重问题的操作
:::
````

#### 3.2 内容折叠/展开
````markdown
<details>
<summary>点击查看详细配置</summary>

```yaml
server:
  port: 8080
  host: localhost
```
</details>
````

#### 3.3 文件下载链接
```markdown
[下载配置文件](../assets/configs/app.config.yaml)
```
- 文件应放在 `docs/assets/` 目录下
- Docusaurus 会自动处理相对路径

### 4. 自定义组件开发
```jsx
// 在 docs/src/components/ArchDiagram.jsx
import React from 'react';

export default function ArchDiagram({ title, children }) {
  return (
    <div className="arch-diagram">
      <h3>{title}</h3>
      {children}
    </div>
  );
}

// 在 MDX 文件中使用
import ArchDiagram from '@site/src/components/ArchDiagram';

<ArchDiagram title="系统架构图">
  这里是架构说明内容...
</ArchDiagram>
```

## 导航与搜索优化

### 5. 侧边栏高级配置
```javascript
// sidebars.js
module.exports = {
  tutorialSidebar: [
    {
      type: 'category',
      label: '入门指南',
      collapsed: false, // 默认展开
      items: [
        'getting-started',
        {
          type: 'link',
          label: '外部链接',
          href: 'https://example.com',
        },
      ],
    },
    {
      type: 'html',
      value: '<div class="sidebar-divider">高级主题</div>',
      defaultStyle: true,
    },
  ],
};
```

### 6. 搜索优化
```javascript
// docusaurus.config.js
module.exports = {
  themes: [
    [
      '@docusaurus/theme-classic',
      {
        algolia: {
          appId: '你的APP_ID',
          apiKey: '你的API_KEY',
          indexName: '你的索引名',
        },
      },
    ],
  ],
};
```

## 性能与SEO优化

### 7. 图片优化规范
```markdown
![架构图](./assets/images/architecture.png)
{width="800" height="400"}
```
- **图片格式**：优先使用 WebP，备选 PNG/JPG
- **尺寸规范**：建议宽度不超过 1200px
- **懒加载**：Docusaurus 自动支持图片懒加载
- **ALT文本**：必须为所有图片提供有意义的alt文本

### 8. SEO元数据配置
```yaml
---
# 在文档 Front Matter 中
title: 页面标题
description: 页面描述（150字符以内）
keywords: [关键词1, 关键词2, 关键词3]
image: /img/social-card.png  # 社交分享图片
---
```

## 开发与部署最佳实践

### 9. 环境变量配置
```javascript
// docusaurus.config.js
const isProduction = process.env.NODE_ENV === 'production';

module.exports = {
  url: isProduction ? 'https://ruyisdk.com' : 'http://localhost:3000',
  baseUrl: isProduction ? '/docs/' : '/',
};
```

### 10. 自定义样式主题
```css
/* src/css/custom.css */
:root {
  --ifm-color-primary: #25c2a0;
  --ifm-color-primary-dark: #21af90;
}

/* 自定义组件样式 */
.arch-diagram {
  border: 1px solid var(--ifm-color-emphasis-300);
  border-radius: 8px;
  padding: 1rem;
  margin: 1rem 0;
}
```

### 11. 插件生态系统利用
```javascript
// docusaurus.config.js
module.exports = {
  plugins: [
    // 数学公式支持
    'docusaurus-plugin-math',
    // Mermaid 图表
    'docusaurus-plugin-mermaid',
    // PDF 导出
    'docusaurus-plugin-pdf',
  ],
};
```

## 质量控制与团队协作

### 12. 文档测试与验证
```yaml
# 在 GitHub Actions 中添加文档测试
- name: Check links
  uses: gaurav-nelson/github-action-markdown-link-check@v1
  with:
    use-quiet-mode: 'yes'
    config-file: '.github/markdown-link-check.json'
```

### 13. 代码块实时验证
````markdown
```bash title="安装命令" showLineNumbers
$ curl -fsSL https://ruyisdk.com/install.sh | sh
$ ruyi --version
```
````

### 14. 内容审查清单
在提交 PR 前检查：
- [ ] 所有链接有效
- [ ] 代码块可执行且结果正确
- [ ] 图片路径正确且已优化
- [ ] Front Matter 完整准确
- [ ] 侧边栏导航正确
- [ ] 移动端显示正常
- [ ] 搜索功能正常

## 高级功能实现

### 15. API 文档自动生成
```javascript
// 使用插件自动从代码生成 API 文档
plugins: [
  [
    'docusaurus-plugin-typedoc',
    {
      entryPoints: ['../src/index.ts'],
      tsconfig: '../tsconfig.json',
    },
  ],
],
```

### 16. 交互式示例
```jsx
// 在 MDX 文件中嵌入可交互的代码示例
import { Playground } from '@site/src/components/Playground';

<Playground>
{`function hello() {
  return "Hello, Ruyi SDK!";
}`}
</Playground>
```

这些方法和技巧可以帮助您构建更加专业、易用且功能丰富的文档系统。关键是保持一致性，建立团队规范，并充分利用 Docusaurus 提供的各种功能来提升文档质量和用户体验。