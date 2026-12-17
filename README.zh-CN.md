# gitdlg

**git dialog** — 面向 Git 提交信息的 TUI 对话框编辑器。

基于 Zig 0.17 与 [libvaxis](https://github.com/rockorager/libvaxis)。作为 `$GIT_EDITOR` / `core.editor` 使用时，用 Subject + Body 表单替代纯文本编辑。

[English README](README.md)

<p align="center">
  <img src="./assets/gitdlg-usage.png" alt="gitdlg 对话框提交信息编辑器" width="900">
</p>

## 功能

- 居中对话框：Subject + Body
- Tab / Shift+Tab 切换焦点（主题 → 正文 → 确认 → 取消）
- 确认 / 取消按钮及快捷键
- 保留提交标题和正文中以 `#` 开头的内容
- 取消时恢复 Git 打开的原始文件（类似 vim `:q!`，退出码 0）
- 配色跟随终端默认色（仅 bold / dim / reverse）
- 界面随 locale 切换：默认英文；`LANG` / `LC_*` 为 `zh*` 时显示中文
- 兼容 macOS Terminal.app 中文 Subject 显示

## 构建与安装

需要 [Zig](https://ziglang.org/) **0.17.0** 或更高版本，已在 **0.17.1** 上验证。

```bash
cd /path/to/gitdlg
zig version
make build
make install
gitdlg --help
```

默认情况下，`make install` 会安装到 `~/.local/bin/gitdlg`。可通过 `PREFIX` 或 `BINDIR` 覆盖安装位置：

```bash
make install PREFIX=/usr/local
make install BINDIR=/custom/bin
```

等价 Zig 命令：

```bash
zig build -Doptimize=ReleaseFast
```

> **没有 Zig？** 如果不想编译 Zig 版本，可以 checkout 到 [`py`](https://github.com/Fykec/gitdlg/tree/py) 分支，使用纯 Python 3 实现。

### 安装 Zig 0.17（如未安装）

**macOS：** `brew install zig`

**Linux（x86_64）：**

```bash
curl -fsSL -o /tmp/zig.tar.xz \
  https://ziglang.org/download/0.17.1/zig-x86_64-linux-0.17.1.tar.xz
mkdir -p ~/.local/opt
tar -xf /tmp/zig.tar.xz -C ~/.local/opt
export PATH="$HOME/.local/opt/zig-x86_64-linux-0.17.1:$PATH"
echo 'export PATH="$HOME/.local/opt/zig-x86_64-linux-0.17.1:$PATH"' >> ~/.bashrc
```

国内镜像见 [Zig 社区镜像列表](https://ziglang.org/download/community-mirrors.txt)。

## 配置 Git

```bash
# 长期使用
git config --global core.editor gitdlg
# 或绝对路径：
git config --global core.editor /path/to/gitdlg

# 单次
GIT_EDITOR=gitdlg git commit
```

## 快捷键

| 按键 | 作用 |
|------|------|
| Tab / Shift+Tab | 切换 主题 → 正文 → 确认 → 取消 |
| 确认/取消上 ↑↓←→ | 在按钮间移动 |
| Ctrl+S | 确认（保存） |
| 按钮上 Enter | 确认或取消 |
| Esc | 取消（恢复原始 `COMMIT_EDITMSG`） |

## 测试

```bash
make test
```

也可以单独运行：

```bash
make test-unit
make test-integration
make test-smoke
make test-terminal
```

## 许可证

MIT License。Copyright (c) 2026 Jiaji Yin。详见 [LICENSE](LICENSE)。

