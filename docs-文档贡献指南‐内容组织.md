⚠️注意：内部公约⚠️
- 代码块：需要 docs 全部引用官网新的 <CodeBlocks /> ，以实现显示的时候带$，但是拷贝的时候不带 $ 的效果。参考  https://ruyisdk.org/download 

注意：bash代码块是默认隐藏复制按钮，需要自己打开？

- 复制按钮有效的：

```
<CodeBlock lang="bash" code={`
$ ruyi version
`} />
```
- 复制按钮无效的情况：
```
<CodeBlock lang="bash" showTitleCopyButton="true" code={`
eval "$(ruyi --output-completion-script=bash)"
`} />
```