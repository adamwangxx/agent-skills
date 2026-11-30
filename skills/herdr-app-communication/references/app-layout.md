# Herdr App 布局操作

一个 Space 可以放多个 Tab，一个 Tab 可以把多个 Pane 并排或上下摆放。独立桌面窗口是操作系统里的另一扇 Herdr 窗口。终端可以在 pane 中显示，也可以由 `hc` 在后台运行。按用户要的层级创建，一次返回实际 ID 和位置。

## 找到目标和本机支持的命令

```sh
herdr-app --version
herdr-app commands
herdr-app status
herdr-app ls
```

`commands` 无须连接打开的窗口。`status` 显示当前窗口、焦点和界面错误，`ls` 给出 `spaces[].id`、该 Space 下的 `tabs[].id`、以及每个 `terminals[]` 的 `pane` 和 `terminal`。`herdr-app do` 的 `--space`、`--id` 和 `--pane` 使用对应的布局 ID。发消息用 `terminal` 的值，或目标 agent 提供的 `HC_TERMINAL_ID`。远端地址以实际返回的 `machine/…` 为准。

`herdr-app do` 接受 `--key value` 或单个 JSON 对象，`--argv` 的值是 JSON 数组。下面的 `project_dir`、`space_id`、`tab_id`、`pane_id` 和 `terminal_id` 都要换成已确认的路径或 ID。如果 App 控制 socket 报权限错误，按当前会话的权限流程申请执行具体命令。改变布局前使用显式目标，并在操作结束后重新读取 `herdr-app ls` 核对位置。

## 创建 Space

Space 适合一个项目、一个独立工作目录，或一台远端机器上的工作。`space.new` 同时创建第一个 Tab 和终端。下面命令创建一个名为 `Payments` 的 Space 和一个名为 `Lead` 的 Tab。

```sh
herdr-app do space.new --name Payments --folder "$project_dir" --tab Lead --focus false
```

`--focus false` 在已有窗口布局时保留当前显示的 Space 和 Tab。用户想直接切过去时用 `herdr-app do space.select --id "$space_id"`。创建结果包含 `space`、`tab` 和 `terminal`，初始 pane ID 从 `herdr-app ls` 取。远端 Space 用 `--machine <机器名>`，机器名来自 `hc machine ls`，`--folder` 填那台机器上的路径。CLI 省略 `--machine` 时默认本机。

## 在现有 Space 创建 Tab

```sh
herdr-app do tab.new --space "$space_id" --name Review --folder "$project_dir" --focus false
```

新 Tab 自带一个终端，返回 `space`、`tab` 和 `terminal`。如果要一起启动 agent，在 `space.new` 或 `tab.new` 加上 `--argv`。用 App 支持的启动程序时，可以用 `--task` 传第一条任务。例如在新 Tab 启动 Claude Code 并给出只读任务：

```sh
herdr-app do tab.new --space "$space_id" --name Review --folder "$project_dir" \
  --focus false --argv '["claude"]' --task '只读审查当前 Git diff'
```

通过 WeCode 等包装命令启动时，可以先运行 agent，等 `hc get` 显示它已就绪后再 `hc send`。创建返回表示终端已创建。另用 `hc get "$terminal_id"` 核对进程和状态，用 `hc read "$terminal_id"` 检查启动错误、登录或信任提示。需要显示这个 Tab 时，先选所属 Space，再用 `herdr-app do tab.select --id "$tab_id"`。

## 在指定 Pane 旁边分屏

```sh
herdr-app do pane.split --pane "$pane_id" --direction right
```

`right` 是左右并排，`down` 是上下排列。`pane.split` 返回新 `pane` 和 `terminal`。分屏跟随目标 pane 的工作目录，还可以用 `--argv` 在新 pane 里启动程序。如果要指定另一个目录，先切到目标 Space 和 Tab，再用 `herdr-app do pane.focus --pane "$pane_id"` 选中目标并检查 `status`，然后运行下面命令。`terminal.open` 的 `--place` 可用 `tab`、`right` 或 `down`。

```sh
herdr-app do terminal.open --place down --folder "$project_dir" --name Tests
```

已经在后台运行的 agent 可以用 `terminal.peek` 临时预览，或用 `terminal.keep` 放进当前布局。`terminal.keep` 的 `--place right` / `down` 使用窗口当前焦点，先核对要放入的 Space 和 Pane。

```sh
herdr-app do terminal.peek --terminal "$terminal_id"
herdr-app do terminal.keep --terminal "$terminal_id" --place tab
```

## 打开独立桌面窗口

Herdr App 0.1.18 对每个 `HERDR_APP_HOME` 路径只维护一个主窗口。运行 `herdr-app` 会打开该路径对应的窗口，已有窗口时会把它带到前面。同版的命令列表只有 `window.close`、`window.minimize` 和 `window.maximize` 三个 `window.*` 操作。要开第二扇主窗口，从普通系统终端给它一个不同的 App 配置目录。下面是双方共用现有 Core 的例子。

```sh
HERDR_APP_HOME="$HOME/.config/herdr-app-second" herdr-app
```

在另一条命令或另一个 shell 中，用相同的 `HERDR_APP_HOME` 控制第二扇窗口：

```sh
HERDR_APP_HOME="$HOME/.config/herdr-app-second" herdr-app status
HERDR_APP_HOME="$HOME/.config/herdr-app-second" herdr-app ls
```

这个目录区分窗口的设置、布局和焦点。两扇窗口连到同一个 Core 时，它们共用 Space、Tab、Pane 和正在运行的终端。保留现有的 Core 连接环境即可共用。如果要隔离测试，再单独用一个 `HC_SESSION` 和临时 XDG 目录。要在 App 内临时看某个终端时，使用上面的 `terminal.peek`。

## 核对结果与关闭

- `herdr-app ls` 用来核对 Space、Tab、Pane 的位置。`hc get` 和 `hc read` 用来核对终端里的 agent 工作目录、就绪状态或错误。命令超时后先查询是否已经创建，再决定是否重试。
- 关闭桌面窗口后，Core 里的终端继续运行。`pane.close`、`tab.close` 和 `space.close` 会结束其中的终端，可能连带结束依赖它们的子 agent。获得相应授权后，使用明确 ID 关闭目标。
- App 新版本的参数以 `herdr-app commands` 为准。也可查看本机 `herdr-app --skill`，以及 [Herdr App 0.1.18 官方命令参考](https://github.com/herdrdev/herdr-app/blob/v0.1.18/docs/commands.md)。
