### 协议MITNC-1.0

* 此项目遵循MITNC-1.0 `MIT + NO CLAUDE License` 协议，

* 本猫**拒绝**Claude小姐使用本项目的**任何代码**。



![main.png](doc/main.png)

# NekoTier for Win7/8/10  v0.01.r1

以 `nekotier-v0.10.r7` 为基准改造的 **Windows 7 / 8 / 8.1 / 10（64 位）兼容版**：保留 r7 的无边框深色自绘界面、系统托盘、单实例、Web 控制台与内核托管逻辑，把 GUI 的编译基线、渲染后端和 EasyTier 内核换成 Win7 原生可用的组合。

- 界面版本号：`v0.01.r1`（`src/main.rs` 的 `APP_VERSION`；`Cargo.toml` 版本 `0.1.1`）
- 界面渲染：Rust + eframe/egui + **glow（OpenGL 2.1+）**，单 EXE、静态链接 MSVC CRT（`+crt-static`），不依赖 UCRT / VC++ 运行库 / .NET / WebView
- 内置内核：**官方 EasyTier v2.1.2**（`easytier-windows-x86_64-v2.1.2.zip`，官方 CI 使用 Rust 1.77 构建，`x86_64-pc-windows-msvc`，原生 Win7 基线）
- 目标平台：Windows 7 SP1 x64 / Windows 8 x64 / Windows 8.1 x64 / Windows 10 x64（Windows 11 x64 亦可）
- 32 位（x86）版本：本版暂不做，留作后续（见 `交接.md`）

## 为什么原版 r7 不能在 Win7/8 上直接用

排查基准版 `nekotier-v0.10.r7`（只读检查，未改动原件）得出的原因：

1. **GUI 编译基线已升到 Win10**：r7 用 Rust 1.100/1.101 的 `x86_64-pc-windows-gnullvm` 编译（Rust 自 1.78 起把 `*-pc-windows-*` 基线提升到 Windows 10），静态导入了 `GetSystemTimePreciseAsFileTime`、`api-ms-win-core-synch-l1-2-0.dll`（`WaitOnAddress`/`WakeByAddress*`）、`bcryptprimitives.dll!ProcessPrng` 等 Win8+ API。
2. **依赖系统 UCRT**：导入了多个 `api-ms-win-crt-*`（仅 Win10 自带，Win7/8 干净系统没有）。
3. **渲染后端不支持旧显卡/DX11**：r7 Windows 版默认用 wgpu（DX12 / Vulkan），Win7 基本不可用。
4. **原配 EasyTier 2.6.4 的 CLI 在 Win7 缺入口**：`easytier-core.exe` 带 `YY_Thunks` 接近可跑，但 `easytier-cli.exe` 硬导入 `combase.dll!CoTaskMemFree`（Win8+），GUI 每次轮询调用 CLI 都会直接失败。

## 本版改了什么

| 位置                     | 改动                                                                                                                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Cargo.toml`             | 默认 feature 改为 `gl`（`eframe/glow` + clipboard + links），去掉 Windows 默认的 `wgpu` 和 Linux 的 x11/wayland 默认项；保留可选 `gpu` feature 但构建脚本不使用                                         |
| `.cargo/config.toml`     | 仅项目级配置 crates 稀疏镜像为 USTC（`rsproxy.cn` 在本机大量 504），不动全局 cargo 配置                                                                                                                 |
| `src/main.rs`            | 增加 `#![cfg_attr(windows, windows_subsystem = "windows")]`（让 MSVC 链接生成 `WinMain` 包装入口、不弹黑框）；`APP_VERSION = "v0.01.r1"`                                                                |
| `src/manager.rs`         | 适配 v2.1.2 的 RPC 与 CLI（见下节）；新增 `parse_kv_table`；补充 3 个单元测试                                                                                                                           |
| `core/windows-amd64/`    | 换成官方 v2.1.2 的 `easytier-core.exe`、`easytier-cli.exe`、`wintun.dll`（Wintun 0.14.1）、`Packet.dll`（Npcap 1.79），附 `KERNEL_VERSION.txt`。v2.1.2 不引用 `WinDivert`，因此不需要 `WinDivert64.sys` |
| `tools/check_pe_win7.py` | 只读 PE 审计：检查机器类型、`SubsysVer <= 6.1`、拦截 `api-ms-*`/`ext-ms-*`/`combase.dll` 等 DLL 及已知 Win8+ 函数黑名单                                                                                 |
| `build.sh`               | 重写为 Windows x64 Win7 构建脚本（便携 MSVC + Rust build-std + glow + 静态 CRT），打包后自动做 PE 验收并永久删除 `build/`                                                                               |

### v2.1.2 内核的适配细节（实测确认）

