用 [chezmoi](https://github.com/twpayne/chezmoi) 管理的 [dotfiles](https://wiki.archlinux.org/title/Dotfiles)

fastfetch

```fastfetch
OS: Arch Linux x86_64
Shell: zsh 5.9
WM: niri 25.11 (Wayland)
Font: 0xProto Nerd Font Mono (10pt) [GTK2/3/4]
Cursor: Sweet (24px)
Terminal: tmux 3.6a
```

## 新机安装（Arch Linux）

### 1. 获取配置

从已联网、有 sudo 权限的最小 Arch 开始。用普通用户执行，只迁移配置，不复制个人数据或 `/etc`。

```bash
sudo pacman -Syu --needed git chezmoi git-delta
chezmoi init https://github.com/fish-www/dotfiles.git
```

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
- `external` 表示本地同步库查不到，不等于 AUR。逐项核实来源；若用 paru 安装 AUR 包，
  先审阅 PKGBUILD 和安装脚本。
- 启动 Zsh 前，安装 `external` 组的 `zimfw`，确认 `/usr/share/zimfw/zimfw.zsh` 可读。
  `.zshrc` 不再下载管理器，但首次初始化仍可能联网安装 `.zimrc` 中声明的模块。

仅从用户目录版 Zim 切换到系统包时，执行一次以下命令重建缓存，然后重新打开终端：

```bash
zsh -f -c 'ZIM_HOME=${ZDOTDIR:-${HOME}}/.zim; source /usr/share/zimfw/zimfw.zsh build'
```

参考：[Core utilities](https://wiki.archlinux.org/title/Core_utilities)、
[Modern Unix](https://github.com/ibraheemdev/modern-unix)、
[Niri 入门](https://niri-wm.github.io/niri/Getting-Started.html)。

### 3. 先检查目标，再应用

首次 `chezmoi init` 会询问 Git 姓名、邮箱和 Waybar 硬件选项。
Pi 在首次需要设备身份的认证时生成并保存 `deviceId`。
`dot_pi/agent/modify_settings.json` 保留本机 ID，无需在 `[data]` 中填写。若已有设置文件不是有效的 JSON 对象，
或 `deviceId` 不是字符串，chezmoi 会报错并停止覆盖该文件。只应用所需目标：

```bash
chezmoi diff --parent-dirs ~/.config/git/config
chezmoi apply --parent-dirs ~/.config/git/config
```

准备好全部模板后再运行 `chezmoi diff`，逐项检查覆盖、删除和外部下载，确认后运行 `chezmoi apply`。

### 4. 本机检查与验收

- 检查镜像，核对 Wayland 输入法和 Qt 环境变量。
- 首次进入 Niri 前，检查 `/etc/locale.gen`，取消 `en_US.UTF-8 UTF-8` 和
  `zh_CN.UTF-8 UTF-8` 两行的注释，可保留其他 locale。
  运行 `sudo locale-gen` 生成语言环境，用 `locale -a` 核对 `en_US.utf8` 和 `zh_CN.utf8`。
  在 `/etc/locale.conf` 中只设置或更新 `LANG=en_US.UTF-8`。
  重新登录后，运行 `echo "$LANG"` 确认输出为 `en_US.UTF-8`。
- 检查现有网络服务；只有选用 NetworkManager 且无冲突时才启用它，Waybar 的 `nmtui` 依赖它。
- `.zshenv` 使用 `$HOME` 设置 `PNPM_HOME`，无需手改。
  试运行 `zsh` 正常后再用 `chsh -s "$(command -v zsh)"` 切换，重新登录生效。
- 应用时会自动补齐 Niri 和 Mako 缺失的本机文件。运行 `niri validate`，登录桌面后测试终端、
  中文输入、截图、剪贴板、Waybar 音量及已启用的硬件模块。

#### Waybar 硬件模块

新机 `chezmoi init` 会询问电池 `battery`、背光 `backlight` 和温区 `thermalZone`，
默认分别为 `false`、`false` 和 `-1`（全部关闭）。重复初始化会复用已保存的选项。
旧机没有 `[data.waybar]` 时直接应用仍显示电池、背光和温区 1；有此表时，缺项按关闭处理。

用 `rg -H . /sys/class/thermal/thermal_zone*/type` 核对传感器。`thermal_zone0` 对应编号 `0`，
没有合适的传感器就保留 `-1`。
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

## usage

### chezmoi config

使用了 [chezmoi format tmpl](https://www.chezmoi.io/reference/special-files/chezmoi-format-tmpl/) 来生成 chezmoi 的 [配置文件](https://www.chezmoi.io/reference/configuration-file/#__tabbed_1_3)

在 `chezmoi init` 时会询问一些问题来生成配置文件，之后可以修改 `~/.config/chezmoi/chezmoi.toml` 来调整配置

### ssh

- 在 `~/.ssh/config` 中使用了 `Include` 来包含 `~/.ssh/config.d/*` 中的配置文件，可在此目录中添加本地的 ssh 配置

- 使用 `~/.ssh/id_github` 来存储 GitHub 的 SSH 密钥，可通过 `ssh-keygen` 来生成，并配置到 github 上

  ```bash
  ssh-keygen -t ed25519 -f ~/.ssh/id_github -C "your comment"
  ```

### git

- 配置统一存放在 `~/.config/git/config` 中，使用了 `Include` 来包含 `~/.config/git/config_local` 配置文件，可在此文件中添加本地的 git 配置（为什么 git 的 Include 不支持通配符 :sob:）

### tmux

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

### niri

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

### dolphin

- 新初始化的 Qt6ct 配置已选用深色方案。若已有配置，可在 Qt6ct 中手动选择 `darker`。
- `archlinux-xdg-menu` 提供的 `arch-applications.menu` 与 `XDG_MENU_PREFIX=arch-` 配套。
  要为 Dolphin 的“打开方式”菜单重建 KDE 服务缓存，运行：
  ```bash
  XDG_MENU_PREFIX=arch- kbuildsycoca6 --noincremental
  ```
- 仅当 `~/.config/mimeapps.list` 不存在时，才会初始化默认打开方式：
  文件夹使用 Dolphin，JPEG 和 PNG 图片使用 Swayimg。已有文件和符号链接会保留。
  如已有配置，可手动执行 `xdg-mime default org.kde.dolphin.desktop inode/directory`。

### qq

通过 `linuxqq-nt-bwrap` 的 `/usr/bin/qq` 启动。先创建实际目录（不能是符号链接），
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
可用 `QQ_WAYLAND_FIX_QQ=/usr/bin/qq linuxqq-wayland-fix` 指定入口。
以下命令只切换快捷方式，不会持久化这个环境变量：

```bash
linuxqq-wayland-fix install     # 覆盖原生 QQ 快捷方式
linuxqq-wayland-fix uninstall   # 恢复原样
```

### pi

安装 [pi](https://github.com/earendil-works/pi)

```bash
sudo pacman -S --needed pnpm
pnpm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

扩展声明在 `~/.pi/agent/settings.json` 的 `packages` 列表，`chezmoi apply` 后重启 pi 会自动安装。
本地扩展来自 [pi-extensions](https://github.com/fish-www/pi-extensions)，需另行检出到 `~/develop/src/pi-extensions`。

## other

### Wayland ↔ X11 双向剪贴板同步工具

> 解决 linuxqq 剪贴板与其他程序不同步的问题

使用 [clipsync](https://github.com/123hi123/clipsync)

```bash
paru -S comalot-clipsync-git

systemctl --user enable --now clipsync
```
