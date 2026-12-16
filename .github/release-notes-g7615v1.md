# ZWRT G7615 V1（ZXHN G7615 CU/CT）固件说明

目标设备：中兴 ZXHN G7615 V1（ZX279132，四核 A53，512 MiB DDR）
Target Profile：`zte_g7615`（subtarget `zx279133`，arch aarch64_cortex-a53）
上游基线：fxfall/ZWRT next @ 15f21c4a（2026-12-16）

## 本包包含两个产物

| 产物 | 用途 |
| --- | --- |
| `*-zte_g7615-initramfs.itb` | **内存固件**（RAM 引导）。TTL + TFTP 直接启动，不写闪存，用于验证与救机 |
| `*-zte_g7615-squashfs-sysupgrade.bin` | 持久化 sysupgrade 包（Syzygy `prod-single-104` 双 UBI：12 MiB FIT `kernel` + 104 MiB `rootfs` UBI + 125 MiB `rootfs_data`） |

## 本版新增（相对上一版固件 e020f876，共跟进 28 个提交）

1. **以太网 WAN DHCP 与端口角色修复（ce48c367）**：ZX279132 上以太网 WAN 拿不到 DHCP 地址、端口角色不同步、PPU 槽位映射错误，均按 OEM 电信版（CT）`g7615-ct np.ko` 的 0x313d0 / 0xae744 处逻辑校正，电信版机器直接受益。
2. **PON SerDes 与 CPUFreq 并发死锁修复（55416e43，#266）**：把 CPU PLL / A53 倍频切换与 PON SerDes 重配串行化，并给 TOPCRM 的 RMW 加锁。以前切模式（XG-PON→10G-EPON）且 CPU 正在调频时会 SoC 硬死、看门狗复位，不插光纤也可能触发。
3. **ZX279132 PVT 温度传感器 probe 超时修复（ad1a991a）**：温度读取不再在启动阶段超时，LuCI 温度显示正常。
4. **无消费者的组播 GEM 流挂起（d1567b57，#263）**：IPTV 组播帧不再无差别抛给 CPU，不看 IPTV 的机器少跑一个核；新增 `pon.main.mcast_gem`，LuCI 流表会标示 Held。
5. **zte-meshd / luci-app-zte-mesh 增强（15f21c4a）**：完整信道与带宽控制、子节点固件升级、紧凑弹窗。
6. **其他通用修复**：内核升至 7.3.9；LuCI 固定到 93e69195c9，修 uhttpd-mod-ucode 并发 ubus 死锁（#258）；luci-theme-design 首次访问侧边栏重复渲染修复（#257）。

## 内存固件用法（TTL 115200 8N1，禁接 VCC）

```text
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.100
setenv initrd_high 0x8f800000
tftpboot 0x88000000 zwrt-zte-zx279133-zte_g7615-initramfs.itb
bootm 0x88000000#conf@132SG
```

- 必须用 64-bit FIT + `#conf@132SG`（原厂 U-Boot 2016.01 强制按 64 位读 load/entry，混用其他 ZX279133 机型的 initramfs 会 `do_sync exception`）。
- 原厂 `bootzpon` 会自愈 `bootcmd`，但不清自定义宏变量，可保存为 `owrt` 用 `run owrt` 一键引导。

## sysupgrade 使用前提（重要）

- 只有**已刷入 Syzygy U-Boot 并运行 ZWRT**（board_name = `zte,g7615`）的机器才能直接 web 升级本 sysupgrade 包。
- 仍在原厂 U-Boot 2016.01 的机器**切勿**直接刷 sysupgrade（分区布局不符，会变砖），先用上面的内存固件验证，再走 webuboot / Syzygy 安装流程。
- CU（vid=57）/ CT（vid=141）机型：`u-boot`、`others`、`parameter tags`、`wlan`、`usercfg`、`preplugin` 及尾部 `bbt_reserved` 全部只读，CT 的光校准 `bob_GN28L95_gpon.bin` 在 `wlan` 分区尾部（0x008c0208），绝不能擦。

## 备注

- 上游 `next` 仍将 G7615 V1 定位为「测试 / 待实机验证」机型，刷机前请先确认闪存分区与 U-Boot 状态。
- PON 光口主开关默认关闭，首次启动后需在 LuCI → PON 打开「PON Optical Master Switch」并保存应用。
