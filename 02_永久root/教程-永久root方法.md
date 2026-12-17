# LDY-AN00 永久 root 达成与现状交接

> 记录时间：2026-12-09 00:35
> 设备：LDY-AN00 / HNLDY-M / 序列号 `<SERIAL-REDACTED>`
> 固件：`11.0.0.125(C00E125R103P1)`
> 内核：`6.12.81-android16-6-g890797cbdad4-abogki586174351-4k`

---

## 0. 一句话现状

**BL 解锁 + 永久 root 均已达成，但只在 B 槽。A 槽是原厂，切过去会同时丢 root 和解锁。**

```text
当前启动      : _b
flash.locked  : 0        ← 已解锁
verifiedboot  : orange
root          : 可用（su -c id → uid=0）
```

---

## 1. 当前分区实际状态（实测哈希）

| 分区 | 当前哈希 | 原厂哈希 | 状态 |
| --- | --- | --- | --- |
| `lk_a` | `f06acdc0…215cd7` | `f06acdc0…215cd7` | ✅ **原厂** |
| `lk_b` | `096ad551…150ab6` | `f06acdc0…215cd7` | 🔧 **解锁补丁** |
| `init_boot_a` | `0ff6daaa…4269cb` | `0ff6daaa…4269cb` | ✅ **原厂** |
| `init_boot_b` | `444ceb68…5c856d` | `0ff6daaa…4269cb` | 🔧 **KSU 补丁** |

**BCAB 记录（misc @0x800）：**

```text
5f 62 00 00 | 42 43 41 42 | 01 02 00 00 | 9e 00 9f 00 | ... | cd 53 f1 45
   "_b"         "BCAB"      ver=1/2       A=14/1    B=15/15      CRC
```

→ 从 **B 槽** 启动。

---

## 2. 永久 root 是怎么做成的

### 关键发现：模块必须匹配本机 vermagic

| 模块 | vermagic | 结果 |
| --- | --- | --- |
| `sukisu-template-125.ko` | `6.18.21-android17-5-…` | ❌ 内核拒绝（静默不加载） |
| **`AAP-125.ko`** | **`6.12.81-android16-6-g890797cbdad4-…`** | ✅ **精确匹配** |

**为什么用 AAP-125.ko**：AAP 是荣耀 WIN（AAP-AN00）的代号，它与 LDY-AN00 **共用同一个内核 build** `6.12.81-android16-6-g890797cbdad4`。所以 AAP 的 LKM 可以直接用于 LDY。

### 完整步骤（可复现）

```bash
# 1. 从 HOneClick APK 提取材料
#    assets/lkm/AAP-125.ko
#    assets/ksud
#    assets/ko_syms-125.txt

# 2. 用 ksud 打补丁（在设备上执行）
mkdir -p /data/local/tmp/out2
cd /data/local/tmp
./ksud boot-patch \
  -b /data/local/tmp/init_boot_stock.img \
  -m /data/local/tmp/AAP-125.ko \
  -o /data/local/tmp/out2 \
  --partition init_boot

# 输出：out2/kernelsu_patched_*.img
# 哈希：444ceb68a33bf17fa546e08672275e624510e901bf28257b4544065b675c856d

# 3. 写入 B 槽
su -c 'dd if=/data/local/tmp/out2/kernelsu_patched_20261206_130934.img \
   of=/dev/block/by-name/init_boot_b bs=1048576'
su -c 'sync; blockdev --flushbufs /dev/block/by-name/init_boot_b; sync'

# 4. 回读校验
su -c 'sha256sum /dev/block/by-name/init_boot_b'
# 期望 444ceb68a33bf17fa546e08672275e624510e901bf28257b4544065b675c856d

# 5. 重启
adb reboot
```

### 验证永久性的方法（关键判据）

**不能只看 `su -c id`** —— KSU 默认不给 adb shell（`u:r:shell:s0`）授权，会误判为"root 失败"。

**正确验证流程：**

```bash
# 1. 先确认这个 boot 里没有临时提权进程
adb shell "ps -A -o PID,NAME | grep -iE 'honeclick|exp125|aiden'"
# 应为空

# 2. 确认内核模块是自加载的
adb shell "cat /proc/modules | grep kernelsu"
# 应显示 Live

# 3. 确认 /system/bin/su 的时间戳 = 上次重启时刻
adb shell "ls -l /system/bin/su"

# 4. 打开 adb_root 后验证
adb shell "su -c id"
# uid=0(root) context=u:r:ksu:s0
```

**四条全过 = 永久 root 成立。**

### 踩过的坑

**坑 1：`u:r:shell:s0` 上下文不授权**

```text
现象：su -c id → "su: inaccessible or not found"
误判：以为 root 失败
真相：KSU 安全策略默认不给 shell 授权
解决：SukiSU 里打开 adb_root，上下文变 u:r:ksu:s0 后立刻可用
```

**坑 2：ksud feature 命令失败**

```text
现象：ksud feature set xxx 1 → Operation not permitted
原因：同样是 shell 上下文不对
解决：同样靠 adb_root
```

---

## 3. 已启用的 KSU 功能

