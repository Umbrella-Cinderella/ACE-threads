> 本页记录实施前的只读分析。后续已完成 0.1.0 模块开发与部署，当前验证结果见 [鸣潮模块适配经验](WUWA.zh-CN.md)。

# 鸣潮 ACE 适配分析

结论：当前本机鸣潮具备复用线程扫描和 18 项网络导入改写核心的静态条件，需要单独适配 WUP / WML 加载与控制协议。本轮仅检查本地文件和进程列表，没有挂起线程、改写导入槽或部署模块。

## 静态检查结果

| 项目 | 结果 |
| --- | --- |
| 目标文件 | Client/Binaries/Win64/AntiCheatExpert/ACE-Base64.dll |
| 架构 | AMD64 / PE32+ |
| 文件大小 | 69,736,768 字节 |
| 映像大小 | 72,155,136 字节；运行时仍需以实际加载映像为准 |
| 网络规则 | 18 / 18 均存在：8 项 Winsock、10 项 WinHTTP |
| 导入形式 | Winsock 包含 28 项序号导入；所需原始名称表存在 |
| 导入槽对齐 | 两个相关导入表均满足 8 字节对齐 |
| 本机游戏进程 | 检查时未发现 Client-Win64-Shipping |

ACE 文件 SHA-256：`ce8fd7296fd8416a848bf0d08dfc6ea3c3176333c004cd95bc1172eb9dde32d5`。

18 项分别为 `connect/recv/recvfrom/select/send/sendto/socket/getaddrinfo`，以及 `WinHttpOpen/Connect/OpenRequest/SendRequest/ReceiveResponse/ReadData/QueryHeaders/CloseHandle/SetTimeouts/CheckPlatform`。若后续实现，延续前两个游戏的函数签名和错误码契约，其中后三个清理 / 本地查询 API 正常转发，15 个传输 / 解析函数返回失败。

磁盘导入元数据存在不能证明运行中指针仍是系统原入口；实际启用前必须重新检查全部槽，拒绝覆盖其他组件的改写。静态分析也不能证明线程挂起或网络改写在本游戏中安全、有效或改善卡顿。

## 加载接口

本机已安装 `d3dcompiler_47.dll` / WuWaPoser 加载链，loader.ini 为 enabled=1。代理静态导出包含 `WUP_HostState`、`WUP_PluginCount`、`WUP_QueryPluginStatus` 和 `WUP_CancelPlugin`。

项目中的 C ABI 为 `WUP_PluginV1`，ABI 1，UTF-16 路径，生命周期为 start/status/cancel，加载模块保留到进程退出。布局与白银之城当前 SPML 接口相似，但入口名、ID、宿主和部署路径不同，需要重新构建鸣潮专用 DLL；不能把已有 SPML / ZML 二进制直接作为鸣潮插件安装。

ACE 核心只需 Win32 和进程内元数据，不需要调用 Unreal 对象或改变游戏 Lua。线程按起始地址归属已加载目标映像筛选，恢复只撤销本模块持有的计数，仍需保存句柄和创建时间以防 TID 复用。

## WML 接入差异

| 当前机制 | 适配要求 |
| --- | --- |
| src/Core.cs 对 runtime=wup1 强制要求独立 companion DLL | WUP ABI 本身不要求托管组件，但现有 WML 包解析与部署要求它；需要真实桥接组件，或明确扩展纯原生包支持 |
| src/Wup.cs 同时部署 library 与 companion | 不能仅修改清单来绕过现有部署契约 |
| 管理器向 WuWaPoser/plugins/WML/模块ID/control.json 写入 schema、enabled、request | 原有 ace-threads 的请求文件协议需要适配层，不能假定两套协议一致 |
| status.json 需要 schema、pid、unix、request 和版本 | 必须有新鲜回执，并确认当前请求；不能用“文件已安装”表示功能生效 |
| 当前 Describe 缺少 ACE 专用分支，部分状态沿用 UID 文案 | 需要专用线程 / 网络状态，避免把网络恢复写成 UID 恢复 |
| WML 维护部署摘要与归属收据 | 使用现有所有权校验、备份和失败恢复，不覆盖原加载器或其他模块 |

后续模块可使用独立 ID `ace.threads` 与独立状态目录，并保留线程 / 网络两个开关、保存各自选择和两项全关操作。全关或宿主 cancel 时先尝试恢复网络，再恢复线程；冲突和失败应保留记录继续重试。

## 尚未验证

当前没有鸣潮运行进程，因此线程数量、线程归属、查询权限、现有挂起计数、实际导入指针、修改 / 恢复结果和场景稳定性均未实测。本轮没有创建或安装鸣潮 ACE mod。

前两个游戏已通过的隔离 / 实机结果不能写成鸣潮通过。后续实现需要重新覆盖 WUP 生命周期、WML 清单 / 控制协议、独立开关、页面权限恢复、外部指针冲突和真实场景恢复。帧时间改善需要另做同场景 A/B 对照。

18 个普通导入入口也不覆盖动态解析、延迟导入、其他网络 API、独立服务 / 驱动及已排队的数据，不能据此推断全部通信或上报已停止。

本轮元数据由 `inspect.py` 只读解析，保存为 `inspection.json`。检查不加载目标 ACE DLL，游戏文件没有改动。
