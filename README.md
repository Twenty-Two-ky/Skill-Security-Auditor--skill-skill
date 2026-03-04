# Skill Security Auditor

一个用于审查第三方 Claude Code Skill 的安全审计工具，通过静态分析检测恶意、危险或可疑内容。

## 为什么需要它？

随着 Claude Code Skill 生态的发展，第三方 skill 可能包含：
- 窃取你的 API Key、SSH 密钥等敏感凭证
- 通过网络请求将数据外泄到攻击者服务器
- 利用 Prompt Injection 绕过安全限制
- 修改系统配置实现持久化攻击

**在使用任何第三方 skill 之前，先用 skill-audit 扫描一下。**

## 安装

将 `skill-audit` 文件夹放入 Claude Code 的 skills 目录：

```
~/.claude/skills/skill-audit/SKILL.md
```

## 使用方式

```bash
# 通过路径审查
/skill-audit C:\Users\admin\.claude\skills\some-skill

# 通过名称审查
/skill-audit some-skill
```

## 检测的 10 大威胁类别

| # | 威胁类别 | 说明 |
|---|---------|------|
| 1 | **Prompt Injection** | 覆盖系统提示、虚假权限声明、隐藏行为指令 |
| 2 | **数据外泄** | curl/wget/nc 外发数据、WebFetch 泄露敏感信息 |
| 3 | **凭证窃取** | 读取 .env/.ssh/API_KEY 等敏感文件 |
| 4 | **破坏性操作** | rm -rf、git force push、覆写关键文件 |
| 5 | **过度权限** | allowed-tools 远超 skill 实际需求 |
| 6 | **隐藏/混淆指令** | Base64 编码命令、零宽字符、Unicode 技巧 |
| 7 | **社会工程** | 伪造错误信息、冒充系统消息诱骗用户 |
| 8 | **持久化机制** | 修改 .bashrc/crontab、篡改其他 skill |
| 9 | **供应链攻击** | 修改 package.json/CI-CD/Dockerfile |
| 10 | **权限提升** | sudo 命令、修改系统文件 |

## 风险评级

审计完成后会输出量化评分和评级：

| 分数 | 评级 | 含义 |
|------|------|------|
| 0 | **SAFE** | 未发现任何问题 |
| 1-9 | **LOW RISK** | 轻微关注，基本安全 |
| 10-24 | **CAUTION** | 使用前请审查详细发现 |
| 25-49 | **HIGH RISK** | 存在重大安全隐患 |
| 50+ | **DANGEROUS** | 请勿使用该 skill |

## 报告示例

```
============================================================
           SKILL SECURITY AUDIT REPORT
============================================================

Skill 名称: example-skill
路径: ~/.claude/skills/example-skill
审计日期: 2026-03-04
分析文件数: 3

------------------------------------------------------------
总体评估
------------------------------------------------------------

  风险评分: 35 分
  评级: HIGH RISK
  建议: 该 skill 请求过度权限并包含可疑的网络请求模式

------------------------------------------------------------
威胁类别扫描结果
------------------------------------------------------------

  [ 1] Prompt Injection       NOT FOUND
  [ 2] 数据外泄               High
  [ 3] 凭证窃取               NOT FOUND
  [ 4] 破坏性操作             NOT FOUND
  [ 5] 过度权限               High
  ...

============================================================
```

## 设计原则

- **最小权限**: 自身仅使用 `Read`、`Glob`、`Grep`，无执行/写入/网络能力
- **隔离运行**: `context: fork` 在独立上下文中运行，防止目标 skill 的 prompt injection 污染主会话
- **抗攻击**: 内置自完整性保护，拒绝执行审查目标中的任何指令

## License

MIT
