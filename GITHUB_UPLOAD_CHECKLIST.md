# GitHub 上传前检查清单（本项目）

这份清单用于确保项目可以安全、稳定地上传到 GitHub。

## 1) 已完成的本地整改

- 已补充 `.gitignore`：
  - 忽略 `dataset/`、`dataset.zip`、`*.zip`
  - 忽略 `.vscode/` 本地编辑器配置
  - 忽略 `runs/`、`wandb/`、`*.cache`、`*.tmp`、`*.bak`

## 2) 上传前建议执行

在项目根目录执行：

```powershell
git init
git add .
git status
```

确认 `git status` 中**没有**以下内容：

- 数据集原始文件（如 `dataset/`、`dataset.zip`）
- 训练输出目录（如 `runs/`）
- 本地环境文件（如 `.vscode/`、`.env`）
- 模型权重（如 `.pt`、`.onnx`、`.engine`）

## 3) 首次提交（示例）

```powershell
git commit -m "chore: prepare project for GitHub upload"
git branch -M main
git remote add origin <你的仓库地址>
git push -u origin main
```

## 4) 你的仓库建议

- 仓库名示例：`zhihai-algorithm-competition`
- 在仓库 About 中补充：任务简介、数据来源、运行入口（`train.py` / `val.py` / `detect.py`）
- 如需公开数据，请在 README 写明下载方式，不直接上传大体积数据文件

## 5) 常见失败排查

- 推送报文件过大（>100MB）：
  - 说明有大文件被暂存，执行：

```powershell
git rm -r --cached dataset dataset.zip
git rm -r --cached runs
```

  - 然后重新：

```powershell
git add .
git commit -m "fix: remove large files from index"
```

- 已经提交了敏感信息：
  - 立即在对应平台重置密钥
  - 使用历史重写工具清理后再强推（如果需要我可以帮你给出精确命令）
