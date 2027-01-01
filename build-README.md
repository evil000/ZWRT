# GitHub 云编译：ZWRT / ZTE PON ONU（G7615AV5 · SG350H · F7005MV3）

这是给 `evil000/ZWRT` fork 用的一套文件。**不要推到上游 `fxfall/ZWRT`**，只放进自己的 fork。

> **当前落在 `master` 分支（fork 默认分支已切回 `master`）。**
> 上游 `fxfall/ZWRT` 自 2027-01 起取消了 `next` 分支，`master` 成为唯一的 ZWRT v3.0 主线（历史被上游改写并强推）。
> 本仓库保留 `next` 分支作为归档，不再同步；本套文件的叠加与同步方式见 [第 13 节](#13-从-master-迁到-next2026-12) 和 [第 17 节](#17-从-next-切回-master2027-01)。

结构是「一个复用核心 + 三个机型薄壳」：构建逻辑只在 `build-zte-onu.yml` 里写一次，
每个机型一个十几行的薄壳，只声明自己与硬件相关的常量（设备 symbol、kernel 格式、kernel 上限、板名）。
上游改镜像格式或加校验点时，只改核心一处，三个机型同时生效。

## 1. 目录结构

```text
your-fork/
├── .github/workflows/
│   ├── build-zte-onu.yml     # 复用核心（workflow_call，不在 Actions 列表里出现）
│   ├── build-g7615av5.yml    # 薄壳：ZTE G7615AV5
│   ├── build-sg350h.yml      # 薄壳：STAR SG350H
│   ├── build-f7005mv3.yml    # 薄壳：ZTE F7005MV3
│   └── sync-upstream.yml     # 定时同步上游 fxfall/ZWRT 并自动触发编译
├── config/
│   ├── g7615av5.config       # 与 OpenWrt 自带的 config/Config-*.in 同目录，文件名不冲突
│   ├── sg350h.config
│   └── f7005mv3.config
├── build-README.md           # 本说明（放仓库根，和上游 README.md 并存不覆盖）
└── ...（ZWRT 源码）
```

`.github` 是隐藏目录，Finder 里按 `Cmd + Shift + .` 才显示。
本目录（`github-build/`）只放源码文件，不再保留顶层可见副本 —— 之前那种「仓库里一份 + 顶层一份」正是漂移的来源。

## 2. 落地到 fork（三步）

```bash
# 1) 覆盖文件（保留目录结构；核心 + 三个薄壳 + 三份 config + 本说明）
rsync -av --exclude '未命名文件夹' \
  /Volumes/HikData/workspace/SG350H/github-build/ \
  /Volumes/HikData/workspace/Github/ZWRT/

# 2) 看改动，确认只碰这 8 个文件（仓库根 README.md 不会被覆盖）
cd /Volumes/HikData/workspace/Github/ZWRT
git status --short
git diff --stat

# 3) 提交并推送（GitHub Desktop 里点 Commit → Push 效果相同）
git add build-README.md \
        .github/workflows/build-zte-onu.yml \
        .github/workflows/build-g7615av5.yml \
        .github/workflows/build-sg350h.yml \
        .github/workflows/build-f7005mv3.yml \
        config/g7615av5.config config/sg350h.config config/f7005mv3.config
git commit -m "ci: reusable ZTE ONU build core + g7615av5/sg350h/f7005mv3"
git push origin master
```

注意：

- 推的是 `origin`（`evil000/ZWRT`），不是 `upstream`（`fxfall/ZWRT`）；
- 本地 `master` 的 upstream 必须指向 `origin/master`。如果当初是从上游建的分支，容易变成跟踪 `upstream/master`，
  那样裸 `git push` 会试图推到 `fxfall/ZWRT`（没有权限）。用 `git branch --set-upstream-to=origin/master master` 修正；
- workflow 只有出现在**默认分支**（现在是 `master`）时，Actions 页面才会出现 `Run workflow`；
- `config/` 里已有 OpenWrt 自己的 `Config-build.in` 等文件，我们只新增 `*.config`，不冲突；
- 以后同步上游（GitHub Desktop 的 `Sync fork` / merge）不会碰这些路径。

## 3. 运行

```text
Actions → 选机型（Build ImmortalWrt (ZTE G7615AV5) / (STAR SG350H) / (ZTE F7005MV3)）→ Run workflow
```

四个输入（三机型完全一致）：

| 输入 | 说明 | 默认 |
|---|---|---|
| `packages` | 额外插件，逗号分隔；前缀 `-` 取消 | **空**（只构建平台基线） |
| `extra_feeds` | 额外 feed，单行；多条用分号 | 空 |
| `make_jobs` | 并行编译数；4 vCPU 建议 2 或 3 | 空（`nproc`） |
| `extra_config` | 追加到 `.config` 的原始行，分号分隔 | 空 |

机型是写死的 Kconfig symbol，没有“下拉选择机型”，所以不存在“选错机型还按错的规则放行”。

### 3.1 产物命名与 Release（自动发布）

构建成功、且 `Package gate` 通过后，workflow 会自动：

1. **主镜像**命名成 `zwrt-<机型>-r<revision>.bin`，例如
   `zwrt-star_sg350h-r38715-9ee47aa83a.bin`。
   `revision` 就是固件自报的 `DISTRIB_REVISION`（源码提交数 + 短 SHA），
   `luci-app-fwupdate` 只认这种名字，详见 [## 14. 固件在线升级](#14-固件在线升级luci-app-fwupdate)。
   **这一份同时是「在线升级用的镜像」和「手动 sysupgrade 用的包」**，不再重复发一份长名字；
2. **RAM 预演镜像**命名成 `zwrt-<机型>-r<revision>-initramfs.itb`，例如
   `zwrt-star_sg350h-r38715-9ee47aa83a-initramfs.itb`（FIT + initrd，不写 flash）；
3. 生成 `SHA256SUMS`；
4. 以 `<机型>-<版本号>-<短SHA>-<时间戳>` 为 tag 创建 GitHub Release，把 `out/*` 作为**公开资产**上传；
5. 同时保留 Actions artifact（30 天）作为备份。

**不再发布的文件**（避免混淆和重复下载）：

| 不发布 | 原因 |
|---|---|
| `*-squashfs-sysupgrade.bin` 的副本 | 与主镜像字节完全相同，纯重复 |
| `rootfs.cpio.gz` | 中间产物，不能单独刷 |
| `*.manifest` | 内容就是 `packages-installed.txt` |
| 构建自带的 `sha256sums` | 记录的是改名前的文件名，对发布资产无意义（还会和 `SHA256SUMS` 撞名导致 HTTP 422） |

Release 资产公开可下、无需登录，建议用多线程（否则单连接常被 Azure 限到几十 KB/s）：

```bash
aria2c -x16 -s16 -k1M \
  -o sg350h.bin \
  "https://github.com/evil000/ZWRT/releases/download/<tag>/zwrt-star_sg350h-r38715-9ee47aa83a.bin"
```

> - 版本号取自 `include/version.mk` 的默认 release 号（当前 `25.12-SNAPSHOT`），取不到则兜底同值；
>   它和构建时间戳、源码 SHA 都写在 **Release tag** 和 **release notes** 里，不在资产文件名里。
> - 文件名前缀是 `zwrt-`（上游 `VERSION_DIST` 默认值已是 `ZWRT`；旧 `master` 时代的 `immortalwrt-` 前缀已不再出现）。
> - 发布需要 `contents: write`：核心 `build-zte-onu.yml` 与三个薄壳都已声明；若 fork 的 Actions 被组织策略限制写权限，会在 `Publish release` 步报错。
> - 每次构建都会新建 release/tag，旧的可在网页删除；若不想累积，可改成“每机型一个滚动 release + `gh release upload --clobber`”。
> - 手动刷机时文件名不需要 `-squashfs-sysupgrade` 后缀：`sysupgrade` / `validate_firmware_image`
>   按**内容**（tar 里的 `CONTROL` / `kernel` / `root`）校验，不看文件名。
>   但**外部脚本**若用 `*-squashfs-sysupgrade.bin` 通配找文件，要改成 `zwrt-<机型>-r*.bin`。

## 4. 默认装了什么（三层来源）

镜像里的包只有三个来源，只有后两层能操作：

| 层 | 内容 | 能不能取消 |
|---|---|---|
| **平台强制** | `target/linux/zte/image/Config.in` 的 `select PACKAGE_...`：`kmod-zte-npu`、`kmod-zte-fnoffload`、`zte-core`、`kmod-nf-flow`、`kmod-nft-offload`、`kmod-nft-compat`、`kmod-ipt-*`（core/conntrack/conntrack-extra/ipopt/ipset）、`kmod-nf-nat6`、`ipip/ip6-tunnel/sit/gre/gre6/vxlan`、`kmod-wireguard`、`kmod-ipsec*`、`kmod-nft-xfrm`、`nftables-json`、`ds-lite/6in4/6rd/gre/xfrm/wireguard-tools`、`zx-sec-ctl`、`kmod-tls`、`mtd/ubi-utils/nand-utils`、`npu-qos`、`sqm-npu-policy`、`kmod-zte-direct-ge`、`kmod-zte-npu-pon`、`zte-pon-tools`，以及 `luci-app-zte-sqm/-pon/-fwslot`（依赖 `luci-mod-admin-full`） | ❌ 改源码才能动 |
| **机型默认** | `ZTE_ONU_COMMON_PACKAGES`（`dnsmasq-full`、`ip-full`、`ip-bridge`、`mdio-tools`、`i2c-tools`、`kmod-usb-storage/-uas/-loop`、`openssh-sftp-server`、`luci-theme-bootstrap/-design`、`luci-i18n-zte-*-zh-cn` 等）+ 各机型的设备增量（G7615AV5 另带 MT7916 Wi-Fi 与 2.5G 交换机相关包，见下） | ✅ `-包名`（但 `-ubi-utils` 会让 `ZTE_SEPARATE_INITRAMFS` 变 n，initramfs 就没了） |
| **可选项** | `packages` 输入 | ✅ |

所以「默认空」= **不再默认塞 `luci-app-zte-iptv / luci-app-lxc / luci-app-prism`**；
`luci-app-zte-pon`、`luci-app-zte-sqm` 这些是 `Config.in` 强制项，仍然在。

例外：`luci-app-fwupdate` + `fwupdate`（固件在线升级）现在写进了三份 `config/<机型>.config`，
属于**基线自带**，不用再在 `packages` 里填（见 [## 14. 固件在线升级](#14-固件在线升级luci-app-fwupdate)）。

想更小一点，可以把 `packages` 填成这一行（去掉主题/中文语言包/USB 存储/sftp）：

```text
-luci-theme-design,-luci-i18n-zte-pon-zh-cn,-luci-i18n-zte-sqm-zh-cn,-kmod-usb-storage,-kmod-usb-storage-uas,-kmod-loop,-i2c-tools,-openssh-sftp-server
```

> 精简的上限有限：nft/ipt 兼容、WireGuard/IPsec、NPU 数据面这些强制项已经占了大头。
> 想让镜像明显变小，只能改 `Config.in`，那就不是“跟随上游”了。

### G7615AV5 的 Wi-Fi / 2.5G 说明

上游 `Device/zte_g7615av5` 现在默认带 `kmod-zte-zx279201`、`kmod-leds-zx279133-sr`、
`kmod-zte-mt7916-mtwifi`、`zte-mtwifi-support`、`luci-app-zte-mtwifi`：
MT7916 DBDC Wi-Fi 和 ZX279201A 2.5G 交换机默认就在镜像里（**真机可用性以实测为准，本文不做保证**）。
如果你不想用私有 mtwifi，可以尝试 `-kmod-zte-mt7916-mtwifi,-zte-mtwifi-support,-luci-app-zte-mtwifi`，但可能影响默认网络配置。

## 5. 这次到底装了什么：看这四个文件

每次构建的 artifact 里（以及本地 `bin/targets/zte/zx279133/`）都有：

| 文件 | 内容 | 可信度 |
|---|---|---|
| `packages-installed.txt` | 产物 `.manifest` 全文（`包名 - 版本`），**装进镜像的最终清单** | 最高 |
| `packages-requested.txt` | 这次 `packages` 输入解析后的请求列表 | — |
| `packages-missing.txt` | 请求了但 manifest 里没有的包；非空 → job 失败 | — |
| `packages-not-removed.txt` | 请求 `-取消` 但仍存在的包（被强制 select） | — |
| `packages-effective.txt` | `build.config` 里所有 `CONFIG_PACKAGE_*=y` | 中 |
| `build.config` | 本次最终 `.config`（含 `CONFIG_DEFAULT_*`） | 中 |
| `profiles.json` | 机型元数据的 `default_packages`（不含可选插件） | 参考 |

命令行核对：

```bash
# 装了什么（最终真相）
awk '{print $1}' packages-installed.txt | sort > /tmp/installed.txt
# 我要的装了吗
grep -E '^luci-app-zte-iptv$' /tmp/installed.txt
# 我要求取消的还在吗
grep -E '^(luci-theme-design|kmod-usb-storage)$' /tmp/installed.txt
```

构建里还有三道闸：

1. `make defconfig` 后逐个检查请求的包是否 `CONFIG_PACKAGE_x=y`，没选中直接失败；
2. 构建后逐个在 **manifest** 里查找，缺一个就 `ERROR: ... 在产物 manifest 里不存在`；
3. `-取消` 的包如果仍被强制选中，只记进 `packages-not-removed.txt` 并打印告警（不失败）。

第 2 道闸就是用来兜住历史上 `luci-app-lxc` 那种「配置显示 y、镜像里却没有」的情况。

### 完整插件清单在源码里的位置

| 想看什么 | 文件 / 目录 |
|---|---|
| 平台强制装、删不掉的包 | `target/linux/zte/image/Config.in`（`select PACKAGE_...`） |
| 机型默认包（`ZTE_ONU_COMMON_PACKAGES` + `DEVICE_PACKAGES`） | `target/linux/zte/image/pon-onus.mk`、`target/linux/zte/image/boards/community/*.mk` |
| 仓库自带的 ZTE 应用 | `package/zte/`、`package/utils/`、`package/fxfall/` |
| 所有可选的 feed 包 | `package/feeds/luci/`、`package/feeds/packages/`、`package/feeds/routing/`、`package/feeds/telephony/` |
| feed 固定在哪个提交 | `feeds.conf.default`（4 个 `^<commit>` pin） |

本地想看「到底有哪些插件可加」，先在仓库根执行一次 feeds（只需一次）：

```bash
cd ZWRT
./scripts/feeds update -a
./scripts/feeds install -a

# LuCI 应用全名单（写进 packages 时去掉 luci-app- 之外什么都不用改）
./scripts/feeds list -r luci-app-
# 按关键字搜（名字+描述）
./scripts/feeds search iptv
# 某个包在哪个 feed/目录、依赖什么
cat package/feeds/luci/applications/luci-app-fwupdate/Makefile
```

图形化看依赖和能不能选（推荐）：`make menuconfig`，进去按 `/` 搜包名，会显示它被谁依赖、和哪个选项互斥。
菜单里勾过的项会写进 `.config`，和 workflow 生成的是同一种东西。

## 6. 按需加插件

`packages` 里写包名，不要带 `CONFIG_PACKAGE_` 前缀：

```text
luci-app-zte-iptv,luci-app-fwupdate,fwupdate,luci-app-prism,luci-app-flowproxy
```

- `luci-app-prism` 在 `package/fxfall`，依赖 `kmod-npu-tun`、`nftables-json`，平台已强制选中，增量小；
- `luci-app-fwupdate` + `fwupdate` 是仓库自带固件更新页；
- `luci-app-lxc` 会拉整套 LXC（`lxc`、`lxc-attach`、`lxc-console`、`liblxc`、`rpcd-mod-lxc` 等），编译更慢、占盘更多，建议按需；
- `dae`、`mcfast` 依赖 bpf-headers + clang/LLVM，第一次不建议加。

中文界面按 LuCI 约定：`luci-i18n-<应用名去掉 luci-app- 前缀>-zh-cn`，且源码里要有 `po/zh_Hans`。

第三方源：`extra_feeds` 填一行，例如

```text
src-git lucky https://github.com/gdy666/luci-app-lucky.git
```

再在 `packages` 填 `luci-app-lucky,luci-i18n-lucky-zh-cn`。
第三方 feed 的代码会在构建时执行并进固件，只加你信任的源。

> 每次编译都要带同一批插件时，别在表单里一遍遍敲：
> 改 `sync-upstream.yml` 顶部的 `DEFAULT_PACKAGES` / `DEFAULT_EXTRA_FEEDS`，
> 定时编译和同步编译都会用它们，见 [## 15.1 编译参数](#151-编译参数packages--extra_feeds)。

> feed 名不能带连字符：`scripts/feeds` 的解析正则只接受 `\w+`（字母数字下划线），
> 所以 `src-git zte-mesh …` 会被当成非法行，要写成 `src-git zte_mesh …`。

### 例：zte-mesh（中兴组网控制器）

`cnleen9/luci-app-zte-mesh` 提供三个 `arch:all` 的包：

```text
packages    : zte-mesh,luci-app-zte-mesh,luci-i18n-zte-mesh-zh-cn
extra_feeds : src-git zte_mesh https://github.com/cnleen9/luci-app-zte-mesh.git
```

要点：

- `zte-mesh` 里带原厂 **ARM32 (armv7)** multiapd 运行时，aarch64 上要靠内核 `CONFIG_COMPAT` 跑。
  ZWRT 的 `target/linux/zte/zx279133/config-7.3` 已带 `CONFIG_COMPAT=y` + `CONFIG_SYSVIPC_COMPAT=y`，
  所以**不用**额外塞 `qemu-arm-static`（那份 10.7 MB）；没开 COMPAT 的固件才需要模拟器。
- 它的 `Build/Compile` 要调用 feed 仓库根上的 `tools/build/launcher-arches.sh`。
  `feeds install` 只把包目录挂进 `package/feeds/<feed>/`，包内算不到仓库根，
  所以核心 workflow 里有一步 `Detect feed build scripts`，把 `ZTE_MESH_LAUNCHER_BUILD`
  指向 `feeds/<feed>/tools/build/launcher-arches.sh`（该变量在包 Makefile 里是 `?=`，环境变量优先）。
  **换别的 feed 时同理**：只要它的包引用了 feed 仓库根上的脚本，这一步会自动认出来。
- 体积：安装后约 10 MiB（apk 5.1 MB），root 镜像大约 +4.5 MB；三机型 flash 都够。
- 三个包是一套（`luci-app-zte-mesh` 依赖 `zte-mesh`），要中文界面还得单独加 i18n 包。
- 仓库地址：`cnleen9/luci-app-zte-mesh` 是活的（`Leenshady/luci-app-zte-mesh` 会重定向到它）；
  他们文档里的 `cnjn/zte-mesh` 是旧 fork，别用。想固定版本就在 URL 后加 `^<40 位 sha>`。

想固定带上、不依赖输入框，就直接写进 `config/<机型>.config`（下面两行已经在里面了）：

```conf
CONFIG_PACKAGE_luci-app-fwupdate=y
CONFIG_PACKAGE_fwupdate=y
```

在线升级的完整说明见 [## 14. 固件在线升级](#14-固件在线升级luci-app-fwupdate)。

### 建议加什么（按必要性）

| 档位 | 包 | 说明 |
|---|---|---|
| **什么都不用填** | 平台强制 + 机型默认 | 已经是可用固件：LuCI、`dnsmasq-full`、`firewall4`、`dropbear`、`uhttpd`、PON 工具与 NPU/SQM 界面全在 |
| **建议加（日常最实用）** | `luci-app-fwupdate,fwupdate` | 网页里检查/上传固件更新，体积小、依赖少，推荐每台都带 |
| 建议加（G7615AV5） | `luci-app-prism` | NPU/SQM 调优界面；`nftables-json`、`ip-full` 平台已带，只多编一个 `kmod-npu-tun`，增量不大 |
| 按需 | `luci-app-zte-iptv,luci-i18n-zte-iptv-zh-cn` | 真的看 IPTV / 组播才加 |
| 按需 | `luci-app-lxc` | 想跑容器才加；512MB 内存 + 共享 UBI 偏紧，建议同时插 USB 盘 |
| 不建议第一次就加 | `dae`、`mcfast`、第三方主题 | 依赖 bpf-headers + clang/LLVM，编译时间和内存占用都明显上升 |

对应到三个机型都一样的写法（把这一行填进 `packages`）：

```text
luci-app-fwupdate,fwupdate,luci-app-prism
```

G7615AV5 想更小、且不需要 IPTV/中文语言包时：

```text
-luci-theme-design,-luci-i18n-zte-pon-zh-cn,-luci-i18n-zte-sqm-zh-cn,-kmod-usb-storage,-kmod-usb-storage-uas,-kmod-loop,-i2c-tools,-openssh-sftp-server
```

（`-` 开头是取消机型默认包；被 `Config.in` 强制 select 的取消不掉，会在 `packages-not-removed.txt` 里列出来。）

### LXC 是什么 / 以前的坑

LXC（Linux Containers）是共享宿主内核的系统级容器，能跑 Debian/Alpine 这类完整用户态，
`luci-app-lxc` 是 LuCI 前端 + `lxc-create/start/attach` 工具。
它需要内核 cgroups/namespaces/memcg 和 veth/macvlan，对应 config 里已经写好的
`CONFIG_LXC_KERNEL_OPTIONS=y`、`CONFIG_LXC_NETWORKING=y`（没选 `luci-app-lxc` 时会被 defconfig 丢弃，无副作用）。

历史坑：ZWRT 在 `package/utils/luci-app-lxc` 自带一份改过的版本，luci feed 里还有一份同名包。
两份同名包同时在树里时 Kconfig 会**静默丢掉** `CONFIG_PACKAGE_luci-app-lxc`——镜像编得出来，但 LXC 没进去。
核心现在固定执行 `./scripts/feeds uninstall luci-app-lxc` 并校验 feed 副本已删除；
手工编译要照做，否则会再次复现。

## 7. 构建流程（核心实际做什么）

1. `actions/checkout@v4`；
2. `jlumbroso/free-disk-space`（固定 commit，避免 `@main` 漂移）；
3. 安装 OpenWrt 编译依赖；
4. **预检（1 分钟内失败）**：`kernel_format` / `kernel_limit_kb` 合法性、`config/<机型>.config` 存在、
   上游是否还有 `define Device/<设备>`；再递归解析 `$(Device/<父模板>)` 继承链算出实际
   `KERNEL_SIZE`，与薄壳传入的 `kernel_limit_kb` 不一致就报错（上游改上限时立刻发现）；
5. 缓存 `dl/`（key 含 `feeds.conf.default` 的 hash，feed pin 变了自动失效）和 `.ccache`；
6. `cp feeds.conf.default feeds.conf` + 追加 `extra_feeds` → `feeds update/install -a`
   → `feeds uninstall luci-app-lxc` + 校验；
7. 复制 `config/<机型>.config` 为 `.config`，追加 `extra_config` 和 `packages`
   （`-包名` → `CONFIG_PACKAGE_x=n`），`make defconfig`；
8. 检查机型 profile 生效 + 请求的包是否被选中；
9. `make download` → `make -j`（日志 `build.log`）；
10. **参数化校验产物**（`kernel_format` 决定规则，见下）；
11. **包清单盘点**（manifest → `packages-*.txt`）；
12. 收集产物 → 上传 build log → 上传固件 → **包闸**（`packages-missing.txt` 非空则失败）。

产物（artifact 名分别为 `immortalwrt-zte-g7615av5` / `immortalwrt-star-sg350h` / `immortalwrt-zte-f7005mv3`，
这是 workflow 里的固定标签，与固件文件名前缀无关；`master` 上产出的固件文件名前缀是 `zwrt-`）：

```text
zwrt-<device>-r<rev>.bin            # 主固件：tar（CONTROL + kernel + root），在线升级 + 手动 sysupgrade 共用
zwrt-<device>-r<rev>-initramfs.itb  # FIT + initrd，可做 RAM 启动预演
profiles.json / *.buildinfo / SHA256SUMS
build.config / packages-*.txt
```

> `<rev>` = 固件自报的 `DISTRIB_REVISION`（如 `r38715-9ee47aa83a`）。
> `bin/targets/zte/zx279133/` 下的**构建原名**（`*-squashfs-sysupgrade.bin`、`*-initramfs.itb`、
> `*.manifest`、`rootfs.cpio.gz`、构建自带 `sha256sums`）保持不变，只是发布时换了名字或不发布，
> 详见 [## 3.1](#31-产物命名与-release自动发布)。

### 两种 kernel 格式

| `kernel_format` | tar 里的 `kernel` | 上限 | 机型 |
|---|---|---|---|
| `bare-fit` | 偏移 0 就是 FIT `d00dfeed` | 16384 KiB | G7615AV5、F7005MV3 |
| `vendor-slot` | `99999999 44444444 55555555 aaaaaaaa` 槽头，FIT 在 `0x1E0`，`rootfs_size=0`，`fit_ofs=0x1E0` | 32256 KiB | SG350H |

两者的 `root` 都必须是 squashfs（`hsqs`）；`CONTROL` 的 `BOARD=` 必须等于薄壳里的 `board`；
还要求存在 `*initramfs.itb`（因为 config 里保留了 `CONFIG_TARGET_ROOTFS_INITRAMFS=y`）。

## 8. 三机型速查

| 项 | G7615AV5 | SG350H | F7005MV3 |
|---|---|---|---|
| 设备 symbol | `zte_g7615av5` | `star_sg350h` | `zte_f7005mv3` |
| 设备定义位置 | `image/boards/community/zte_g7615av5.mk` | `image/pon-onus.mk` | `image/pon-onus.mk` |
| 继承模板 | `zte-xgpon-onu-nand-ubi` | `zte-xgpon-onu-zxboot-ubi` | `zte-xgpon-onu-nand-ubi` |
| kernel 格式 | `bare-fit` | `vendor-slot` | `bare-fit` |
| kernel 上限 | 16384 KiB | 32256 KiB | 16384 KiB |
| 写盘 | `kernel` `0x1700000` 16MiB + `ubi` `0x2700000` 217MiB | `kernel1` `0x2200000` 32MiB + shared UBI | `kernel` `0x700000` 16MiB + `ubi` `0x1700000` 233MiB |
| 升级脚本 | `CI_KERNPART=none` + `nand_do_upgrade` | 同左（纯 FIT 槽） | `CI_KERNPART=kernel` + `CI_UBIPART=ubi` |
| A/B 回落 | 无 | 无 | 无 |

共同点：`u-boot`、`others`、`parameter tags` 等厂商区不动；`ubi` 会被重新格式化，
原厂 Web/回落数据随之消失；都是**单程覆盖**。

## 9. 刷机风险（与 workflow 无关的部分）

这个仓库只保证「编出来的镜像格式正确、产物齐全」，不改变刷写风险：

- 上电前先接 TTL，保留/演练 U-Boot 的 TFTP 恢复路径；
- 确认 mtd 全备份可读（G7615AV5 的 `wlan` 里还有 192 KiB JFFS2 的 MT7916 caldata，丢了 Wi-Fi 校准就没了）；
- `initramfs.itb` 只是**不写 flash 的 RAM 预演**，取决于原厂 zxboot 是否开放命令，不能替代备份；
- U-Boot 环境/坏块表坏了就只剩编程器（SPI-NAND）这一条路。

**没接 TTL、没核对备份、没准备恢复镜像时，不要直接 `sysupgrade`。**

## 10. 长期跟随上游

- 逻辑只有一份：上游改镜像格式、改校验点，只改 `build-zte-onu.yml`；
- 硬件常量只在薄壳：改机型/上限/格式只动那个十几行文件；
- 预检会在机型被改名/搬走、`KERNEL_SIZE` 变化时第一时间失败；
- feeds 从仓库 `feeds.conf.default` 读，pin 变了 `dl` 缓存自动换 key，不用手改；
- 上游 `.github/workflows/zwrt-ci-gate.yml` 只在**推到 `master`** 或对 `master` 的 PR、且触及 `target/linux/zte/**` 等路径时跑；
  上游 `next` 已删除，本仓库 `next` 仅作归档不再同步。我们的文件不会触发它。
- 上游默认分支是 `master`，同步请针对 `master` 操作，别在主页面点 “Sync fork” 的 *Discard commits*；
- 想彻底自动化，用 `sync-upstream.yml`（定时合并上游 + 自动编译），见 [## 15. 定时同步上游 + 自动编译](#15-定时同步上游--自动编译)。

## 11. 常见失败

| 现象 | 处理 |
|---|---|
| `kernel_format 只能是 bare-fit 或 vendor-slot` | 检查薄壳 `with:` 块 |
| `配置文件不存在: config/xxx.config` | 该机型 config 没提交 |
| `upstream 里找不到 define Device/xxx` | 上游改名/搬走了设备定义，核对 `target/linux/zte/image` |
| `KERNEL_SIZE 改变了：上游 Nk，workflow 传入 Mk` | 改薄壳的 `kernel_limit_kb` |
| `profile 未生效` | 仓库没同步到含该机型的分支（`master`），先 `git fetch origin && git merge --ff-only origin/master` |
| `请求的包未被选中` | 包名错、feed 缺，或与仓库自带包重名（如 `luci-app-lxc`） |
| `kernel 超过分区上限` / `kernel 不是裸 FIT` / `槽头 rootfs_size != 0` | 设备模板或 config 被改，立刻停下 |
| `在产物 manifest 里不存在` | 构建成功但没装进去（同名包冲突 / 被 defconfig 丢弃），看 `packages-missing.txt` |
| `无法得到合法的固件 revision` | 浅克隆导致 `getver.sh` 数不出提交数。核心已改 `fetch-depth: 0`；仍失败说明当前分支没有上游跟踪分支，检查 `git branch --set-upstream-to=origin/master` |
| `version.buildinfo 不是合法 revision` | 同上，或构建时源码树被改动；`version.buildinfo` 必须与构建前算出的 revision 一致 |
| LuCI 里看不到更新提示 | 先看 Release 里有没有 `zwrt-<机型>-r<rev>.bin`；再看路由器的 `/etc/config/fwupdate` 里 `repo` / `asset_match` 对不对；最后点一次「立即检查」 |
| 同步工作流没触发任何编译 | 上游没新提交且 `force=false`（定时任务默认如此）→ 只同步不编译；手动 Run workflow 时 `force` 默认已改成 `true`，仍不编译就检查 `build` 是否为 false、`devices` 是否写错机型名 |
| OOM / 超时 | `make_jobs` 设 2 或 3，减少插件，或用 self-hosted runner |
| 找不到某个旧 Release 了 | 被自动清理删掉了：每个机型只保留最新 3 个（`cleanup-releases.yml`）。要看更早的版本，改 `keep` 或临时关掉定时清理 |

## 12. 历史审核记录（2026-12-01，run 46676727445）

`immortalwrt-zte-g7615av5.zip`（当时默认 5 个插件版本）核对结果，留作回归基线：

| 项目 | 结果 |
|---|---|
| `sha256sums` | 包内 7 个文件全部 OK（`rootfs.cpio.gz` 在 checksums 里但未被 workflow 收集，已补 `*.cpio.gz`） |
| sysupgrade.bin | 15,339,799 字节，`CONTROL=BOARD=zte_g7615av5`，成员 `CONTROL/kernel/root` 齐全 |
| `kernel` | 7,256,144 字节（< 16MiB），magic `d00dfeed`（裸 FIT）✅ |
| `root` | 8,070,144 字节，magic `hsqs` ✅ |
| `initramfs.itb` | 14,772,528 字节，magic `d00dfeed` ✅ |
| `.manifest` | 250 行；`fwupdate`、`luci-app-fwupdate`、`luci-app-zte-iptv`、`luci-app-prism`、`luci-app-zte-pon`、`luci-app-zte-sqm` 均在 |
| `luci-app-lxc` | ❌ 缺失（无任何 `lxc-*` 符号），根因是同名包冲突，已由 `feeds uninstall` + manifest 闸修复 |

SG350H 真实产物（1.4.0 测试版）：`kernel` 7,284,816 字节（槽头 + `0x1E0` 处 FIT、`rootfs_size=0`），
`root` 20,669,440 字节（`hsqs`），`CONTROL=star_sg350h`，作为 `vendor-slot` 基线。

## 13. 从 master 迁到 next（2026-12）

> **历史记录**：上游 `fxfall/ZWRT` 已于 2027-01 取消 `next` 分支并改写 `master` 历史，本仓库已切回 `master`，`next` 仅作归档保留。当前做法见 [第 17 节](#17-从-next-切回-master2027-01)。

### 为什么当初 `next` 加不进来

GitHub 的 fork **只复制建 fork 那一刻存在的分支**，之后上游新建的分支不会自动出现；
`evil000/ZWRT` 是早先 fork 的，所以只有 `master`，`next` 需要手动建。

### 网页上建分支（最省事）

1. `https://github.com/evil000/ZWRT/branches` → **New branch**
2. 名称填 `next`，**Source 选 `fxfall/ZWRT` 的 `next`**（不是自己 fork 的 master）
3. `Create new branch` —— 建出来的分支与上游同一个提交，`Sync fork` 从此可用
4. `Settings → General → Default branch` 切到 `next`

### 叠加本套文件

上游 `next` 里这 8 个路径全都不存在，因此叠加**不会冲突**：

```bash
cd /Volumes/HikData/workspace/Github/ZWRT
git fetch origin
git switch next                     # 若还没有：git switch -c next upstream/next
git checkout origin/master -- \
  .github/workflows/build-zte-onu.yml \
  .github/workflows/build-g7615av5.yml .github/workflows/build-sg350h.yml .github/workflows/build-f7005mv3.yml \
  config/g7615av5.config config/sg350h.config config/f7005mv3.config build-README.md
git commit -m "ci: ZTE ONU build core + g7615av5/sg350h/f7005mv3 shells (on next)"
git push origin next
```

不要 `git cherry-pick` master 上那个构建提交：里面的 `build-sg350h.yml` / `build-g7615av5.yml` 是「修改」补丁，
而上游 `next` 里没有这两个文件，会应用失败。`checkout -- <路径>` 直接落内容最稳。

### 以后同步上游

两种都可以，**只在这个分支上操作**：

```bash
# 方式一：merge（不改写历史，适合多人共用）
git switch next
git fetch upstream
git merge upstream/next
git push origin next

# 方式二：rebase（历史最干净，只有一个本地提交）
git switch next
git fetch upstream
git rebase upstream/next
git push --force-with-lease origin next
```

网页 `/branches` 里对 `next` 点 **Sync fork → Update branch** 等价于 merge；如果它提供 **Discard commits**，别点。

### 迁到 next 后必须知道的三处差异

| 项 | master（旧） | next（新） |
|---|---|---|
| 固件文件名前缀 | `immortalwrt-` | **`zwrt-`**（`VERSION_DIST` 默认值从 `ImmortalWrt` 改成 `ZWRT`） |
| 内核基线 | Linux 7.3.7 | Linux 7.3.8 |
| 平台包 | `zte-core` 单包 | `zte-core` / `zte-client-limits` / `zte-wan-ports` / `npu-qos` / `sqm-npu-policy` / `zte-pon-tools` / `zte-fwslot` |

产物校验用的是 `*squashfs-sysupgrade.bin` 通配，前缀变化**不影响**任何闸；
只有文档示例和 `artifact 名` 需要心里有数。三个机型定义（`star_sg350h` / `zte_f7005mv3` / `zte_g7615av5`）
在 `next` 上位置和 `KERNEL_SIZE`（32256 / 16384 / 16384 KiB）都没变，预检不用改。

**换基线就等于换内核**：`next` 编出来的包不要直接拿去刷现网机器，先 `sysupgrade -T` + 实机预演。

## 14. 固件在线升级（luci-app-fwupdate）

三份 `config/*.config` 默认已经带上 `luci-app-fwupdate` + `fwupdate`（两个包都很小），
所以新编译的固件在 LuCI 里就有「系统 → 固件更新」这一页。

### 14.1 它凭什么判断"有没有新版本"

1. **固件自报版本号**：`/etc/openwrt_release` 里的 `DISTRIB_REVISION`，形如
   `r38714-a43dffdec3`。`r` 后面的数字 = 这次构建的源码树里有多少个提交，
   数字越大越新；后面是提交短 SHA。
2. **去 GitHub 找 Release**：`https://api.github.com/repos/evil000/ZWRT/releases`，
   从最新往下找，找**第一个**带镜像、且镜像名里含本机型名的那个。
3. **镜像名必须以 `-<revision>.bin` 结尾**（上游 `fwupdate.uc` 的正则
   `-(r[0-9]+(\+[0-9]+)?-[0-9a-f]+)\.bin$`），例如
   `zwrt-zte_g7615av5-r38714-a43dffdec3.bin` —— 这就是 Release 里的**主镜像**（在线升级和手动刷机共用这一份）。
4. **比数字**：Release 里的 `r` 数字 > 固件自己的数字 → 状态变 `available`，
   LuCI 概览页出现 "A new firmware has been released"，固件更新页出现"下载并安装"按钮。

### 14.2 从"编译"到"页面提示更新"的完整链路

```text
上游 fxfall/ZWRT 有新提交
   ↓  定时任务 sync-upstream.yml（或你手动 Sync fork / 合并）
本仓库 master 变新（提交数 +N）
   ↓  Actions: Build ... （手动 workflow_dispatch，或定时任务自动 dispatch）
编译完成 → 发一个 Release：<机型>-<版本>-<SHA>-<时间>
   资产里的主镜像 zwrt-<机型>-r<新提交数>-<新SHA>.bin   ← 在线升级认的就是这一份
   ↓
路由器上的 fwupdate 守护进程去查（每天一次，开机 5~15 分钟后第一次；也可手动点"立即检查"）
   ↓ 查到 Release 的 revision 数字比本机大
LuCI 概览页弹提示 → 系统 → 固件更新 → "下载并安装"
   ↓ 下载（按 GitHub 发布的 sha256 校验）→ sysupgrade --test 预检 → sysupgrade 安装 → 重启
```

**必须两步都做完，页面才会有提示：**

| 步骤 | 没做会怎样 |
|---|---|
| ① 同步上游（`master` 变新） | Release 还是旧的，版本号不变，页面永远显示"已是最新" |
| ② 编译并发布 Release | **页面不会有任何更新提示** —— 没有新 Release，路由器查不到新的 revision |
| ③ 路由器查一次 | Release 有了，但页面仍显示上次查的结果；去「系统 → 固件更新」点**立即检查**即可 |

补充：

- **同一个源码重复编译不会提示升级**：revision 数字一样，页面显示"已是最新"。
  每同步一次上游（哪怕上游只多一个无关提交）数字都会变，所以自动流程下每次都有"新版本"。
- **升级默认保留配置**：弹窗里 "Keep settings and retain the current configuration"
  默认是勾上的，勾着走 `sysupgrade <image>`（**不加 `-n`**），配置、密码、宽带设置都保留。
  **不要手动取消这个勾选**。
- 升级前会先 `sysupgrade --test` 预检，镜像不匹配会直接报错，不会刷坏。

### 14.3 路由器上的设置

首次启动时，CI 生成的 `/etc/uci-defaults/99-fwupdate-repo` 会写好 `/etc/config/fwupdate`：

```text
option repo 'evil000/ZWRT'          # 去哪个仓库找 Release
option asset_match 'zte_g7615av5'   # 只认本机型的镜像（一仓三机型时必需）
option auto_check '1'               # 每天自动查一次
```

也可以在 LuCI → 系统 → 固件更新 → 设置里改：

| 项 | 说明 |
|---|---|
| Check automatically | 关掉就只在你点"立即检查"时查 |
| GitHub repository | 包里默认是 `cnjn/immortalwrt`，**必须改成 `evil000/ZWRT`** |
| Device name in the image file | 一仓多机型时填机型名：`zte_g7615av5` / `star_sg350h` / `zte_f7005mv3` |
| Download mirror | 下载前缀，如 `https://ghfast.top/`；sha256 仍按 GitHub 发布的摘要校验 |
| Proxy | HTTP 代理，例 `http://192.168.5.2:7890`（国内访问 GitHub API 慢/失败时填） |

命令行排查：

```bash
fwupdate status     # 现在是什么状态（JSON）
fwupdate check      # 立刻去 GitHub 查一次
fwupdate download   # 只下载并校验，不安装
fwupdate verify     # sysupgrade --test 预检
```

### 14.4 为此做的三处改动（都在上游之外，风险可控）

| 改动 | 为什么必须改 |
|---|---|
| `actions/checkout` 改 `fetch-depth: 0`，构建前算出 revision 并写进源码根的 `version` 文件 | 浅克隆会让 `scripts/getver.sh` 算出 `r0-<hash>`，提交数恒为 0，永远判断不出新版本（官方教程里的 `clone --depth=1` 也有这个问题） |
| Release 的主镜像命名成 `zwrt-<机型>-r<rev>.bin` | fwupdate 只认 `-<revision>.bin` 结尾的资产，`-squashfs-sysupgrade.bin` 它匹配不上；这一份同时用于在线升级和手动刷机，不重复发两份 |
| `package/utils/fwupdate/files/fwupdate.uc` 增加 `asset_match` 选项 | GitHub 的 `releases/latest` 不分机型，三机型共用一个仓库时会拿到别的机型的 Release；设了 `asset_match` 后会从新到旧逐个找本机型的镜像 |

> `asset_match` 是我们给上游 `fwupdate` 加的**小改动**（上游本身没有）。
> 上游哪天自己改了这个文件，合并时留意一下这一段即可，冲突面很小。

## 15. 定时同步上游 + 自动编译

GitHub 网页上的 **"Sync fork" 按钮只能手动点**，GitHub 没有官方的"定时同步 fork"开关。
我们自己加了一个定时工作流 `.github/workflows/sync-upstream.yml` 来做同样的事：

| 项 | 值 |
|---|---|
| 触发 | 每周一 UTC 20:00（北京时间周一 04:00）；也可以在 Actions 里手动 Run workflow |
| 同步 | 拉 `upstream/master` → 没有新提交就跳过合并 → 有新提交就 `git merge --no-ff upstream/master` 并推回 `master` |
| 编译 | 合并成功（或 `force=true`）后自动 dispatch 选中的机型 build 工作流，编译完自动发 Release |
| 参数 | 手动运行可选：编哪几台（`devices`）、上游没变也编（`force`，默认开）、只同步不编译（`build=false`）、插件与 feed（`packages` / `extra_feeds` / `make_jobs` / `extra_config`） |

> 编译前（北京时间周一 02:30）还有一步 **Release 自动清理**，每个机型只保留最新 3 个 Release，
> 详见 [## 16. 自动清理旧 Release](#16-自动清理旧-release)。

### 15.1 编译参数（packages / extra_feeds）

**预设位置**：`.github/workflows/sync-upstream.yml` 顶部的 `env:`，两行：

```yaml
env:
  DEFAULT_PACKAGES: "luci-app-ttyd,luci-app-openclash,luci-app-prism,luci-app-lumen,luci-app-zte-mesh,luci-app-flowproxy"
  DEFAULT_EXTRA_FEEDS: ""
```

改这两行 = 改"以后每次编译都装什么"，定时任务和手动运行都按它来。

**取值规则**（表单里填什么就用什么）：

| 表单填的值 | 实际用的 |
|---|---|
| 留空 | 用 `DEFAULT_PACKAGES` / `DEFAULT_EXTRA_FEEDS`（定时任务只有这一条路） |
| `none` | 明确不装额外插件 / 不加额外 feed（要"裸包"基线时用） |
| 具体内容 | 用你填的 |

**写法速查**（细节见 [## 6. 按需加插件](#6-按需加插件)）：

- `packages`：逗号分隔、包名不带 `CONFIG_PACKAGE_` 前缀、`-包名` 表示取消默认包；
- `extra_feeds`：每条 `src-git <feed名> <url>`，多条用 `;` 分隔；**feed 名只能用字母数字下划线**
  （`src-git zte-mesh …` 是非法的，要写 `src-git zte_mesh …`）；可加 `^<sha>` 固定版本；
- **三个机型共用同一份 `packages`**：某个包在某机型上不存在时，`make defconfig` 阶段会直接报错
  并点名，不会悄悄漏装；机型差异用 `config/<机型>.config` 或单独编那台来处理；
- 传进去的包最终会被盘点：Release 里有 `packages-installed.txt`（镜像里真正装了什么）、
  `packages-requested.txt`（这次请求了什么）、`packages-missing.txt`（请求了但没有 → 构建失败）。

**三条路怎么选**：

| 场景 | 在哪设 |
|---|---|
| 定时编译 / 一键同步编译 | `sync-upstream.yml` 顶部 `DEFAULT_*` |
| 临时编一次、参数不一样 | Actions → **Sync upstream and rebuild** → Run workflow 表单 |
| 只编一台 | Actions → **Build ImmortalWrt (STAR SG350H)** 等 → Run workflow，填同样的 `packages` / `extra_feeds` |

要点：

- 定时任务跑在**默认分支**上，本仓库默认分支是 `master` ✓；
- GitHub 的定时任务在仓库 60 天没有任何活动后会被自动停用；高峰期也可能延迟最多约 1 小时；
- 用 `GITHUB_TOKEN` 推送**不会**触发仓库里其它 workflow（GitHub 的防递归机制），
  所以编译是脚本里显式 dispatch 的，不是靠 push 顺带触发；
- 手动 Run workflow 默认 `force=true`：上游没新提交也会照编（想只同步不编译就把 `build` 改成 false）；
- 合并冲突时 workflow 会失败并提示，需要本地 `git merge upstream/master` 手工解决；
- 想关掉定时编译：删掉 `sync-upstream.yml` 里的 `schedule:` 段，或把 `build` 默认改成 `false`；
- 等价的手动做法：网页 `/branches` 对 `master` 点 **Sync fork → Update branch**，
  然后去 Actions 手动 Run workflow 编译。

## 16. 自动清理旧 Release

每次编译都会发一个 Release（每个 Release 里是一整套固件资产 + 插件清单，几十到上百 MiB）。
不清理的话仓库会越攒越多。`.github/workflows/cleanup-releases.yml` 负责这件事。

| 项 | 值 |
|---|---|
| 触发 | 每周一 UTC 18:30（北京时间周一 02:30），在同步编译（北京时间周一 04:00）之前；也可以手动 Run workflow |
| 规则 | 按机型分组（tag 前缀 `<机型>-`），**每个机型保留最新 3 个非保护 Release**，其余整个删掉（Release + 全部资产 + 对应 git tag）；`PROTECTED_TAGS` 里的 Next 最终版 Release 永久保留且不占名额 |
| 输出 | 日志里按机型列出「保留[受保护] / 保留 / 待删 / 可释放空间」；真正删除时在运行摘要里写「已删除 / 失败」清单 |

### 16.1 手动运行

Actions → **Cleanup old releases** → **Run workflow**：

| 输入 | 默认 | 说明 |
|---|---|---|
| `dry_run` | 不勾选 | **不勾选 = 直接清理**；勾上 = 只预览打印清单，不删、不写删除记录 |
| `keep` | `3` | 每个机型保留几个（仅计非保护 Release；Next 最终版另算） |
| `device` | 留空 | 只清某台（`zte_g7615av5` / `star_sg350h` / `zte_f7005mv3`）；留空 = 三台都清 |

定时任务没有表单输入，一律**实际清理**（`keep=3`、三台都清）。

### 16.2 要点

- **"已删除"记录只在真正删除时写**：预览模式只打印清单，运行摘要里不会有删除记录；
- **Next 最终版永久保留**：`cleanup-releases.yml` 顶部 `PROTECTED_TAGS` 固定列出 3 个机型 `next` 最后一批 Release（`608bad28` 批次），永不删除、也不占用 `keep` 名额（每个机型最终保留 3 个 master + 1 个 Next 最终版）；
- **GitHub 标记为 Latest 的 Release 永不删除**：万一它被人工挪到保留窗口之外，只打 warning 跳过；
- **draft（草稿）Release 不参与统计，也不会被删**；
- 删除用 REST API（`DELETE /repos/{repo}/releases/{id}` + `DELETE /repos/{repo}/git/refs/tags/{tag}`），所以**对应的 git tag 一起消失**；
- 某条删除失败不影响其余条目，最后统一列出失败项并让 job 以失败状态结束；
- **加新机型时改两处**：`cleanup-releases.yml` 顶部的 `DEVICES` 列表，和 `sync-upstream.yml` 的机型映射；
- 时序提醒：清理跑在编译**之前**，所以清理完是 3 个旧版，编译完会变成 4 个（新的那台 + 3 个旧的），
  到下周清理再回到 3 个。这是"先清理后编译"的预期结果。

### 16.3 想临时多留几个

改 `keep` 输入即可（`keep=5` 就每台留 5 个），不用改代码；
想长期改默认值就编辑 `cleanup-releases.yml` 里 `workflow_dispatch` 的 `keep` 默认值。


## 17. 从 next 切回 master（2027-01）

2027-01 上游 `fxfall/ZWRT` 删除了 `next` 分支，并把 `master` 改写成唯一的 ZWRT v3.0 主线（历史被改写后强推）。
本仓库做了以下切换，`next` 分支保留作归档、不再同步：

1. 本地 `git fetch upstream --prune` 后，把 `master` 重置到 `upstream/master`（上游历史已改写，不能 merge 旧 master）。
2. 从 `origin/next` 最新提交把 CI 覆盖文件重新叠到 `master`：
   - `.github/workflows/build-zte-onu.yml`、`build-{sg350h,g7615av5,f7005mv3}.yml`
   - `.github/workflows/sync-upstream.yml`（所有分支引用改成 `master`）
   - `.github/workflows/cleanup-releases.yml`
   - `config/{sg350h,g7615av5,f7005mv3}.config`、`build-README.md`
   - `zwrt-ci-gate.yml` 与 `issue-auto-close-resolved.yml` 使用上游新版，不覆盖
3. `fwupdate` 的 `asset_match` 补丁重新移植到上游新版 `fwupdate.uc` 上（`fwupdate.uc` / `fwupdate.config` / `luci-app-fwupdate` 的 JS 表单）。
4. 仓库默认分支改回 `master`，`git push --force-with-lease origin master`。
5. 注意 revision 计数：切换时 `upstream/master` 自 `ee53a240` 起的提交数略小于旧 `next` 最新构建
   （例如旧 next 最新版为 `r39376`，新 master 起始约 `r39307`），已刷旧 next 最新版的设备在 master 提交数追上之前
   不会收到在线升级提示，手动 `sysupgrade` 即可；旧版 `r387xx` 设备不受影响。
