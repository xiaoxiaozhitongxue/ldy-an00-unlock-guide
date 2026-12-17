# HONOR Magic8 Pro Air（LDY-AN00）完整方案

> **打包时间**：2026-12-10
> **适用机型**：HONOR Magic8 Pro Air（`LDY-AN00` / `HNLDY-M`）
> **适用固件**：`11.0.0.125(C00E125R103P1)`
> **适用内核**：`6.12.81-android16-6-g890797cbdad4-abogki586174351-4k`
> **测试设备序列号**：`<SERIAL-REDACTED>`
> **当前设备状态**：🔒 **已回锁原厂**

---

## ⚠️ 先读这段

### 只适用于这个固件

```text
✅ LDY-AN00 + 11.0.0.125(C00E125R103P1)
❌ 其他固件（117 / 110 / 未来的 126…）—— 分区布局不同，刷了可能变砖
```

### 三个环节各有不可逆风险

| 环节 | 风险 |
| --- | --- |
| **解锁 BL** | 刷 `lk_b` + 切槽重启不可预演；失败可能进不了 fastboot |
| **永久 root** | 刷 `init_boot_b`；风险低（`boot` 分区完好可兜底） |
| **回锁** | fastboot 刷写永久关闭，想再解锁要重走全流程 |

### 这个包的价值

**它记录了一条完整可复现的链路：**
```
原厂 → 解锁 BL → 永久 root → 回锁原厂
```
**每一步都有实测数据、哈希、验证方法。出问题能对照排查。**

---

## 目录结构

```text
LDY-AN00-完整方案-20261210\
│
├── README.md                          ← 本文件
│
├── 01_解锁BL\
│   ├── 教程-1-解锁原理与验证.md         全量验证报告（LK 结构、AVB、切槽机制）
│   ├── 教程-2-解锁操作步骤.md           酷安版简短教程（可直接照做）
│   ├── 记录-解锁成功.md                 实际解锁过程的记录
│   ├── 工具-lkb.py                     LK 镜像构建 / BCAB 工具（纯 Python）
│   ├── 工具-unlock.ps1                 自动化解锁脚本
│   ├── 工具-unlock.cmd                 双击启动
│   └── 镜像-lk-patched-125.img         已解锁的 LK（16 MiB，096ad551）
│
├── 02_永久root\
│   ├── 教程-永久root方法.md             KSU 安装完整方法 + 踩坑记录
│   ├── 镜像-init_boot-KSU.img         KSU 补丁版 init_boot（8 MiB，444ceb68）
│   └── KSU材料\
│       ├── AAP-125.ko                 ★ 唯一匹配本机内核的模块
│       ├── ksud                       KSU 命令行工具
│       ├── ko_patch                   模块 vermagic 改写工具
│       ├── ko_syms-125.txt            125 内核符号表
│       └── ko_syms-sukisu125.txt      SukiSU 版符号表
│
├── 03_回锁\
│   ├── 教程-回锁步骤.md                 完整回锁流程（10 步）
│   ├── 记录-回锁执行.md                 本次实际执行记录（2026-12-10）
│   └── 必需镜像\
│       ├── lk_b_原厂.bin               16 MiB  ★ 回锁核心
│       ├── init_boot_b_原厂.bin         8 MiB  ★ 去 root
│       ├── bcab_a.bin                  32 B    ★ 切回 A 槽
│       └── misc_完整原厂.bin            2 MiB   完整 misc
│
├── 04_原厂完整备份\                    279 MB
│   ├── lk_a_原厂.bin / lk_b_原厂.bin
│   ├── init_boot_a_原厂.bin / init_boot_b_原厂.bin
│   ├── boot_a_原厂.bin / boot_b_原厂.bin
│   ├── oeminfo_原厂.bin / seccfg_原厂.bin
│   ├── vbmeta_a_原厂.bin / vbmeta_b_原厂.bin
│   ├── bootfail_info_原厂.bin
│   └── vbmeta\  （13 个子分区）
│
└── 05_校验\
    ├── SHA256SUMS                     29 条（全部 .bin / .img / .ko）
    └── 关键数据速查.txt                设备信息 / 分区哈希 / BCAB / 补丁点
```

**总大小**：约 356 MB

---

## 快速导航

### 我想回锁（当前已回锁，留作参考）

```text
1. 打开 03_回锁\教程-回锁步骤.md
2. 按「第 0 步」到「第 8 步」执行
3. 需要的文件在 03_回锁\必需镜像\
4. 实际执行记录见 03_回锁\记录-回锁执行.md
```

### 我想重新解锁

