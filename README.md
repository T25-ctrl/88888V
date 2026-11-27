# 熬鹰资本带单监控 · QQ 邮箱提醒

监控币安公开带单组合的最新成交/仓位记录，并通过 QQ 邮箱 SMTP 推送通知。可在本机运行，也可部署到 GitHub Actions 云端定时运行。

> 项目仅使用 Python 标准库，无需 `pip install`。要求 Python 3.9+。

## 文件说明

| 文件 | 用途 |
|---|---|
| `binance_alert.py` | 核心监控：拉取公开记录、去重、发 QQ 邮件（本地运行入口） |
| `binance_watch.py` | 归档公开记录到 CSV / Excel |
| `github_monitor.py` | 云端入口：在 `monitor-state` 分支保存去重状态并调用监控 |
| `trade_report.py` | HTML 报表（依赖缺失的 `report_template.html`，暂不可用） |
| `.github/workflows/binance-monitor.yml` | GitHub Actions 定时任务（每 5 分钟） |

## 快速开始（本地）

```powershell
python binance_alert.py --check                  # 验证币安接口
$env:QQ_EMAIL = "你的QQ号@qq.com"
$env:QQ_SMTP_CODE = "你的16位SMTP授权码"          # 不是 QQ 登录密码
python binance_alert.py --test --qq              # 测试邮件
python binance_alert.py --interval 60 --qq       # 正式监控，Ctrl+C 停止
```

去重状态保存在 `.binance_alert.sqlite3`（已在 `.gitignore` 中排除）。

## 云端部署（GitHub Actions）

1. 用本仓库创建 GitHub 仓库（建议 Public：标准 runner 免费且不限分钟数）。
2. 进入 **Settings → Secrets and variables → Actions → New repository secret**，添加：
   - `QQ_EMAIL`：QQ 邮箱地址
   - `QQ_SMTP_CODE`：QQ 邮箱 SMTP 授权码（不是登录密码）
3. 打开 **Actions** 标签，选择「币安带单 QQ 邮箱提醒」→ **Run workflow**，模式选 `test`。
4. 确认运行成功、邮箱收到测试邮件；首次运行会创建 `monitor-state` 分支保存基准，**不要删除该分支**。

工作流手动模式：`test`（建立基准并发测试邮件）、`diagnose`（仅检查连通性）、`preview`（发一条最新记录）。

注意：公开仓库若 60 天无任何仓库活动，GitHub 会自动暂停定时任务，届时做一次提交即可恢复。

## 安全说明

- QQ 邮箱务必使用 **SMTP 授权码**，不要把授权码写进代码或提交到仓库。
- 状态保存在 `monitor-state` 分支，不占用 Actions 存储。
- 本项目不含任何读取 QQ 聊天记录、键盘记录或本地文件外发的代码；"QQ"仅指 QQ 邮箱提醒。

## 许可证

上游仓库未声明开源许可证。
