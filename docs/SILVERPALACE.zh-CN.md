# 白银之城 0.3.0 网络开关适配经验

本轮把已在终末地 0.2.0 验证的网络核心适配到白银之城现有 SPML 模块，保留原插件 ID 和 DLL 文件名。核心方法、失败回滚与跨项目记录见 GitHub `horizon8964/ACE-threads` 的完整开发经验。

## 接口差异

| 项目 | 白银之城 SPML | 终末地 ZML |
| --- | --- | --- |
| 入口 | SPML_PluginV1 | ZML_PluginV1 |
| 宿主路径 | UTF-16 wchar_t | UTF-8 char |
| 生命周期 | start / status / cancel | start + 可选启停查询服务 |
| 管理器运行中切换 | 当前保持 runtime_toggle=false | runtime_toggle=true |
| 本模块实时开关 | 独立面板 / 控制脚本 | 独立面板 / 控制脚本，并服从 ZML 总开关 |

不能把终末地的宿主结构直接传给 SPML，也不能凭空假定 SPML 提供 ZML_GetActivationV1。适配只保留当前宿主实际公开的接口。SPML cancel 同时请求恢复网络和线程，仍保留加载器的进程生命周期约定，不热卸载 DLL。

另增 `AceThreads_GetControlV1` 和 `AceThreads_GetNetworkV1` 两个 C ABI，分别控制线程和网络。既有 SPML_PluginV1 的结构布局不变。

## 导入覆盖

读取白银之城当前 ACE 文件的 PE 元数据，确认同样包含全部 18 项规则，Winsock 多数按序号导入。复用核心按实际映像解析，不复制终末地地址或 RVA。

18 个入口中 15 个返回符合真实签名的失败；三个 WinHTTP 清理 / 本地查询继续转发正常 API。仅修改 ACE 的普通导入表，动态解析和其他网络路径不在覆盖范围。

独立开关保存不同配置键：`enabled` 与 `network_enabled`。首次网络默认开启；已有线程偏好保持不变。两项全关或宿主取消时先尝试恢复网络，再恢复线程；存在外部入口冲突时保留记录重试，不能强制覆盖对方。

## 控制器与安装

沿用白银之城专用的状态目录解析：已安装的 SilverPalaceMods/diagnostics 或管理器 settings.json。禁止使用终末地 LocalAppData 的默认目录。新报告增加 `game=silverpalace`，控制脚本拒绝操作其他游戏的报告，同时兼容旧版不带 game 的记录。

PowerShell 脚本采用 UTF-8 BOM；报告检查进程身份与 5 秒新鲜度。线程仍使用外部系统计数检查，网络显示进程内读取的实际 IAT 指针结果。

部署同时更新管理器模块库、原生清单、游戏目录内本模块和目录收据。只修改本模块条目，保留其他模块、用户设置和已保存偏好；备份旧文件并验证摘要。游戏运行时拒绝替换原生 DLL。不制作 ZIP。

## 验证边界

独立 fixture 分别覆盖名称和序号导入，验证 18 个真实函数签名、错误码、清理操作、宿主回环通信、外部改写冲突、权限失败回滚和多次恢复。

SPML 专用测试还要验证 UTF-16 宿主路径、真实 SPML 代理加载、原管理器清单解析、宿主 cancel 同时恢复两项、真实脚本的单项和总开关、实际 WinForms 标签刷新。终末地通过的测试不能直接写成白银之城通过。

旧版白银之城已实测 24 → 0 → 24，曾有启动 / 登录兼容问题，恢复线程后可继续登录。当前 0.3.0 的新增网络功能需要分别记录隔离结果和实机结果。在完成相同场景的帧时间对照以前，不据线程数或调用数声称卡顿改善。

# 白银之城 0.3.0 实机网络与线程验证

在用户确认已进入固定场景后，于真实游戏进程中验证。未运行 Brass；加载的模块报告为 `game=silverpalace`、版本 0.3.0、协议 3。

