# Redmi K20 Pro (`raphael`) 移植 Apple TV（tvOS 26 / tvOS 18）云端编译指南

本项目基于 [UniXNU-raphael-iOS18-K20Pro](https://github.com/Gsjsjzhznsz/UniXNU-raphael-iOS18-K20Pro) 改造，新增了对 **AppleTV5,3（Apple TV HD，纯 `arm64`，无 PAC）** 官方公开 IPSW 的支持，默认优先支持 **tvOS 26.6.1（`23L781` + `xnu-12377`）**，同时保留 **tvOS 18.6（`22M84` + `xnu-11215`）** 作为对比回退版本。

## 为什么选择 `AppleTV5,3` 作为供体？
1. **官方提供完整公开 IPSW**：Apple TV 4K 系列无 USB-C 接口，仅有 OTA 包；`AppleTV5,3` 提供完整恢复固件（IPSW），可直接用 `remotezip` 拉取。
2. **单系统镜像、无分离 Cryptex**：`BuildManifest.plist` 仅含单个 `OS` DMG，构建流程大幅简化。
3. **纯 `arm64`（无 `arm64e` / PAC）**：不需要重写 PAC 指令或重算 dyld 共享缓存签名，构建更快、稳定性更高。

---

## 第一步：推送到你的 GitHub 仓库

在 GitHub 上新建一个空仓库（例如 `UniXNU-raphael-tvOS`），然后在本地 `D:\K20 pro\UniXNU-raphael-tvOS` 目录执行：

```powershell
git remote set-url origin https://github.com/<你的用户名>/UniXNU-raphael-tvOS.git
git add -A
git commit -m "Add tvOS 26.6.1 / tvOS 18.6 support for Redmi K20 Pro (raphael)"
git push -u origin main
```

---

## 第二步：在 GitHub Actions 依次触发云端编译

打开你的 GitHub 仓库 → **Actions** 页面，按以下顺序手动点击 **Run workflow**：

### 1. 编译 UEFI 基础启动固件（约 15 分钟）
- 工作流：**`firmware-only`**
- 参数保持默认（`variant: full`），产出 Project Aloha SM8150 UEFI + UniXNU/DarwinBoot 基础 `boot.img`。

### 2. 编译 XNU 内核（约 40–90 分钟，macOS 云端 Runner）
- **方案 A（优先，tvOS 26）**：运行 **`raphael kernel (xnu-12377, tvOS 26 / iOS 26)`**（`xnu-tvos26.yml`）
  - 自动拉取上游 `ry-diffusion/Bergamota` 的 `xnu/patches-12377` 并尝试叠加 K20 Pro `0260` 板级补丁。
  - 产出 `xnu-12377-raphael` artifact（含 `kernel.development.sweet`）。
- **方案 B（回退对照，tvOS 18）**：运行 **`raphael kernel (xnu-11215, iOS 18)`**（`xnu.yml`）
  - 使用 K20 Pro 已实机验证过的 `xnu-11215` 内核。

### 3. 打包 tvOS 启动镜像（约 3 分钟）
- 工作流：**`tvOS boot image (raphael)`**（`tvos-boot.yml`）
- 选择 `tvos_target: tvos26`（或 `tvos18`）：
  - 自动读取前两步产出的 UEFI 与 XNU 内核；
  - 自动从官方 tvOS IPSW 提取 `DeviceTree.j42dap.im4p` 并生成 `raphael` 专用 ADT（默认 `1920x1080 @1x`）；
  - 产出 **`boot-raphael-tvos26.img`**（或 `boot-raphael-tvos18.img`）。
- **首次测试建议 `read_write_root: false`**（只读模式验证 UEFI → DarwinBoot → XNU 串口/屏幕启动链路）。

### 4. 构建 tvOS 根文件系统镜像（约 30–60 分钟）
- 工作流：**`tvOS root (Renegade, tvOS 26 / tvOS 18)`**（`tvos-root.yml`）
- 选择 `tvos_target: tvos26`（或 `tvos18`）、`size: 20g`（测试用 20 GiB 即可），可选填入你的 OpenSSH 公钥（`ssh_pubkey`）用于 USB 调试。
- 产出 **`tvos26-root.simg.zst`**（或 `.img.zst`）。

---

## 第三步：在 K20 Pro 上测试启动

> **重要提醒**：`fastboot boot` 只在内存中临时启动，不会改写分区，重启即可回到安卓；但刷入 `tvos26-root` 到 `userdata` 分区会**清空手机所有数据**，操作前务必完整备份！

1. 在电脑上安装 [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) 获取 `adb` / `fastboot`。
2. 手机进入 Fastboot 模式（关机后按住 电源键 + 音量减），连接电脑：
   ```powershell
   fastboot boot boot-raphael-tvos26.img
   ```
3. 观察屏幕是否进入 UniXNU 菜单并成功加载 XNU 内核（可通过 USB 串口/日志排查）。
4. 确认内核能正常挂载根分区后，解压 `tvos26-root.simg.zst` 并按仓库内 `FLASH-ROOT.md` 指引刷入 `userdata`，同时将 `tvos-boot.yml` 的 `read_write_root` 设为 `true` 重新打包 `boot-raphael-tvos26.img` 进行引导。
