# ZWRT G7615 V1（ZXHN G7615 CU/CT）固件说明

目标设备：中兴 ZXHN G7615 V1（ZX279132，四核 A53，512 MiB DDR）
Target Profile：`zte_g7615`（subtarget `zx279133`，arch aarch64_cortex-a53）

## 本包包含两个产物

| 产物 | 用途 |
| --- | --- |
| `*-zte_g7615-initramfs.itb` | **内存固件**（RAM 引导）。TTL + TFTP 直接启动，不写闪存，用于验证与救机 |
| `*-zte_g7615-squashfs-sysupgrade.bin` | 持久化 sysupgrade 包（Syzygy `prod-single-104` 双 UBI：12 MiB FIT `kernel` + 104 MiB `rootfs` UBI + 125 MiB `rootfs_data`） |

## 内存固件用法（TTL 115200 8N1，禁接 VCC）

```text
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.100
setenv initrd_high 0x8f800000
tftpboot 0x88000000 zwrt-zte-zx279133-zte_g7615-initramfs.itb
bootm 0x88000000#conf@132SG
```

- 必须用 64-bit FIT + `#conf@132SG`（原厂 U-Boot 2016.01 强制按 64 位读 load/entry，混用别的 ZX279133 机型 initramfs 会 `do_sync exception`）。
- 原厂 `bootzpon` 会自愈 `bootcmd`，但不清自定义宏变量，可保存为 `owrt` 用 `run owrt` 一键引导。

## sysupgrade 使用前提（重要）

- 只有**已刷入 Syzygy U-Boot 并运行 ZWRT**（board_name = `zte,g7615`）的机器才能直接 web 升级本 sysupgrade 包。
- 仍在原厂 U-Boot 2016.01 的机器**切勿**直接刷 sysupgrade（分区布局不符，会变砖），先用上面的内存固件验证，再走 webuboot / Syzygy 安装流程。
- CU（vid=57）/ CT（vid=141）机型：`u-boot`、`others`、`parameter tags`、`wlan`、`usercfg`、`preplugin` 及尾部 `bbt_reserved` 全部只读，CT 的光校准 `bob_GN28L95_gpon.bin` 在 `wlan` 分区尾部（0x008c0208），绝不能擦。

## 备注

- 上游 `next` 仍将 G7615 V1 定位为「测试 / 待实机验证」机型，刷机前请先确认闪存分区与 U-Boot 状态。
- PON 光口主开关默认关闭，首次启动后需在 LuCI → PON 打开「PON Optical Master Switch」并保存应用。