| 操作 | 实际挂起线程 | 改写入口 | 原入口 | 冲突 / 待恢复保护 |
| --- | ---: | ---: | ---: | --- |
| 初始状态 | 24 | 18 | 0 | 0 / 0 |
| 单独关闭网络改写 | 24 | 0 | 18 | 0 / 0 |
| 重新开启网络改写 | 24 | 18 | 0 | 0 / 0 |
| 单独关闭线程挂起 | 0 | 18 | 0 | 0 / 0 |
| 重新开启线程挂起 | 23 | 18 | 0 | 0 / 0 |
| 两项全关 | 0 | 0 | 18 | 0 / 0 |
| 两项全开 | 23 | 18 | 0 | 0 / 0 |
| 最终复核 | 23 | 18 | 0 | 0 / 0 |

线程关闭后有一条已记录线程退出，23 条仍存活并运行。重新开启时按实际模块范围重新扫描，持有 23 条，挂起计数均为 1、未知状态 0。线程数变化不能视为恢复失败，也不应把已退出状态混入不可读状态。

网络检查逐槽比较当前指针与保存的原入口 / 替换入口，18 项均符合预期；没有不可读槽或待恢复页面权限。该证据来自游戏进程内的实时报告。线程另由外部只读系统查询核验，并验证进程和线程身份。

线程恢复且网络保持改写时，拒绝函数累计调用由 0 增至 2994，证明相关替换函数在真实进程中被调用；该数字不是独立连接数或全部流量统计。三个清理 / 本地查询转发函数不计入拒绝次数。

最终线程和网络两项均开启，选择保存成功。独立切换未改变另一项的预期状态。此轮证明开关、指针恢复及线程计数行为；没有进行帧时间 A/B 对照，不能据此断言卡顿改善或全部网络路径均受控制。

结构化脱敏结果保存在 `build/live-network-validation.json`，包含日期、每步计数与检测方法。详细原始本地快照保存在本项目 evidence 下，不随经验材料上传进程地址或用户配置。

## 本轮验证记录

隔离检查共 36 项全部通过。

```json
{
  "version": "0.3.0",
  "verified": true,
  "real_game": true,
  "observed_utc": "2026-12-23T09:41:13.5173179Z",
  "network_evidence": "Fresh in-process IAT pointer reads, individual entries compared with saved originals/replacements",
  "thread_evidence": "Independent OS suspend-count queries with thread identity verification",
  "steps": [
    {
      "action": "before",
      "thread_state": 2,
      "thread_owned": 24,
      "system_suspended": 24,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 24
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 0,
      "preference_saved": true
    },
    {
      "action": "network-off",
      "thread_state": 2,
      "thread_owned": 24,
      "system_suspended": 24,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 24
        }
      ],
      "network_state": 4,
      "network_redirected": 0,
      "network_restored": 18,
      "network_owned": 0,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 0,
      "preference_saved": true
    },
    {
      "action": "network-on",
      "thread_state": 2,
      "thread_owned": 24,
      "system_suspended": 24,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 24
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 0,
      "preference_saved": true
    },
    {
      "action": "thread-off",
      "thread_state": 4,
      "thread_owned": 0,
      "system_suspended": 0,
      "system_running": 23,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 0,
          "threads": 23
        },
        {
          "suspend_count": -2,
          "threads": 1
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1001,
      "preference_saved": true
    },
    {
      "action": "thread-on",
      "thread_state": 2,
      "thread_owned": 23,
      "system_suspended": 23,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 23
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 2994,
      "preference_saved": true
    },
    {
      "action": "all-off",
      "thread_state": 4,
      "thread_owned": 0,
      "system_suspended": 0,
      "system_running": 23,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 0,
          "threads": 23
        }
      ],
      "network_state": 4,
      "network_redirected": 0,
      "network_restored": 18,
      "network_owned": 0,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 2994,
      "preference_saved": true
    },
    {
      "action": "all-on",
      "thread_state": 2,
      "thread_owned": 23,
      "system_suspended": 23,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 23
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 2994,
      "preference_saved": true
    },
    {
      "action": "final",
      "thread_state": 2,
      "thread_owned": 23,
      "system_suspended": 23,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 23
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 2994,
      "preference_saved": true
    }
  ],
  "final_enabled": true,
  "performance_benefit_measured": false
}
```