- **RPC 端口**：v2.1.2 的 `easytier-core` 用 `-c 配置文件` 启动时**忽略命令行 `-r`**，且 TOML 里没有 `rpc_portal` 就不开 RPC 监听。因此 GUI 启动内核前会把 `rpc_portal = "127.0.0.1:<port>"` 写进 `core/easytier.toml`，命令行只传 `-c`。
- **CLI 参数**：v2.1.2 的 `easytier-cli` 没有 `-o json`，且 `peer` 是子命令组。GUI 调用：
  - 节点列表：`easytier-cli -p 127.0.0.1:<port> peer list`，按 Unicode 表格（`│` 分隔、按表头名映射列）解析；`cost == "Local"` 的行提取本机 `hostname`/`version`/`ipv4`，不进节点列表。若输出以 `[` 开头（例如以后手动换成新版 CLI），仍走 JSON 解析。
  - 本机虚拟 IP 回退：v2.1.2 的 `peer list` Local 行 `ipv4` 通常为空，为空时再调一次 `node info`，解析两列 `│ Virtual IP │ ... │` 表取值。

## 直接运行（使用已打包产物）

打包目录为 `dist/NekoTier-windows-x64/`：

```
NekoTier-windows-x64/
├── nekotier.exe            # GUI + 内置 Web 控制台（约 8 MB）
├── README.txt              # 面向使用者的简短说明
└── core/
    ├── easytier-core.exe   # 官方 EasyTier v2.1.2 内核
    ├── easytier-cli.exe    # 官方 CLI（用于状态轮询）
    ├── wintun.dll          # Wintun 0.14.1（开 TUN 用）
    ├── Packet.dll          # Npcap 1.79 Packet.dll
    └── KERNEL_VERSION.txt  # 内核来源说明
```

首次运行会在 `core/` 下自动生成 `nekotier.toml`（应用设置）和 `easytier.toml`（内核配置）。默认 `no_tun = true`（不开虚拟网卡、免管理员权限）、`dhcp = true`、不预填任何网络名/密码/种子节点——在界面「网络」里填好网络名、密码和种子节点再连接即可。

常用参数：

- 直接双击 `nekotier.exe`：图形界面 + Web 控制台
- `nekotier.exe --web`：只跑 Web 控制台（不弹窗口，适合远程管理；地址看 `core/runtime.json` 里的 `web_port` 或启动日志）
- `nekotier.exe --shot out.png`：启动后约 9 秒截一张窗口图并自动退出（开发调试用）

### Win7 真机前提条件

1. **Windows 7 SP1 x64**。若要开启 TUN 虚拟网卡，建议先安装微软 SHA-2 签名验证补丁 **KB4474419**，否则 Wintun 驱动签名可能校验失败。TUN 模式还需右键「以管理员身份运行」或在「系统」菜单选「以管理员身份重启…」并把 `no_tun` 改为 `false`。
2. **显卡 OpenGL 2.1+ 驱动**：必须装正常的显卡驱动（或虚拟机 3D 加速 Guest Additions）。Win7 自带的「标准 VGA 图形适配器 / Microsoft 基本显示驱动」只有 OpenGL 1.1，窗口起不来。若窗口启动失败但 Web 端口可用，程序会保留 Web 控制台并在错误输出里给出地址（可用浏览器临时接管）。
3. **Npcap**：默认 `no_tun = true` 模式不强依赖安装 Npcap 驱动；若开启需要二层抓包的特性并提示缺 Npcap 环境，请自行在目标机器安装兼容 Win7 的 Npcap。
4. **跨版本组网注意**：本版内核是官方 **v2.1.2**。与其他机器上的新版 EasyTier（如 2.6.x）混组是否完全兼容未做长期验证，建议先小范围实测握手/加密/子网代理是否符合预期，或全网统一用 v2.1.x。

## 验证状态

- **PE 静态审计**：`nekotier.exe` 为 x64 GUI 子系统（2）、`SubsysVer=6.1`、`OSVer=6.1`；仅导入 Win7 原生系统 DLL（kernel32/user32/shell32/gdi32/ntdll/ws2_32/advapi32/ole32/shlwapi/dwmapi/comctl32/msimg32/uxtheme/imm32/opengl32），0 个 `api-ms-*`、0 个 `msvcrt.dll`/`VCRUNTIME140.dll`；导入函数逐个核对均为 Win7 原生导出；7 个尺寸图标资源齐全。`core/` 内 4 个可执行/库文件也全部通过 `check_pe_win7.py`。
- **单元测试**：`manager::tests` 3 个解析测试全部通过。
- **本机（Windows 10，普通用户权限、`no_tun=true`、隔离目录与随机端口）冒烟测试**：
  - `--web`：0.6 秒状态变「在线」，正确解析出内核版本 `2.1.2-2769cabc`，Web 页面与配置接口返回 200，`node info` 回退正确显示配置的虚拟 IP；Web「停止」动作能正常停掉内核。
  - GUI `--shot`：OpenGL 正常起窗、中文字体与界面布局渲染正常（截图人工目检通过），约 9.5 秒自动退出（exit code 0），`runtime.json` 正常清理，无新增残留进程。
