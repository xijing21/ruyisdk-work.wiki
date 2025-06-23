### 在pr合入之前，需要对代码进行测试，如何获取pr对应的代码？

以 pr#33为例：
```
git clone https://github.com/ruyisdk/ruyisdk-eclipse-plugins.git
git fetch origin pull/33/head:pr33-test
git checkout pr33-test
```

实际操作中，将`git fetch origin pull/33/head:pr33-test`中的pr编号改成实际的pr编号即可。


***

本地环境：
```
git remote -v
git fetch upstream pull/33/head:pr33-test
git checkout pr33-test

// 删除本地分支
git branch -D pr33-test
```