| Feature | 状态 | 作用 |
| --- | --- | --- |
| `su_compat` | ✅ ENABLED | 传统 `su` 命令支持 |
| `kernel_umount` | ✅ ENABLED | 自动卸载多余模块 |
| `mount_hide` | ✅ ENABLED | **隐藏模块挂载痕迹**（App 看不到） |
| `selinux_hide` | ✅ ENABLED | 伪造 SELinux 状态给 App |
| `avc_spoof` | ✅ ENABLED | 隐藏 AVC 拒绝日志 |
| `adb_root` | ✅ ENABLED | adb shell 直接 root |
| `sulog` | ❌ DISABLED | 不记录 su 日志 |
| `shell_su_adb_only` | ❌ DISABLED | 不限制 shell 来源 |

**配置持久化位置：** `/data/adb/ksu/.feature_config`

**验证 mount_hide 生效：**

```bash
adb shell "grep -ciE 'ksu|adb/modules' /proc/mounts"
# 应为 0
```

---

## 4. 已安装的模块

| 模块 | 版本 | 作用 |
| --- | --- | --- |
| `bindhosts` | v2.1.5 | hosts 去广告（39.5 万条规则） |

**bindhosts 规则源：**

```text
https://adaway.org/hosts.txt
https://raw.githubusercontent.com/r-a-y/mobile-hosts/master/AdguardDNS.txt
https://raw.githubusercontent.com/neodevpro/neodevhost/master/host   ← 国内
https://anti-ad.net/domains.txt                                       ← 国内
```

**当前效果：** 395,673 行 hosts，其中 286,886 条 `0.0.0.0` 拦截。

---

## 5. Zygisk 状态（重要限制）

```text
Zygisk 实现 : 未安装
```

**SukiSU Ultra v4.3.0-r2 没有内置 Zygisk。**

| 影响 | 说明 |
| --- | --- |
| LSPosed（Vector） | ❌ **装不了** |
| Adzen / Ads Kill 等 Xposed 去广告模块 | ❌ 用不了 |
| 需要 Zygisk 的模块 | ❌ 全部不可用 |

**想用 LSPosed，必须先解决 Zygisk：**

1. 装 ZygiskNext（独立实现）—— 但可能与本机内核不兼容
2. 或换 SukiSU Nova（内置 NyaZygisk）—— 但换管理器有风险

**当前建议：不折腾。**

---

## 6. 风险清单

### 6.1 会让 root + 解锁一起丢的场景

| 场景 | 后果 | 概率 |
| --- | --- | --- |
| **OTA 更新** | 写 A 槽 → 重启切过去 → 回锁 + 无 root | 自动化已关，但手动点会中 |
| **系统判定 B 槽启动失败** | 自动回退 A 槽 → 回锁 + 无 root | 低 |
| **`fastboot set_active a`** | 切到 A 槽 → 回锁 + 无 root | 手动才会 |

### 6.2 已做的防护

```text
ota_disable_automatic_update = 1    ← 自动更新已禁用
```

### 6.3 检测风险

**硬件信任链上的痕迹藏不住：**

| 检测点 | 值 | 能隐藏吗 |
| --- | --- | --- |
| `ro.boot.verifiedbootstate` | `orange` | ❌ |
| `ro.boot.flash.locked` | `0` | ❌ |
| `kernelsu` 内核模块 | `/proc/modules` 可见 | ❌ |
| 模块挂载痕迹 | — | ✅ `mount_hide` |
| SELinux 状态 | Enforcing（本就正常） | ✅ `selinux_hide` |

**结论：日常 App 无碍，但 Play Integrity 强校验必然失败，银行级 attestation 可能被拒。**

---

## 7. 出问题怎么救

### 场景 A：切到了 A 槽（回锁 + 无 root）

```bash
# 1. 用 HOneClick 拿临时 root
# 2. 改 BCAB 回 _b
printf '\x5f\x62\x00\x00\x42\x43\x41\x42\x01\x02\x00\x00\x9e\x00\x9f\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\xcd\x53\xf1\x45' > /data/local/tmp/bcab_b.bin
su -c 'dd if=/data/local/tmp/bcab_b.bin of=/dev/block/by-name/misc bs=1 seek=2048 conv=notrunc'
su -c 'sync; blockdev --flushbufs /dev/block/by-name/misc; sync'
# 3. 重启
```

### 场景 B：B 槽 init_boot 坏了（起不来）

```bash
# 用临时 root 刷回原厂
su -c 'dd if=/data/local/tmp/init_boot_b.bin of=/dev/block/by-name/init_boot_b bs=1048576'
# 重启后无 root，但系统能起来
```

### 场景 C：完全回原厂

```bash
# 原厂镜像在 D:\AI项目\移动设备\honor-ldy-an00\backup-125\
su -c 'dd if=/data/local/tmp/init_boot_b.bin of=/dev/block/by-name/init_boot_b bs=1048576'
su -c 'dd if=/data/local/tmp/lk_b.bin of=/dev/block/by-name/lk_b bs=1048576'
su -c 'dd if=/data/local/tmp/bcab_a.bin of=/dev/block/by-name/misc bs=1 seek=2048 conv=notrunc'
su -c 'sync; blockdev --flushbufs /dev/block/by-name/misc; sync'
# 重启后 green + locked
```

