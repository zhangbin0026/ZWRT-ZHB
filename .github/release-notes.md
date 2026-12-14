# ZWRT G7615AV5 sysupgrade 更新说明

目标设备：中兴 G7615AV5（zte / zx279133 / aarch64_cortex-a53）

## 本版新增（相对上一版固件 78e5fc46）

1. **光猫 PON 上行统计修正（#231）**
   XG-PON/XGS-PON 的 UGEM OMCC 收发计数改从 0x5a480 监控槽读取。旧版把 0x5a2c8 当成 32 位计数，PPPoE 有流量时会跳成 4.29e9；现在首次 OMCI（O4/O5）即绑定 slot 0，LuCI 里的 PON 状态和流量不再虚派。

2. **EasyMesh 配对节点跨升级保留（zte-meshd 3.0.0-r4）**
   sysupgrade 保留 br-lan MAC 与 TP-Link 配对 token，刷机后不用重新配对子节点；离线/重连中的节点也会留在拓扑图里不再隐藏。

3. **LuCI 25.12 响应速度优化**
   uHTTPd 开启进程内 ucode 持续分派、luci-static 加缓存头、主题去掉阻塞式 jQuery；zte-pon / zte-iptv / lumen / flowproxy / zte-sqm 的 RPC 改为原生 ucode 实现，不再每个请求 fork 一堆进程；zte-audit 菜单从「网络」挪到「服务」。

4. **TP-Link EasyMesh 双频分离 SSID 修复（3.0.0-r2）**
   修掉了 EasyMesh 子节点忽略独立 2.4G/5G SSID、一直卡在双频合一的回归。

## 升级前必看

- **PON 光口主开关默认关闭**。全新刷机或配置重置后，需在 LuCI → PON 里打开「PON Optical Master Switch」并保存应用，否则光口激光不发光、上不了网；保留配置升级会沿用原有 enabled 设置。
- 刷机路径：系统 → 备份/刷写固件 → 上传本包（不要勾选「保留配置失败则强制」以外的选项）。
- 升级后若光口起不来，先确认上面那个 PON 主开关，再重启一次。
