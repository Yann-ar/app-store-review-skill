# App Store Review Checklist Skill

[中文](#中文) | [English](#english)

<a id="中文"></a>
## 中文

一个面向 Codex 等支持 `SKILL.md` 的代理的 iOS / iPadOS 上架检查技能。它将项目检查、发行版本测试、审核账号、隐私、内购、商店页面与被拒后的处理整合为基于证据的工作流。

### 能做什么

- 根据实际项目和提交范围筛选适用检查，标注 **通过、问题、未验证、不适用**。
- 核对 Apple 当前官方规则，给出问题证据、相关来源、修复与验证方式。
- 区分静态代码检查、模拟器、TestFlight、沙盒购买和 App Store Connect 实际状态。
- 根据真实材料整理审核备注和被拒后的回复草稿，不编造测试结果。

它不能保证通过审核；没有实际访问权限、设备或测试结果的事项会标为未验证。检查不会自动提交应用、改商店信息或修改截图。

### 安装到 Codex

将仓库中的 `skills/app-store-review-checklist` 文件夹复制到 `~/.codex/skills/app-store-review-checklist`，重新启动 Codex 后使用。也可将文件夹放入支持 Agent Skills 的其他工具所规定的位置。

```bash
git clone https://github.com/Yann-ar/app-store-review-skill.git
mkdir -p ~/.codex/skills
cp -R app-store-review-skill/skills/app-store-review-checklist ~/.codex/skills/
```

如果目标目录已存在，请先检查并备份，避免覆盖已有技能。

### 使用示例

```text
使用 $app-store-review-checklist 检查当前 iOS 项目的上架准备情况，
区分代码能确认的问题和需要我在 App Store Connect 或真机验证的项目。
```

也可以提供 Apple 的拒审消息，让它定位相关问题并起草回复。请勿将密码、私钥或真实用户数据放入公开仓库。

<a id="english"></a>
## English

An evidence-based iOS and iPadOS App Review readiness skill for Codex and other agents supporting `SKILL.md`. It covers builds, review access, privacy, purchases, store metadata and rejection triage. It distinguishes verified facts from unknowns and requires current Apple primary sources for policy claims.

Copy `skills/app-store-review-checklist` to `~/.codex/skills/app-store-review-checklist` and restart Codex. Invoke it with `$app-store-review-checklist` and provide the project or rejection details. Review account secrets should never be committed to a repository.

Apple's requirements change. This skill does not guarantee approval or submit an app on its own.
