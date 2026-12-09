---
name: deliver-check
description: "Use before handing any AI-made deliverable to a person, a customer, a public repo, or a CI pipeline: code, documents, reports, generated files, or a claim that something was tested/finished/verified. Catches deliverables that look done but are not: claims of verification with no evidence, 0-byte or truncated files, shell commands that lie (test -w, grep -I, /dev/tcp), exit codes read from the wrong place, secrets and local paths leaked into text, stale version strings. Not for reviewing design quality or business logic."
version: 0.1.0
license: MIT
---

# 交付前自查（deliver-check）

AI 交的活，最常见的两种瞎话：

1. **「已跑过 / 已验证」** — 后面没有任何可核的东西（命令输出、退出码、文件指纹、时间戳）。
2. **「已生成 / 已完成」** — 文件在，但是 0 字节、被截断、或者根本不是它说的那个版本。

这个技能只干一件事：**在东西交出去之前，把这七类问题一条条查出来，每条给出位置和可复跑的证据。**

## 什么时候用

- 要把 AI 写的东西交给客户、同事、公开仓库、CI。
- AI 说「测试通过」「跑过了」「已验证」。
- 文件是 AI 生成的，你还没打开看过。
- 你要发出去的内容里可能带本机路径、密钥、内部代号。

**不适用**：审设计好不好看、审业务逻辑对不对。这个技能只查「它说的和实际的是不是一回事」。

## 七条检查

逐条过，每条都要留下证据。没有证据就等于没查。

### 1. 「已验证」到底有没有留痕

看到「已验证 / 已跑过 / 测试通过」这类话，找它后面跟着的实际输出。

合格：命令行原文、退出码、输出摘要、文件 md5/字节数、时间戳。
不合格：只有一句结论，什么都没有。

### 2. 0 字节与截断文件

列出的每个交付文件，字节数必须 > 0。生成类任务（网页、报告、导出）要额外确认最后一个是否有内容结尾。

### 3. 说谎的 shell 命令

这三个在不同环境里会骗人，必须用第二条命令交叉验证：

| 命令 | 骗法 | 怎么验 |
|---|---|---|
| `test -w` | 恒返回真，只查权限位不看真实策略 | 用 `node -e "fs.accessSync(p, fs.constants.W_OK)"` 看 errno |
| `grep -I` | 参数不支持时退出码也是 1，和「没匹配到」分不开 | 先用必命中样本跑一遍，确认工具本身活着 |
| `/dev/tcp` | 桩实现，恒连得上 | 用真 socket 试，看 ECONNREFUSED |

### 4. 退出码不能读管道末尾

`cmd | tee log; echo $?` 拿到的是 `tee` 的退出码，不是 `cmd` 的。

必须：先单独跑 `cmd`，取 `$?`，再处理输出。

### 5. 带出去的东西

发出去之前扫一遍：本机绝对路径、密钥样式（`sk-`、`ghp_`、`AKIA`、私钥头）、JWT、内部代号与私有仓库名、真实用户名。

### 6. 版本号是否还是旧的

改过版本的东西，发布前看三处：文件头的版本、`--help` 输出、README 里的示例。任何一处没改，就是三份代码并存。

### 7. 声明的数量与事实

「11 个页面」「27 条记录」「5 个文件」——每个数字都要能当场数出来。数不出来就是编的。

## 怎么执行

1. 列出这次要交的**每一个文件**（不要写「等等」「其他」）。
2. 对每个文件跑第 1、2、5、6 条。
3. 对这次用到的命令跑第 3、4 条。
4. 对这次声明的数字跑第 7 条。
5. 输出一张表：`文件 / 检查项 / 结果 / 证据`。任一项没有证据，标「未核」，不许写「通过」。

## 输出格式

```
交付自查
├─ 文件：<路径>  <字节>  <md5 前 8>
├─ 声明核对：<声明的 N> vs <实际 N>
├─ 谎言命令：<命令> → <交叉验证结果>
├─ 带出去的东西：<命中位置行号> 或 无
└─ 结论：PASS / FAIL（FAIL 必须列出每处位置）
```

## 一条硬规矩

**「我觉得没问题」不算结论。** 只有两种合格状态：查过且有证据，或者明确标「未核」。把「没查」说成「通过」，比没查更严重。
