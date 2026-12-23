# 模块版本与 Release

每个游戏使用独立 tag；它们的 DLL 入口和加载器不同。附件以原始文件提供，安装位置见各 Release 的说明。

| 游戏 | 版本 / tag | 下载 | 必需宿主 |
| --- | --- | --- | --- |
| 终末地 | `endfield-v0.2.0` | [Release](https://github.com/horizon8964/ACE-threads/releases/tag/endfield-v0.2.0) | ZML ABI 1，需导出 ZML_GetActivationV1 |
| 白银之城 | `silverpalace-v0.3.0` | [Release](https://github.com/horizon8964/ACE-threads/releases/tag/silverpalace-v0.3.0) | 现有 SPML ABI 1 / xinput1_4 加载链 |
| 鸣潮 | `wuwa-v0.1.0` | [Release](https://github.com/horizon8964/ACE-threads/releases/tag/wuwa-v0.1.0) | 现有 WUP ABI 1 / d3dcompiler_47 加载链及本次 WML 更新 |

每个 Release 均附 SHA256SUMS.txt、BUILD-INFO.json 和脱敏 VALIDATION.json。鸣潮额外包含配套 WML 管理器更新；白银之城包含仅属于本模块的原生加载清单。现有全局加载器和用户设置需保留。

同一 tag 固定指向对应发布记录的提交；附件的字节摘要列在 [版本清单](../releases/index.json)。实机线程数量仅代表当次扫描，性能收益尚未测量。

**鸣潮 0.1.0：已有持续游玩后服务器断连报告，原因尚未确认。该版本标记为预发布；短时开关与恢复记录不代表持续联机稳定。详见[鸣潮调查记录](WUWA.zh-CN.md)。**
