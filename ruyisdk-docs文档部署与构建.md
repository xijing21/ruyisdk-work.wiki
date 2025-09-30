docs是作为ruyisdk-website 仓库的一个submodule存在的，最终在网页上呈现的效果需要联合 ruyisdk-website 构建的效果一起看。

## 1. 环境准备：安装nodejs（Windows）
~[nodejs官网](https://nodejs.org/zh-cn/download) 下载最新的LTS稳定版本~

https://nodejs.org/dist/ 下载 22.4.1 版本

如果下载的是zip压缩包，在 Windows 上通过 ZIP 包安装 Node.js 后，无需额外安装步骤，只需配置环境变量即可直接使用。以下是详细操作指南：

### **1. 配置系统环境变量**
Node.js 可执行文件位于解压目录下（如 `D:\myProgram\node-v22.4.1-win-x64`），需将其添加到系统 PATH 中：
#### 步骤：
1. **打开「此电脑」→ 右键「属性」→ 「高级系统设置」→ 「环境变量」**  
2. 在 **「系统变量」** 区域找到 `Path`，点击「编辑」。  
3. 点击「新建」，输入 Node.js 解压路径（例如：`D:\myProgram\node-v22.4.1-win-x64`）。  
4. 点击「确定」保存所有窗口。

### **2. 验证安装**
打开 **命令提示符（CMD）** 或 **PowerShell**，输入以下命令验证：
```cmd
node -v       # 输出 Node.js 版本（如 v22.4.1）
npm -v        # 输出 npm 版本（如 10.2.3）
```

### **可选：全局 npm 包管理**
若需安装全局 npm 包（如 Vue CLI），可使用：
```cmd
npm install -g @vue/cli   # 全局安装 Vue CLI
```
---

## 代码准备
1. 分别 clone [ruyisdk-website](https://github.com/ruyisdk/ruyisdk-website) 仓库 和 [docs](https://github.com/ruyisdk/docs) 仓库的代码到本地
```
git clone https://github.com/ruyisdk/ruyisdk-website.git
git clone https://github.com/ruyisdk/docs.git
```

2. 将 docs 同步到 ruyisdk-website/docs 目录下；

3. 开始构建：[参考CI脚本](https://github.com/ruyisdk/docs/pull/106/files)

```


装个nodejs
clone下来之后，进ruyisdk-website\docs目录，并拷贝docs仓库内容到ruyisdk-website\docs下
npm install
————
npm run build 以后
npm run serve 就可以直接开浏览器看效果
浏览器预览：http://localhost:3000/
```

## 本地操作记录：
D:\vscodeSpace\ruyisdk-website\docs
D:\vscodeSpace\ruyisdk-docs\docs

CMD下执行：
```
# 检查mode环境和版本：建议22.4.1
node --version
npm cache clean --force  #清理缓存
npm config set registry https://npmmirror.com/  （更快）
npm config set registry https://registry.npm.taobao.org
npm config get registry  

d:
cd D:\vscodeSpace\ruyisdk-website\

# D:\vscodeSpace\ruyisdk-website 下操作：
xcopy /E /I /Y "D:\vscodeSpace\ruyisdk-docs\docs\*" "D:\vscodeSpace\ruyisdk-website\docs"
这个命令会：
- /E：复制所有子目录，包括空的
- /I：如果目标不存在，会自动创建目录
- /Y：直接覆盖已存在的文件而不提示

# (首次执行）安装项目依赖（根据 package-lock.json 安装确切的依赖版本）
npm ci  首次建议
在项目目录中安装所需的依赖包
npm install  更新建议
#npm config set registry https://registry.npmmirror.com/
#npm install dotenv-cli --save-dev --strict-ssl=false


启动本地开发服务器来查看网站效果
npm start

# 构建网站
npm run build
# npx update-browserslist-db@latest  （更新时）

# 本地预览构建后的网站
npm run serve
浏览器预览：http://localhost:3000/

```
