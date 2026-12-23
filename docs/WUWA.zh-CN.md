# 鸣潮 WUP / WML ACE 模块适配经验

鸣潮版本 0.1.0 复用已在终末地和白银之城验证的线程 / 网络核心，使用鸣潮独立入口、ID、状态目录和 WML 控制协议。

## 纯原生包支持

WUP ABI 的 start/status/cancel 不要求托管组件，ACE 功能也不需要游戏 Mono 或 Unreal 对象。此次将 WML 的 companion 改为可选，部署仅复制实际声明的库；显式声明的 companion 仍检查独立文件名、存在性和归属，原有双 DLL 模组行为保留。

管理器增加 ACE 专用状态分支、版本检查和控制面板入口。沿用 WML 原子写入、哈希归属、备份和错误恢复。管理器与原生模块分别构建和验证，再部署本模块和更新后的管理器，不替换已有 d3dcompiler_47 / WUP 加载器。

## 总开关与独立选择

原生模块读取 `WuWaPoser/plugins/WML/ace.threads/control.json` 的 schema=1、enabled、request。严格限制大小和字段，拒绝重复字段、错误类型、未知字段和尾随内容；兼容 UTF-8 BOM 与不同字段顺序。

首次有效 enabled=true 保留两项已保存选择。之后新的管理器 request 作为总开关命令，关闭恢复两项，开启重启两项。同一 request 不持续覆盖面板的独立选择。两项保存键为 enabled 与 network_enabled。

缺失或无效管理器控制文件使两项恢复，并报告错误；不会清除用户的单项偏好。控制文件恢复有效后再按选择应用。面板和直接 native C ABI 都不能越过总开关；Wanted 统一包含 managerActive 条件。

## 回执与检测

详细回执保留原有协议 3，并标记 game=wuwa；WML status.json 另提供 schema、PID、unix、session、request、version 和可读 message。请求已发出、配置已保存和实际恢复分开记录。面板使用新鲜度和进程创建时间防止旧记录冒充当前状态。

线程在外部使用只读系统挂起计数核对；网络从游戏进程内逐槽读取当前指针。必须同时记录 owned、redirected/restored、冲突、不可读和待恢复页面权限。恢复失败保留记录重试，不能强制覆盖其他组件的指针。

## 网络规则与范围

当前鸣潮 ACE 的静态导入包含全部 18 项规则，Winsock 同样使用序号导入。运行时仍预检实际加载映像和当前槽；静态存在不能证明运行时未被改写。15 个函数按真实签名拒绝调用，3 个清理 / 本地查询继续正常转发。

核心修改范围仅为 ACE 自身普通导入表；不据此声称全部通信或上报停止。当前系统中的其他网络 API、动态解析、延迟导入、服务 / 驱动及已排队数据不在覆盖范围。

## 验证路径

先运行 WML 原有回归和新增纯原生包断言，覆盖不声明 companion、继续部署已有 companion、错误 companion 拒绝、更新归属和失败恢复。

原生测试覆盖 UTF-16 路径、独立线程 / 网络开关、计数所有权、名称 / 序号导入、18 个函数契约、宿主回环隔离、清理函数、外部改写冲突、页面权限失败回滚，以及严格管理器 schema 和总开关联动。

完整集成在隔离目录使用真实 WML 部署与控制、真实 WUP 代理和 fixture 工作线程。测试宿主命名为游戏进程名只为验证管理器的进程检查，不运行真实游戏或加载真实 ACE。实际游戏验证另行记录，不能由此推导成功。

本轮验证和开发经验随后上传到公开的 ACE-threads 仓库。进程地址、会话认证信息、用户设置和专有游戏二进制不进入经验材料。

# 鸣潮 0.1.0 实机线程与网络验证

用户确认重新启动鸣潮并进入固定场景后，核对加载报告为 game=wuwa、版本 0.1.0、协议 3。未运行 Brass。

