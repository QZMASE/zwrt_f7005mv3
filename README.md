# ZWRT 自动编译仓库 —— ZTE ZXHN F7005MV3

按照 [fxfall/ZWRT #269 教程](https://github.com/fxfall/ZWRT/issues/269) 搭建的 GitHub Actions 自动编译配置。

- 目标设备：**中兴 ZXHN F7005MV3**（`zte / zx279133 / zte_f7005mv3`）
- 固件路线：**精简固件**（仅官方默认包集，不添加多余插件）+ 全量 `kmod` 独立打包
- 发布方式：固件与 kmod 包均发布到本仓库 **GitHub Releases**，不创建 HTTP 软件源，需要时手动下载安装

## 编译产物（Release 内容）

| 产物 | 说明 |
| --- | --- |
| `*-zte_f7005mv3-squashfs-sysupgrade.bin` | 刷机固件（精简：官方默认包集，无多余插件） |
| `*-zte_f7005mv3-initramfs.itb` | initramfs 救砖 / 过渡镜像 |
| `zwrt-kmods-packages.tar.zst` | 全量 `kmod-*` apk 包 + `packages.adb` 索引 |
| `sha256sums` / `*.manifest` / `*.buildinfo` | 校验和与构建清单 |

## 仓库结构

```text
.
├── configs/
│   └── f7005mv3.config            # 机型与插件配置（F7005MV3 + initramfs + 精简）
└── .github/
    └── workflows/
        └── build-zwrt.yml          # 自动编译（含 ccache 加速）并发布 Release
```

## 使用方法

1. 打开仓库 **Actions** → **Build ZWRT Firmware** → **Run workflow**：
   - `config_file`：配置文件路径，默认 `configs/f7005mv3.config`
   - `enable_ccache`：ccache + dl 双缓存加速（首次约 45–90 分钟建缓存，二次编译约 15–25 分钟）
   - `all_kmods`：默认开启 —— 追加 `CONFIG_ALL_KMODS=y`，全部 kmod 编译为独立模块包（不打进固件镜像，固件保持精简）并打包为 `zwrt-kmods-packages.tar.zst`
2. 编译完成后到 **Releases** 页面下载，tag 形如 `zwrt-YYYYMMDD-<sha>`（`<sha>` 为当次使用的 fxfall/ZWRT `next` 分支提交）。

> 注：2026-12-20 实测最新 `next`（Linux 7.3.9）开启 `all_kmods` 仍有两处上游缺口，本仓库已内置规避（上游修复后可移除）：
> - `kmod-ubootenv-nvram`：外部模块编译失败 → [configs/f7005mv3.config](configs/f7005mv3.config) 显式排除（f7005mv3 固件不依赖该模块）
> - `kmod-sound-core`：`snd-compress.ko` 缺失（[#274](https://github.com/fxfall/ZWRT/issues/274) 同类 Linux 7.3 适配缺口）→ 工作流编译前将其从 `kmod-sound-core` 的 FILES/AUTOLOAD 中移除（ALSA 压缩音频，无音频硬件的路由器无任何影响）
>
> 若后续再遇其他 kmod 打包失败：在 `Build firmware` 步骤日志中搜 `ERROR: module` / `is missing` 确认包名，在配置中追加 `# CONFIG_PACKAGE_kmod-<名称> is not set` 后重跑即可。工作流已改为**失败也保存 ccache/dl 缓存**，二次编译约 15–25 分钟；急用固件时可临时取消勾选 `all_kmods` 先出固件。

## 手动安装 kmod（免软件源）

`zwrt-kmods-packages.tar.zst` 内的模块与**同一次构建**的固件使用相同的内核 `vermagic` 与签名密钥，只能配套使用。

```bash
# 1. 本地解压（需要 zstd；Windows 可用 WSL，新版 7-Zip / Bandizip 也支持）
tar --zstd -xf zwrt-kmods-packages.tar.zst

# 2. 上传需要的模块到路由器，例如 RTL8153 USB 网卡
scp packages/kmod-usb-net-rtl8152-*.apk root@192.168.1.1:/tmp/

# 3. 路由器上本地安装（与固件同源签名，无需额外信任设置）
apk add /tmp/kmod-usb-net-rtl8152-*.apk
```

- 若 `apk add` 提示缺少依赖，把提示的依赖 `kmod-*.apk` 一并上传安装即可。
- 跨 Release 混用固件与 kmod 会因 `vermagic` 不匹配而失败，务必使用**同一 tag** 的产物。

## 配置要点（`configs/f7005mv3.config`）

| 配置项 | 取值 | 说明 |
| --- | --- | --- |
| `CONFIG_TARGET_zte_zx279133_DEVICE_zte_f7005mv3` | `y` | 目标设备 F7005MV3 |
| `CONFIG_PACKAGE_luci-app-zte-sqm` | `y` | NPU 硬件流控 SQM，官方默认开启，保留 |
| `CONFIG_PACKAGE_luci-app-fwupdate` | not set | 不需要在线升级，显式关闭 |
| `CONFIG_TARGET_ROOTFS_INITRAMFS` | `y` | 生成 `initramfs.itb` |
| `CONFIG_ALL_KMODS` | `y`（由工作流追加） | 全量 kmod 独立打包，固件保持精简 |
| `CONFIG_PACKAGE_kmod-ubootenv-nvram` | not set | 上游 all_kmods 缺口：7.3.9 下编译失败，本机不依赖 |

刷机方式（救砖、initramfs 引导、sysupgrade 等）参见 [fxfall/ZWRT 项目 README](https://github.com/fxfall/ZWRT)。
