# Arch Linux 桌面与终端配置

用 [chezmoi](https://github.com/twpayne/chezmoi) 管理个人 [配置文件](https://wiki.archlinux.org/title/Dotfiles)。
桌面使用 Niri，终端使用 Foot、tmux 和 Zsh。

## 新机安装

### 1. 初始化 chezmoi

从已联网、有 sudo 权限的最小 Arch Linux 系统开始。用普通用户执行，
只迁移配置，不复制个人数据或 `/etc`。
远端初始化只能取得已推送的内容，不包含尚未发布的本地改动。

```bash
sudo pacman -Syu --needed git chezmoi git-delta
chezmoi init https://github.com/fish-www/dotfiles.git
```

首次 `chezmoi init` 会询问 Git 姓名、邮箱和 Waybar 的电池、背光及温区选项。
chezmoi 根据[初始化模板](https://www.chezmoi.io/reference/special-files/chezmoi-format-tmpl/)
生成[配置文件](https://www.chezmoi.io/reference/configuration-file/#__tabbed_1_3)。
之后可编辑 `~/.config/chezmoi/chezmoi.toml` 调整选项。

### 2. 预览并选包

`.chezmoidata/arch.yaml` 按用途筛选，不含内核、引导、微码、显卡和分区方案。
预览建议组合 `base`、`desktop`、`chinese` 的官方包，全部包名输出在同一行：

```bash
chezmoi execute-template '{{ range .arch.recommended }}{{ join " " .official }} {{ end }}{{ "\n" }}'
```

如果只需要一组，改用下面任意一条命令。选装应用时把 `development` 换成 `applications`。

```bash
chezmoi execute-template '{{ join " " .arch.recommended.desktop.official }}'
chezmoi execute-template '{{ join " " .arch.optional.development.official }}'
```

一次只运行一条预览命令。核对后，将单行包名粘到 `sudo pacman -S --needed ` 后，
检查依赖和冲突再确认。不要直接把模板输出传给 sudo。
清单不自动安装软件，也不限制 chezmoi 应用哪些配置。

- `archlinuxcn` 是第三方同步源，纯净 Arch 默认没有。先核实仓库、签名和密钥环再按需启用。
  Niri 截图快捷键需要 `mark-shot`，窗口截图还需 `inotify-tools` 监听文件读取。
  Waybar 点击更新需要 `paru`，雾凇拼音需要 `rime-ice-git`。
- `external` 表示本地同步库查不到，不等于 AUR。逐项核实来源。
  若从 AUR 构建软件（包括通过此渠道安装的 `zimfw`），先安装选装组 `development`
  中的 `base-devel`，并审阅 `PKGBUILD` 和安装脚本。不要假定 `paru` 会安装 `base-devel`。
- 启动 Zsh 前，安装 `external` 组的 `zimfw`，确认 `/usr/share/zimfw/zimfw.zsh` 可读。

参考：[Core utilities](https://wiki.archlinux.org/title/Core_utilities)、
[Modern Unix](https://github.com/ibraheemdev/modern-unix)、
[Niri 入门](https://niri-wm.github.io/niri/Getting-Started.html)。

### 3. 先检查目标，再应用

只应用所需目标，例如先检查 Git 配置的差异，确认后再应用：

```bash
chezmoi diff --parent-dirs ~/.config/git/config
chezmoi apply --parent-dirs ~/.config/git/config
```

准备好全部模板后再运行 `chezmoi diff`，逐项检查覆盖、删除和外部下载，
确认后运行 `chezmoi apply`。

#### 部署后初始化 Zim

新机首次启动 Zsh 时请保持联网。初始化缓存缺失或过期时，`.zshrc` 会调用系统的
`zimfw init`，安装 `.zimrc` 中声明的缺失模块，再生成缓存。

从用户目录版 Zim 切换到系统包时，若模块齐全，执行一次以下命令重建缓存，再重新打开终端。
若缺少模块，`build` 会失败；请将命令末尾的 `build` 换成 `init`，联网执行。

```bash
zsh -f -c 'ZIM_HOME=${ZDOTDIR:-${HOME}}/.zim; source /usr/share/zimfw/zimfw.zsh build'
```

### 4. 本机检查与验收

- 检查镜像，核对 Wayland 输入法和 Qt 环境变量。
- 首次进入 Niri 前，检查 `/etc/locale.gen`，取消 `en_US.UTF-8 UTF-8` 和
  `zh_CN.UTF-8 UTF-8` 两行的注释，可保留其他 locale。
  运行 `sudo locale-gen` 生成语言环境，用 `locale -a` 核对 `en_US.utf8` 和 `zh_CN.utf8`。
  在 `/etc/locale.conf` 中只设置或更新 `LANG=en_US.UTF-8`。
  重新登录后，运行 `echo "$LANG"` 确认输出为 `en_US.UTF-8`。
- 检查现有网络服务。Waybar 的 `nmtui` 依赖 NetworkManager，选用且无冲突时才启用。
- `.zshenv` 使用 `$HOME` 设置 `PNPM_HOME`，无需手改。
  试运行 `zsh` 正常后再用 `chsh -s "$(command -v zsh)"` 切换，重新登录生效。
- 应用时会自动补齐 Niri 和 Mako 缺失的本机文件。先运行 `niri validate`。
  验证通过后，从本机 TTY 登录并执行 `niri-session`，或在已有登录管理器中选择 Niri。
  无需另装登录管理器。
- 登录桌面后测试终端、中文输入、截图、剪贴板、Waybar 音量及已启用的硬件模块。

#### Waybar 硬件模块

新机 `chezmoi init` 会询问电池 `battery`、背光 `backlight` 和温区 `thermalZone`，
默认分别为 `false`、`false` 和 `-1`（全部关闭）。重复初始化会复用已保存的选项。
旧机没有 `[data.waybar]` 时直接应用仍显示电池、背光和温区 1；有此表时，缺项按关闭处理。

用以下命令核对传感器：

```bash
zsh -f -c 'for f in /sys/class/thermal/thermal_zone*/type(N); do rg -H . "$f"; done'
```

`thermal_zone0` 对应编号 `0`，没有合适的温区就保留 `-1`。
在 `~/.config/chezmoi/chezmoi.toml` 中添加或修改此表，例如启用电池和温区 0：

```toml
[data.waybar]
battery = true
backlight = false
thermalZone = 0
```

只预览并应用 Waybar 配置（确认差异后再运行第二条）：

```bash
chezmoi diff --parent-dirs ~/.config/waybar/config.jsonc
chezmoi apply --parent-dirs ~/.config/waybar/config.jsonc
```

## 日常使用

### SSH 密钥

`~/.ssh/config` 通过 `Include` 引入 `~/.ssh/config.d/*`，可在此目录添加本机 SSH 配置。

仅当 `~/.ssh/id_github` 和 `~/.ssh/id_github.pub` 都不存在时才生成密钥，不要覆盖已有密钥：

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_github -C "your comment"
```

只向 GitHub 添加公钥 `~/.ssh/id_github.pub`。不要上传没有 `.pub` 后缀的私钥 `~/.ssh/id_github`。

### Git 本机配置

`~/.config/git/config` 通过 `Include` 引入 `~/.config/git/config_local`，
可在后者添加本机 Git 配置。

### tmux 会话恢复

`chezmoi apply` 通过 external 直接拉取
[tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect)
到 `~/.config/tmux/plugins/tmux-resurrect/`，距上次刷新满 168 小时后再运行会更新。
只刷新这个插件：`chezmoi apply -R ~/.config/tmux/plugins/tmux-resurrect`。

> 别对 `~/.config/tmux` 跑 `chezmoi add`，否则会把 `plugins/` 下的插件仓库纳入 dotfiles。

重启前按 `C-a C-s` 保存会话、窗口、pane 布局和 cwd，重启后进 tmux 按 `C-a C-r` 恢复。
存档在 `~/.local/share/tmux/resurrect/`，`last` 指向最近一次存档。

不再提供 TPM 管理键（`C-a I`、`C-a U`、`C-a M-u`）。
旧 tmux 服务重载配置后仍可能保留旧键，需启动新服务才能确保不留旧键。

注意：

- 恢复的是布局、cwd 和 pane 的文本快照，不是进程状态；正在跑的编译、REPL 不会接续。
  恢复时会重新执行 `@resurrect-processes` 里的命令（默认列表加上 `ssh`）。

### Niri 与 Mako 本机配置

Niri 和 Mako 分别 include 以下本机配置。若自动补建未生效，可手动补齐缺失的空文件，
保留已有文件和符号链接：

```bash
mkdir -p ~/.config/niri ~/.config/mako
for file in ~/.config/niri/local-config.kdl ~/.config/mako/local.conf; do
    [ -e "$file" ] || [ -L "$file" ] || (set -C; : > "$file")
done
```

### Fcitx5 与 Qt6ct

请在首次运行 Fcitx5 或 Qt6ct 前执行 `chezmoi apply`。chezmoi 仅在以下文件缺失时
初始化对应偏好，保留已有文件和符号链接：

- `.config/fcitx5/profile`：输入法列表
- `.config/fcitx5/conf/rime.conf`：Rime 前端
- `.config/qt6ct/qt6ct.conf`：Qt6ct 外观与字体

### Dolphin 与默认打开方式

- 新初始化的 Qt6ct 配置已选用深色方案。若已有配置，可在 Qt6ct 中手动选择 `darker`。
- `archlinux-xdg-menu` 提供的 `arch-applications.menu` 与 `XDG_MENU_PREFIX=arch-` 配套。
  要为 Dolphin 的“打开方式”菜单重建 KDE 服务缓存，运行：
  ```bash
  XDG_MENU_PREFIX=arch- kbuildsycoca6 --noincremental
  ```
- 仅当 `~/.config/mimeapps.list` 不存在时，才会初始化默认打开方式：
  文件夹使用 Dolphin，JPEG 和 PNG 图片使用 Swayimg。已有文件和符号链接会保留。
  已有配置时，按需单独执行以下命令：
  - 文件夹：`xdg-mime default org.kde.dolphin.desktop inode/directory`
  - JPEG 和 PNG：`xdg-mime default swayimg.desktop image/jpeg image/png`

### QQ 沙箱启动

通过 `linuxqq-nt-bwrap` 的 `/usr/bin/qq` 启动。
`~/Downloads/QQ` 及其所有父目录都不能是符号链接。先检查路径并创建实际目录，
再把 QQ 内的下载目录设为 `~/Downloads/QQ`。要发送的其他文件也先放入该目录。

```bash
mkdir -p "$HOME/Downloads/QQ"
/usr/bin/qq
```

`qq-bwrap-flags.conf` 遮盖启动器默认挂载的下载目录和用户运行目录，再开放 QQ 下载子目录、
当前 Wayland、PulseAudio、PipeWire 和会话 D-Bus 套接字。
保留会话 D-Bus 是为了打开链接和文件夹，这不等于完全隔离。

启动器会执行配置中的 Shell 表达式，只使用可信配置。路径不能含空白；
若 XDG 下载路径含空白，可用 `QQ_DOWNLOAD_DIR="$HOME/Downloads" /usr/bin/qq` 启动。

`linuxqq-wayland-fix-git` 用于修复剪贴板等问题。绕过上述启动器时，沙箱规则不生效。
每次使用修复工具时显式指定入口，以下变量仅对本次命令生效：

```bash
QQ_WAYLAND_FIX_QQ=/usr/bin/qq linuxqq-wayland-fix
```

### Pi 安装与配置

先应用配置，进入已加载 `.zshenv` 的 Zsh，再安装选装清单中的 Node.js 和 pnpm：

```bash
sudo pacman -S --needed nodejs pnpm
pnpm bin -g
```

确认输出的全局可执行文件目录在 `PATH` 中，再安装 [Pi](https://github.com/earendil-works/pi)：

```bash
pnpm add -g --ignore-scripts @earendil-works/pi-coding-agent
```

扩展声明在 `~/.pi/agent/settings.json` 的 `packages` 列表中。启动 Pi 前，
先将本地扩展 [pi-extensions](https://github.com/fish-www/pi-extensions)
另行检出到 `~/develop/src/pi-extensions`。应用配置后重启 Pi 会自动安装远程扩展。

Pi 在首次需要设备身份的认证时生成并保存 `deviceId`。
`dot_pi/agent/modify_settings.json` 合并设置时保留本机 ID，无需在 `[data]` 中填写。
若已有设置文件不是有效的 JSON 对象，或 `deviceId` 不是字符串，
chezmoi 会报错并停止覆盖该文件。