---

## 8. 备份清单（唯一的物理退路）

**位置：** `D:\AI项目\移动设备\honor-ldy-an00\backup-125\`

| 文件 | 大小 | 哈希（前 32 位） |
| --- | --- | --- |
| `lk_a.bin` | 16,777,216 | `f06acdc0252482faa5c28289697b48bf` |
| `lk_b.bin` | 16,777,216 | `f06acdc0252482faa5c28289697b48bf` |
| `init_boot_a.bin` | 8,388,608 | `0ff6daaaf18c0567d0ce88bf1c2ec7bf` |
| `init_boot_b.bin` | 8,388,608 | `0ff6daaaf18c0567d0ce88bf1c2ec7bf` |
| `misc.bin` | 2,097,152 | `34bb2db2c292ea6d4f8baf39e08efa25` |
| `boot_a.bin` | 67,108,864 | `6d6b5abe1d6be7944d2b1c39a6846817` |
| `boot_b.bin` | 67,108,864 | `6d6b5abe1d6be7944d2b1c39a6846817` |
| `oeminfo.bin` | 100,663,296 | `54c5e4b2c85c895aae2a60a96bd79b9d` |
| `seccfg.bin` | 8,388,608 | `1142bb8ca8cfa165215a60b9f6a4c915` |
| `vbmeta_a.bin` | 1,048,576 | `114f19d03ae4e35ab5eb721bf65c6fd3` |
| `vbmeta_b.bin` | 1,048,576 | `114f19d03ae4e35ab5eb721bf65c6fd3` |
| `bootfail_info.bin` | 8,388,608 | `1d073efb44fdcb24ebbb65134209886c` |
| `vbmeta/` 目录 | 13 个 | 全部 vbmeta 子分区 |

**⚠️ 请把 `backup-125\` 复制到另一块盘或云端 —— 这是唯一退路。**

---

## 9. 工具与材料位置

```text
D:\AI项目\移动设备\
├── honor-ldy-an00\
│   ├── backup-125\              ★ 原厂分区备份（12 个 + vbmeta 目录）
│   ├── build-125\
│   │   ├── init_boot_AAP125_patched.img   444ceb68（当前使用的 KSU 补丁）
│   │   ├── init_boot_patched_125.img      d0c9fefb（错误的，用错模块，勿用）
│   │   ├── lk-patched-125.img             096ad551（当前 lk_b 内容）
│   │   └── pre-root-reboot*.txt           历史留档
│   ├── ksu-work\assets\        从 HOneClick APK 提取的材料
│   │   ├── AAP-125.ko          ★ 唯一匹配本机的 KSU 模块
│   │   ├── ksud                KSU 命令行
│   │   ├── ko_patch            模块补丁工具
│   │   └── ko_syms-125.txt     符号表
│   ├── rollback\               回滚专用（lk_b/init_boot_b/misc/bcab_a）
│   └── docs\                   本目录
├── _adbblock\                  下载的 APK 和模块
│   ├── bindhosts.zip           v2.1.5
│   ├── Vector-v2.2-Release.zip LSPosed（当前用不了，无 Zygisk）
│   ├── AppManager_v4.1.1.apk
│   └── HOneClick-2.1-beta.apk  （下载不完整）
└── _tools\platform-tools\      导出的 adb/fastboot
```

---

## 10. 遗留项

| 项目 | 状态 | 优先级 |
| --- | --- | --- |
| **A 槽未解锁/未 root** | ❌ 切过去会丢 | 中 |
| **fastboot 驱动未装** | ❌ 无 fastboot 退路 | 中 |
| **Zygisk 缺失** | ❌ LSPosed 用不了 | 低 |
| **平行空间不可用** | ❌ 检测到 root/BL | 低 |

### fastboot 驱动问题的具体信息

```text
设备：USB\VID_18D1&PID_D00D
状态：CM_PROB_FAILED_INSTALL (Code 28)
系统已有的 Google 驱动 oem4.inf 不含此 PID
Windows 自带 winusb.inf 不支持
需要：自己签 INF 或装 Windows SDK 拿 signtool
```

---

## 11. 关键经验（下次直接抄）

1. **模块 vermagic 必须精确匹配内核**，不匹配内核静默拒绝，不报错。
2. **KSU 默认不给 adb shell 授权**，`su` 命令失败不代表 root 失败，要先看是不是 `u:r:shell:s0` 上下文。
3. **`ksud boot-patch` 需要 `-o` 指向已存在的目录**，否则报 `write out new boot failed`。
4. **dd 写完 misc 必须 `blockdev --flushbufs`**，否则读到页缓存旧值。
5. **验证永久 root 必须重启后看**，不能在同一次 boot 里判断。
6. **MTK 的假解锁只改 LK，不动 seccfg**，所以 OTA 换掉 LK 就回锁。
7. **AAP-125.ko 与 LDY-AN00 共用内核**，这是找不到 LDY 专用 LKM 时的关键突破口。