| 操作 | 实际挂起线程 | 改写入口 | 原入口 | 冲突 / 待恢复保护 |
| --- | ---: | ---: | ---: | --- |
| 初始状态 | 34 | 18 | 0 | 0 / 0 |
| 单独关闭网络改写 | 34 | 0 | 18 | 0 / 0 |
| 重新开启网络改写 | 34 | 18 | 0 | 0 / 0 |
| 单独关闭线程挂起 | 0 | 18 | 0 | 0 / 0 |
| 重新开启线程挂起 | 33 | 18 | 0 | 0 / 0 |
| 两项全关 | 0 | 0 | 18 | 0 / 0 |
| 两项全开 | 33 | 18 | 0 | 0 / 0 |
| WML 总开关关闭 | 0 | 0 | 18 | 0 / 0 |
| WML 总开关开启 | 33 | 18 | 0 | 0 / 0 |
| 最终复核 | 33 | 18 | 0 | 0 / 0 |

线程实际计数由外部只读系统查询核对，并验证进程 / 线程创建时间。初始 34 条均为计数 1；恢复后两条已记录线程退出，32 条存活并运行；后续重新扫描纳入新线程，最终为 33 条、计数均为 1，未知状态 0。线程数变化不能单独视为恢复失败。

18 个网络槽由游戏进程内实时读取，逐项比较当前指针与保存的原入口 / 替换入口。开启后 18 项指向替换入口，关闭后 18 项均回到原入口；没有不可读槽、冲突或未恢复页面权限。

WML 总开关使用已安装管理器的 Store.SetEnabled 实际部署 / 控制路径，等待新 request 对应的回执。总开关关闭时面板 all-on 被拒绝，原生状态保持恢复；重新启用后恢复两项功能。manager-on 后偏好保存成功。未用直接编辑 JSON 代替管理器路径。

本次拒绝函数累计调用由 3 增至 1022，证明替换函数在真实进程中被调用；这不是独立连接数或全部流量统计。三个清理 / 本地查询 API 仍正常转发。

本轮前置隔离验证共 39 项通过，其中 WML 原有及新增纯原生包回归含 47 条断言。完整加载链使用真实 WML、真实 WUP 代理及隔离 fixture 进行测试；该结果与本页实机结果分别记录。

最终两项保持开启，实际线程挂起 33 条、网络改写 18 项，选择保存成功。本轮未做固定场景帧时间 A/B 对照，不能据此声称卡顿改善，也不能声称全部网络路径被阻断。

脱敏结构化结果为 build/live-network-validation.json；详细原始本地快照位于项目 evidence，不上传进程地址或用户配置。

# 0.1.0 持续游玩后断连调查

用户随后报告：正常游玩一段时间后突然出现“连接已断开”，并非点击活动入口立即触发。截图时距该次游戏进程启动约 30 分钟；单次事件不能证明存在固定的 30 分钟阈值。

## 已确认的事实

- 断连后读取的模块状态为线程挂起 33 条、网络改写 18 项，累计拒绝调用 1026 次。
- 初步恢复时，实际挂起数降为 0，18 项全部回到保存的原入口；没有冲突、不可读状态或待恢复页面权限。
- 用户随后要求继续保持开启并查原因，现已重新开启；重新扫描为 40 条线程，计数均为 1，18 个网络入口已改写。
- 重新核对的 18 个 RVA 均匹配本机 ACE 文件的对应导入项；40 条记录的线程起始地址均位于该 ACE 映像范围，查询 / 挂起失败计数均为 0。
- 在复核的 18:25 至 18:32:30 Windows System 网络相关事件和 NetworkProfile 事件中没有找到匹配事件。这不排除远端、路由或短暂网络问题。
- 当前没有取得可读的服务器断连原因码；客户端日志文件也没有提供本轮可直接读取的原因文本。

## 原因判断与限制

目前更可疑的是停止 ACE 必需的执行或通信，使后续在线 / 会话校验无法持续完成。按起始模块归属挂起全部匹配线程，并没有判定这些线程是否无用；只改写 ACE 的 IAT 也不意味着不会间接影响游戏会话。

