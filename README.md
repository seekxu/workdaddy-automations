# WorkDaddy 自动化任务示例仓库

本仓库是 WorkDaddy 自动化任务的公开示例仓库，演示如何通过仓库提供可发现的自动化任务。

> 仓库简介中已包含关键词 `WorkDaddyAutomationRepository`，WorkDaddy 会通过该关键词自动收录仓库，并读取 `tasks/` 目录下的 `*.json` 任务文件。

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

### 方式一：在 WorkDaddy 中直接发现

1. 打开 WorkDaddy 的「自动化」页
2. 点击「发现更多自动化任务」
3. 在列表中找到来自本仓库的任务
4. 点击「导入」，导入后的任务默认停用，确认安全后再启用

### 方式二：克隆后修改为自己的任务仓库

```bash
git clone https://github.com/seekxu/workdaddy-automations.git
cd workdaddy-automations
```

1. 删除 `tasks/` 中不需要的示例任务
2. 把自己的自动化任务 JSON 放入 `tasks/` 目录
3. 提交并推送到 GitHub 或 Gitee
4. 在仓库简介中加入关键词 `WorkDaddyAutomationRepository`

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
