# 论文项目管理

一个中文 Codex skill，用于接手论文项目、整理研究证据，以及判断哪些管理记录可以合并或延后。适合预研、实验交接和论文写作阶段。

## 使用示例

在 Codex 中打开论文工作区，输入：

```text
用 $paper-project-management 审核这个工作区。哪些记录重复？哪些证据应该保留？先给建议。
```

也可以用于交接：

```text
用 $paper-project-management 写一份交接记录，让下一位合作者能找到当前研究问题、
已经得到的结果、结果对应的版本，以及下一步要做什么。
```

## 安装

把仓库克隆到个人 Codex 技能目录。使用默认目录时，可以执行以下命令。

**Windows PowerShell**

```powershell
git clone https://github.com/liankaibihai/paper-project-management.git (Join-Path $HOME ".codex/skills/paper-project-management")
```

**macOS 或 Linux**

```sh
git clone https://github.com/liankaibihai/paper-project-management.git "${CODEX_HOME:-$HOME/.codex}/skills/paper-project-management"
```

如果自定义了 Codex 的主目录，将仓库放在该目录的 `skills/paper-project-management` 下。安装后，在新的 Codex 对话中用 `$paper-project-management` 调用。完整工作方法见 [SKILL.md](SKILL.md)。

## 许可证

[MIT](LICENSE)