该判断属于假设，尚未确认具体是线程挂起、网络改写、两者共同作用，还是其他原因。没有服务器原因码或单项对照数据，不能宣布根因已经定位，更不能据此添加伪造心跳等处理。

此前 39 项本地检查及实机开关验证证明的是接口、所有权和恢复行为；没有覆盖持续联机稳定性。旧的“实机验证通过”必须按这个范围理解，不能作为长期在线兼容结论。

按用户要求，当前不继续切换功能，保留开启状态并进行只读调查。没有以新的二进制替换已发布文件；0.1.0 需明确标记此已知兼容问题。原始日志和截图含用户信息，保留本地；公开材料只包含脱敏结果。

## 本轮验证摘要

隔离检查共 39 项通过。

```json
{
  "version": "0.1.0",
  "verified": true,
  "real_game": true,
  "observed_utc": "2026-12-23T10:02:03.0600648Z",
  "network_evidence": "Fresh in-process IAT pointer reads, individual entries compared with saved originals/replacements",
  "thread_evidence": "Independent OS suspend-count queries with thread identity verification",
  "steps": [
    {
      "action": "before",
      "thread_state": 2,
      "thread_owned": 34,
      "system_suspended": 34,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 34
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 3,
      "preference_saved": true
    },
    {
      "action": "network-off",
      "thread_state": 2,
      "thread_owned": 34,
      "system_suspended": 34,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 34
        }
      ],
      "network_state": 4,
      "network_redirected": 0,
      "network_restored": 18,
      "network_owned": 0,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 3,
      "preference_saved": true
    },
    {
      "action": "network-on",
      "thread_state": 2,
      "thread_owned": 34,
      "system_suspended": 34,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 34
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 3,
      "preference_saved": true
    },
    {
      "action": "thread-off",
      "thread_state": 4,
      "thread_owned": 0,
      "system_suspended": 0,
      "system_running": 32,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 0,
          "threads": 32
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
      "blocked_calls": 3,
      "preference_saved": true
    },
    {
      "action": "thread-on",
      "thread_state": 2,
      "thread_owned": 33,
      "system_suspended": 33,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 33
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1022,
      "preference_saved": true
    },
    {
      "action": "all-off",
      "thread_state": 4,
      "thread_owned": 0,
      "system_suspended": 0,
      "system_running": 33,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 0,
          "threads": 33
        }
      ],
      "network_state": 4,
      "network_redirected": 0,
      "network_restored": 18,
      "network_owned": 0,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1022,
      "preference_saved": true
    },
    {
      "action": "all-on",
      "thread_state": 2,
      "thread_owned": 33,
      "system_suspended": 33,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 33
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1022,
      "preference_saved": true
    },
    {
      "action": "manager-off",
      "thread_state": 4,
      "thread_owned": 0,
      "system_suspended": 0,
      "system_running": 33,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 0,
          "threads": 33
        }
      ],
      "network_state": 4,
      "network_redirected": 0,
      "network_restored": 18,
      "network_owned": 0,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1022,
      "preference_saved": true
    },
    {
      "action": "manager-on",
      "thread_state": 2,
      "thread_owned": 33,
      "system_suspended": 33,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 33
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1022,
      "preference_saved": true
    },
    {
      "action": "final",
      "thread_state": 2,
      "thread_owned": 33,
      "system_suspended": 33,
      "system_running": 0,
      "system_unknown": 0,
      "counts": [
        {
          "suspend_count": 1,
          "threads": 33
        }
      ],
      "network_state": 2,
      "network_redirected": 18,
      "network_restored": 0,
      "network_owned": 18,
      "network_conflicts": 0,
      "network_unreadable": 0,
      "dirty_protections": 0,
      "blocked_calls": 1022,
      "preference_saved": true
    }
  ],
  "manager_evidence": "Real WML Store.SetEnabled requests, matching manager request acknowledgements and panel disable enforcement",
  "final_enabled": true,
  "performance_benefit_measured": false
}
```
