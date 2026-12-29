# SKILL 单体仓库测试

本项目就是测试的仓库

安装测试工作区：`../test-skill-install`

## 测试点

主要是测试，各种情况下的 SKILL 识别情况，不做真实安装

### `bunx skills add -l moeshin/test-skill-monorepo#<commit-hash>`  

* 报告中使用 `npx skills add -l moeshin/test-skill-monorepo#<commit-hash>`
* 输出不保留空行。
* 当子 skill 没有识别出来，追加 `--skill <skill>` 再执行一次，报告追加，而不是覆盖上一次没有检测到的。

### `./gh-skill-list.expect <commit-hash>`  

* 报告中使用 `gh skill install moeshin/test-skill-monorepo --pin <commit-hash>`

## 测试结果

追加到 [REPORT.md](../../REPORT.md)

```
## <commit-hash>

<tree>

### 测试点...
```

### `<tree>`

* SKILL.md 结构树
* `# <skill-name>` 追加在后面就行
