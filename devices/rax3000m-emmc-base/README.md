# RAX3000M eMMC 基础版

此构建以已刷成功的 Kwrt 提交 `3df480802ab87cf999c6508d8f462b10c3cbe146` 为基线，沿用 OpenWrt 25.12.5 的固定源码、eMMC 设备树、升级脚本和签名 APK 方案。产物为 `cmcc_rax3000m-emmc-squashfs-sysupgrade.bin`，内部为 kernel/rootfs TAR。升级使用现有 eMMC 分区，不包含分区表或引导程序写入步骤。

保留双频 Wi-Fi、WAN/LAN、PPPoE、DHCP、IPv6、防火墙、USB 3.0 和 USB 存储（含 FAT 文件系统）、中文 LuCI、HTTPS 管理与软件包管理。沿用已刷版本的无线初始停用设置，首次配置通过有线连接启用所需无线。保留 firewall4 的标准路径及原有流量卸载默认值。

镜像不安装 OpenClash、SQM、Mihomo 或它们专属的软件包，也不配置第三方 feed。产物检查直接读取 BIN 内的 SquashFS，并核对已安装 APK 数据库、中文 LuCI 文件、镜像摘要和 eMMC FIT/TAR 结构。

常规升级只使用与当前系统布局匹配的 eMMC sysupgrade BIN。升级步骤和分区预检见同包的 `UPGRADE.md`。真机启动、双频、各网口、联网、USB 和长期稳定性需在此次新镜像上实测。
