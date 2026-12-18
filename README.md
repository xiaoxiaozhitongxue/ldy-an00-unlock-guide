# HONOR Magic8 Pro Air（LDY-AN00）解锁 / 永久 root / 回锁方案

> 这是**文档备份**：解锁、永久 root、回锁三段的可复现教程与实测数据。
> 不包含镜像和原厂分区备份 —— 那些在桌面的完整包 `LDY-AN00-完整方案-20261210.zip`（56.3 MB）里。
> 更新：2026-12-18 · 打包：2026-12-10

---

## 一、适用设备与固件（先核对，不对就停）

| 项目 | 要求 |
| --- | --- |
| 机型 | HONOR Magic8 Pro Air（`LDY-AN00` / `HNLDY-M`） |
| 固件 | **`11.0.0.125(C00E125R103P1)`** |
| 内核 | **`6.12.81-android16-6-g890797cbdad4-abogki586174351-4k`** |
| SoC | MediaTek `MT6993`（`k6993v1_64`） |
| 测试设备序列号 | `<SERIAL-REDACTED>` |

核对命令：

```bash
adb shell getprop ro.build.display.id   # 必须 11.0.0.125
adb shell uname -r                      # 必须 6.12.81-...-g890797cbdad4-...
```

❌ **其他固件（117 / 110 / 未来的 126…）不适用** —— 补丁点偏移、哈希、BCAB 都是照 125 找的，换固件刷了可能变砖。

---

## 二、环境要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Linux（推荐）/ Windows（部分步骤需替代方案） |
| Python | 3.11+（`lkb.py` 无第三方依赖） |
| adb / fastboot | 官方 platform-tools |
| USB 调试 | 解锁 / root / 回锁全程需要 |
| 临时 root | 解锁前必须有（见教程第一步，用 HOneClick） |
| 数据备份 | **必做** —— 解锁和回锁都有不可逆风险 |

三段各自的风险：

| 环节 | 风险 |
| --- | --- |
| 解锁 BL | 刷 `lk_b` + 切槽重启不可预演；失败可能进不了 fastboot |
| 永久 root | 刷 `init_boot_b`；风险低（`boot` 分区完好可兜底） |
| 回锁 | fastboot 刷写永久关闭，想再解锁要重走全流程 |

---

## 三、仓库内容与导航

```text
README.md
01_解锁BL\
  └── 教程-1-解锁BL-125版.md       解锁 BL 完整教程（临时 root → 打补丁 → 切槽 → 刷 A 槽）
02_永久root\
  └── 教程-永久root方法.md         KSU 安装完整方法 + 踩坑记录
03_回锁\
  ├── 教程-回锁步骤.md             回锁完整流程
  └── 记录-回锁执行.md             2026-12-10 实际执行记录
05_校验\
  └── 关键数据速查.txt             设备信息 / 分区哈希 / BCAB / 补丁点
```

**路径：** 原厂 → 解锁 BL → 永久 root → 回锁原厂。每一步都有实测数据、哈希、验证方法。

- **我要解锁** → `01_解锁BL\教程-1-解锁BL-125版.md`
- **我要永久 root** → `02_永久root\教程-永久root方法.md`
- **我要回锁** → `03_回锁\教程-回锁步骤.md`
- **我要查某个数字** → `05_校验\关键数据速查.txt`

> 镜像、`lkb.py` 工具、原厂分区备份都**不在这个仓库** —— 需要时从桌面完整包 `LDY-AN00-完整方案-20261210.zip` 取。

---

## 四、技术路线总览

```text
原厂 → 临时root(HOneClick) → 导出 lk_a/lk_b/misc
     → 打LK补丁(lkb.py，2处指令 + cert2 override) → 写B槽(dd lk_b)
     → 改BCAB切槽 → 重启验证(门应打开) → 刷A槽(fastboot flash lk_a)
     → 永久root(ksud boot-patch + AAP-125.ko) → 回锁(刷回原厂 lk_b + init_boot_b + BCAB)
```

---

## 五、关键技术点（一句话版）

| 环节 | 核心 |
| --- | --- |
| 解锁 LK | 改 `0x156A4` 的 `bl` 为 `mov w0,#1`，用 90 字节未签名 cert2 覆盖块绕过签名 |
| 切槽 | 改 misc @0x800 的 32 字节 BCAB 记录，把 B 槽 priority 提到 15 |
| 永久 root | `ksud boot-patch` + **必须用 `AAP-125.ko`**（vermagic 匹配 6.12.81） |
| AVB 不拦 lk | 扫了 15 个 vbmeta，`lk` 一次都没出现 |
| 假解锁的本质 | 只改 LK 汇报逻辑，不动 `seccfg` → OTA 换掉 LK 就回锁 |

---

## 六、踩过的坑（6 条）

1. **模块 vermagic 必须精确匹配**，不匹配内核静默拒绝，不报任何错误。
2. **KSU 默认不给 adb shell 授权** —— `su` 失败不代表 root 失败，要先看是不是 `u:r:shell:s0`。
3. **`ksud boot-patch` 的 `-o` 必须指向已存在的目录**，否则报 `write out new boot failed`。
4. **dd 写完 misc 必须 `blockdev --flushbufs`**，否则读到页缓存旧值，以为写失败。
5. **验证永久 root 必须重启后看**，不能在同一次 boot 里判断。
6. **`misc` / `oeminfo` 整盘哈希一定和备份不同** —— 系统运行时会写可变数据，要看关键区域而非整盘。

---

## 七、⚠️ 绝对禁止

| 操作 | 后果 |
| --- | --- |
| **`fastboot oem lock`** | ❌ **会无法启动**（这是硬锁，不是解锁的反操作） |
| **在解锁状态下直接装官方 OTA** | ⚠️ 会覆盖 LK，可能半途更新导致无法启动 |
| **混用不同固件的镜像** | ❌ 分区布局不同，刷了会变砖 |
| **用 `sukisu-template-125.ko` 做 root** | ❌ vermagic 是 6.18.21，内核会静默拒绝 |

---

## 八、备份的重要性

**桌面的完整包 `LDY-AN00-完整方案-20261210.zip` 是整个方案的唯一物理退路**（含原厂分区备份和所有镜像）。

出问题靠它恢复。请复制到另一个介质（U 盘 / 移动硬盘 / 云盘）—— **桌面也在 C 盘，硬盘坏了就一起没了。**

---

## 九、来源

- [iodn/honor-ldy-an00-lk-unlock](https://github.com/iodn/honor-ldy-an00-lk-unlock) — LK 补丁与切槽原理
- [superboyyy/HOneClick](https://github.com/superboyyy/HOneClick) — 临时 root（支持列表含本机内核）
- [iodn/honor-ldy-an00-ghostlock](https://github.com/iodn/honor-ldy-an00-ghostlock) — CVE / cert2 覆盖块原理
- [CVE-2023-20696](https://nvd.nist.gov/vuln/detail/CVE-2023-20696) — 未签名覆盖块绕过签名校验

---

## 免责

**这套方案基于本机（序列号 `<SERIAL-REDACTED>`）实测。换一台设备、换一个固件可能完全失效甚至变砖。动手前请确认设备信息与备份材料完全匹配。**

**刷机有风险，自己负责。**
