# ZWRT G7615AV5 sysupgrade 更新说明

目标设备：中兴 G7615AV5（zte / zx279133 / aarch64_cortex-a53）
上游基线：fxfall/ZWRT next @ 15f21c4a（2026-12-16）

## 本版新增（相对上一版固件 acfe6cb1，共跟进 45 个提交）

1. **PON SerDes 与 CPUFreq 并发死锁修复（55416e43，#266）**
   把 CPU PLL / A53 倍频切换与 PON SerDes 重配串行化，并给 TOPCRM 的 RMW 加锁。以前在 XG-PON→10G-EPON 切模式时若 CPU 正在调频，会 SoC 硬死并触发看门狗复位，不插光纤也可能触发；本机型直接受益。

2. **无消费者的组播 GEM 流挂起（d1567b57，#263）**
   IPTV 组播不再无差别抛给 CPU（以前不看 IPTV 也会因 OLT 广播组播流而跑满一个核）。新增 `pon.main.mcast_gem`（auto / on / off），LuCI 流表会标示 Held。

3. **EasyMesh 组网增强（15f21c4a）**
   zte-meshd 与 luci-app-zte-mesh 新增完整信道/带宽控制、子节点固件升级、紧凑弹窗；作为 FTTR/EasyMesh 主网关直接受益。

4. **LuCI 并发稳定性与主题修复**
   固定 luci 到 93e69195c9，修 uhttpd-mod-ucode 并发 ubus 死锁（#258）；luci-theme-design 首次访问侧边栏菜单重复渲染修复（#257）。

5. **内核升至 7.3.9**

> 本次上游同时修的 GN28L97 冷启动校准（d428ef81）只针对 G7715V5 的 ZX279133 + GN28L97 单 BoB，G7615AV5 是 GN28L95 + GN25L95 双 BOS，不受影响。本版未包含任何 G7615AV5 专属 DTS / profile 变更。

## 升级前必看

- **PON 光口主开关默认关闭**。全新刷机或配置重置后，需在 LuCI → PON 里打开「PON Optical Master Switch」并保存应用，否则光口激光不发光、上不了网；保留配置升级会沿用原有 enabled 设置。
- 刷机路径：系统 → 备份/刷写固件 → 上传本包。
- 升级后若光口起不来，先确认上面那个 PON 主开关，再重启一次。
