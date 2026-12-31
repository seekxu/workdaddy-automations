# WorkDaddy 自动化任务示例仓库

本仓库是 WorkDaddy 自动化任务的公开示例仓库，用于演示 `tasks/` 目录结构和任务 JSON 格式。

> **注意：本示例仓库未在仓库简介中添加自动发现标识 `WorkDaddyAutomationRepository`，因此本仓库本身不会出现在 WorkDaddy 的公开任务发现列表中。**

如果你基于本仓库创建自己的公开自动化任务仓库，需要在**你自己的仓库简介**中加入关键词 `WorkDaddyAutomationRepository`，WorkDaddy 才会自动收录该仓库并读取其中的 `tasks/*.json` 任务文件。

## 目录结构

```text
.
├─ README.md
├─ LICENSE
└─ tasks/
   ├─ hello-workdaddy.json
   ├─ daily-account-checkin.json
   ├─ daily-growth-streak-claim.json
   ├─ buddy-travel.json
   └─ close-buddy-popups.json
```

`tasks/` 目录中的每个 `.json` 文件都是一个自动化任务，可以是本地任务 JSON，也可以是 `workdaddy.automation-package` 格式的任务包。

## 使用方式

### 方式一：直接查看示例

1. 打开本仓库的 `tasks/` 目录，查看示例任务 JSON
2. 在 WorkDaddy 的「自动化」页手动导入或参考示例创建任务
3. 本仓库本身不会被公开任务发现列表收录

### 方式二：克隆后创建自己的任务仓库

```bash
git clone https://github.com/seekxu/workdaddy-automations.git
cd workdaddy-automations
```

1. 删除 `tasks/` 中不需要的示例任务
2. 把自己的自动化任务 JSON 放入 `tasks/` 目录
3. 提交并推送到 GitHub 或 Gitee
4. **在你自己的仓库简介中加入关键词 `WorkDaddyAutomationRepository`**
5. 在 WorkDaddy 的「自动化 → 发现更多自动化任务」中刷新，即可看到你的任务

> 只有仓库简介包含 `WorkDaddyAutomationRepository` 的公开仓库才会被自动发现；本示例仓库故意未添加该标识，避免示例任务出现在公开任务列表中。

## 示例任务

| 文件 | 说明 |
| --- | --- |
| `hello-workdaddy.json` | 最小示例：手动运行后写日志并弹出提示，不访问网络、不操作账号 |
| `daily-account-checkin.json` | 循环账号静默签到 |
| `daily-growth-streak-claim.json` | 每日领取连续登录奖励 |
| `buddy-travel.json` | 派猫猫旅行 |
| `close-buddy-popups.json` | 页面就绪后自动关闭首页弹窗 |

## 任务格式

推荐使用 `schemaVersion: 3`。最小结构示例：

```json
{
  "schemaVersion": 3,
  "id": "example-task",
  "revision": 1,
  "name": "示例任务",
  "description": "任务说明",
  "enabled": true,
  "concurrency": { "policy": "skip" },
  "trigger": { "type": "manual", "oncePerNavigation": true },
  "schedule": { "type": "manual" },
  "variables": {},
  "steps": [
    { "op": "log.write", "message": "任务已运行", "params": {} }
  ],
  "onSuccess": [],
  "onFailure": []
}
```

## 安全说明

- 公开仓库中的任务均为第三方内容，WorkDaddy 与任务作者无归属关系
- 导入后的任务默认停用，请先检查任务步骤和网络访问地址再启用
- 不要在任务 JSON 中写入账号令牌、Cookie 或其他凭据
- 示例任务仅供演示和参考，请根据自己的需求修改

## 许可

本仓库中的示例任务沿用 GNU Affero General Public License v3.0 or later，详见 `LICENSE`。