```text
1. 先看 01_解锁BL\教程-1-解锁原理与验证.md（理解原理）
2. 再看 01_解锁BL\教程-2-解锁操作步骤.md（照做）
3. 工具和镜像都在 01_解锁BL\
4. 完工后接 02_永久root\教程-永久root方法.md
```

### 我想查某个数字

```text
打开 05_校验\关键数据速查.txt
  - 设备信息
  - 所有分区哈希
  - BCAB 记录（A槽/B槽）
  - LK 补丁点偏移
  - 验证命令
  - 常见问题解法
```

---

## 技术路线总览

```flow
(原厂状态) -> 临时root: HOneClick/GhostLock
临时root -> 导出分区: lk_a/lk_b/misc
导出分区 -> 打LK补丁: lkb.py（2 处指令 + cert2 override）
打LK补丁 -> 写B槽: dd 写 lk_b
写B槽 -> 改BCAB: 切到 _b
改BCAB -> 重启验证: 门应该打开
重启验证 -> 刷A槽: fastboot flash lk_a
刷A槽 -> 永久root: ksud boot-patch + AAP-125.ko
永久root -> 回锁: 刷回原厂 lk_b + init_boot_b + BCAB
```

---

## 关键技术点（一句话版）

| 环节 | 核心 |
| --- | --- |
| **解锁 LK** | 改 `0x156A4` 的 `bl` 为 `mov w0,#1`，用 90 字节未签名 cert2 覆盖块绕过签名 |
| **切槽** | 改 misc @0x800 的 32 字节 BCAB 记录，把 B 槽 priority 提到 15 |
| **永久 root** | `ksud boot-patch` + **必须用 `AAP-125.ko`**（vermagic 匹配 6.12.81） |
| **AVB 不拦 lk** | 扫了 15 个 vbmeta，`lk` 一次都没出现 |
| **假解锁的本质** | 只改 LK 汇报逻辑，不动 `seccfg` → OTA 换掉 LK 就回锁 |

---

## 踩过的坑（6 条）

1. **模块 vermagic 必须精确匹配**，不匹配内核静默拒绝，不报任何错误。
2. **KSU 默认不给 adb shell 授权** —— `su` 失败不代表 root 失败，要先看是不是 `u:r:shell:s0`。
3. **`ksud boot-patch` 的 `-o` 必须指向已存在的目录**，否则报 `write out new boot failed`。
4. **dd 写完 misc 必须 `blockdev --flushbufs`**，否则读到页缓存旧值，以为写失败。
5. **验证永久 root 必须重启后看**，不能在同一次 boot 里判断。
6. **`misc` / `oeminfo` 整盘哈希一定和备份不同** —— 系统运行时会写可变数据，要看关键区域而非整盘。

---

## 验证方法

```powershell
# 在包根目录执行
$root = (Get-Location).Path
Get-Content "05_校验\SHA256SUMS" | ForEach-Object {
  $p = $_ -split '\s+', 2
  $f = $p[1] -replace '/', '\'
  $a = (Get-FileHash $f -Algorithm SHA256).Hash.ToLower()
  if($a -eq $p[0]) { "OK   $f" } else { "FAIL $f" }
}
```

**29 条全部 OK 才能用。**

---

## 硬件与环境要求

| 项目 | 要求 |
| --- | --- |
| **操作系统** | Linux（推荐）/ Windows（部分步骤需替代方案） |
| **Python** | 3.11+（`lkb.py` 无第三方依赖） |
| **adb / fastboot** | 官方 platform-tools |
| **解锁时需要** | 设备已开启 USB 调试、能拿到临时 root |
| **回锁时需要** | 设备有 root（用于 dd 写分区） |

---

## ⚠️ 绝对禁止

| 操作 | 后果 |
| --- | --- |
| **`fastboot oem lock`** | ❌ **会无法启动**（这是硬锁，不是解锁的反操作） |
| **在解锁状态下直接装官方 OTA** | ⚠️ 会覆盖 LK，可能半途更新导致无法启动 |
| **混用不同固件的镜像** | ❌ 分区布局不同，刷了会变砖 |
| **用 `sukisu-template-125.ko` 做 root** | ❌ vermagic 是 6.18.21，内核会静默拒绝 |

---

## 备份的重要性

**`04_原厂完整备份\` 是整个方案的唯一物理退路。**

**如果解锁/root 过程中出问题，靠这里的镜像恢复。请把它复制到另一个介质（U 盘/移动硬盘/云盘）。**

**本包放在桌面，但桌面也在 C 盘 —— 硬盘坏了就一起没了。**

---

## 免责

**这套方案基于本机（序列号 `<SERIAL-REDACTED>`）实测。**

**换一台设备、换一个固件，可能完全失效甚至变砖。动手前请确认设备信息与备份材料完全匹配。**

**刷机有风险，自己负责。**
