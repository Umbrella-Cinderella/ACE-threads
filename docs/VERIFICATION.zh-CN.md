# 验证范围与结果

## 当前版本

终末地模块版本 **0.2.0**。隔离回归共 **37 项**，全部通过。

| 检查 | 结果 | 能证明的范围 |
| --- | --- | --- |
| C ABI、宿主启停服务、真实清单解析器 | 通过 | 当前安装的 ZML 接口兼容性 |
| 线程过滤、已有 / 后加计数、重复开关 | 通过 | 自建 fixture 的计数所有权 |
| 名称与序号导入两种独立 fixture | 通过 | PE 普通导入解析 |
| 18 个类型正确的改写与恢复 | 通过 | fixture 的函数返回值、输出参数与错误码 |
| 宿主回环连接 | 通过 | 目标 IAT 以外的宿主网络调用正常 |
| 清理和本地查询 3 项 | 通过 | 既有 WinHTTP 句柄可以清理 |
| 预存 / 恢复期间外部改写、权限失败回滚 | 通过 | 不覆盖外部所有者，保留待恢复记录 |
| 线程 / 网络独立开关、总开关、设置保存 | 通过 | 真实脚本与 C ABI 的集成路径 |
| 中文目录、实际 WinForms 构造与刷新 | 通过 | 控制器和面板在本机 Windows 环境可用 |
| 当前 ACE 文件的导入元数据 | 通过 | 只读磁盘 PE 元数据包含 18 项规则 |
| 当前 0.2.0 游戏实机验证 | 已记录，见下方摘要 | 不由隔离测试推导成功 |

原始测试日期：2026-12-23T09:12:20.576044+00:00。

## 白银之城 0.3.0

本轮 SPML 隔离回归 36 项全部通过，包括真实代理加载、原管理器清单解析、UTF-16 路径和宿主 cancel 同时恢复两项。运行中使用面板开关，管理器清单保持 runtime_toggle=false。实机状态与完整结果见 [专属适配页](SILVERPALACE.zh-CN.md)。

## 鸣潮 0.1.0

本轮 WUP / WML 隔离检查 39 项通过，包括 47 条 WML 回归断言、纯原生包部署、真实 WUP 代理、独立开关、严格管理器控制解析和总开关联动。部署与实机结果见 [鸣潮适配经验](WUWA.zh-CN.md)，结构化摘要见 [鸣潮验证记录](../evidence/wuwa-validation.json)。

后续用户报告鸣潮 0.1.0 持续游玩后断连，具体原因仍在调查。短时开关和恢复通过不代表持续联机稳定；以鸣潮页面的最新兼容记录为准。

## 既有实机记录

白银之城 0.2.0 通过真实面板按钮测试：开启前 24 条、关闭后 0 条、再开启 24 条，挂起计数均为 1，未知状态 0，选择已保存。

终末地 0.1.0 已记录到 38 条目标线程挂起，计数均为 1、未知状态 0。此版本尚未包含网络改写，不能用其结果证明新版网络功能已生效。

启动器 1.7.4 修复已核对新版官方原件、桥接 health、模块枚举、实际网页入口和 14 份原有模块 / 配置文件。迁移过程经过成功与失败回滚、外部修改拒绝测试。

## 当前实机状态

```json
{
  "version": "0.2.0",
  "verified": true,
  "real_game": true,
  "observed_utc": "2026-12-23T09:31:21.8287613Z",
  "network_evidence": "Fresh in-process IAT pointer reads, individual entries compared with saved originals/replacements",
  "thread_evidence": "Independent OS suspend-count queries with thread identity verification",
  "steps": [
    {
      "action": "before",
      "thread_state": 2,
      "thread_owned": 38,
      "system_suspended": 38,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 38
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 705,
      "preference_saved": true
    },
    {
      "action": "network-off",
      "thread_state": 2,
      "thread_owned": 38,
      "system_suspended": 38,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 38
        }
      ],
      "network_state": 4,
      "network_redirected": 0,
      "network_restored": 18,
      "network_owned": 0,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 705,
      "preference_saved": true
    },
    {
      "action": "network-on",
      "thread_state": 2,
      "thread_owned": 38,
      "system_suspended": 38,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 38
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 705,
      "preference_saved": true
    },
    {
      "action": "thread-off",
      "thread_state": 4,
      "thread_owned": 0,
      "system_suspended": 0,
      "system_running": 36,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 0,
          "threads": 36
        },
        {
          "suspend_count": -2,
          "threads": 2
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1710,
      "preference_saved": true
    },
    {
      "action": "thread-on",
      "thread_state": 2,
      "thread_owned": 41,
      "system_suspended": 41,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 41
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1716,
      "preference_saved": true
    },
    {
      "action": "all-off",
      "thread_state": 4,
      "thread_owned": 0,
      "system_suspended": 0,
      "system_running": 41,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 0,
          "threads": 41
        }
      ],
      "network_state": 4,
      "network_redirected": 0,
      "network_restored": 18,
      "network_owned": 0,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1716,
      "preference_saved": true
    },
    {
      "action": "all-on",
      "thread_state": 2,
      "thread_owned": 41,
      "system_suspended": 41,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 41
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1716,
      "preference_saved": true
    },
    {
      "action": "final",
      "thread_state": 2,
      "thread_owned": 41,
      "system_suspended": 41,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 41
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1716,
      "preference_saved": true
    }
  ],
  "final_enabled": true,
  "performance_benefit_measured": false
}
```

网络状态取自模块在游戏进程内读取实际导入槽并发出的新鲜报告；线程状态另用操作系统挂起计数核对。两种来源应分别说明。

## 性能与兼容性边界

未完成固定场景帧时间 A/B 对照，当前没有卡顿改善结论。白银之城此前曾发生挂起后登录困难，恢复后可进入场景，兼容性应单独评估。

18 个入口改写包括 3 个正常转发的清理 / 本地查询。该数字不能代表全部网络流量，也不覆盖动态解析、延迟导入、其他网络入口、独立服务 / 驱动或已排队的数据。
