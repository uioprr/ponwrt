#
# AdGuard Home 核心二进制（官方预编译 aarch64 版本）
#
# 本机（Airoha AN7581/AN7583）为 aarch64，官方 linux_arm64 包是静态链接的 Go
# 二进制，在 musl 上可直接运行。此处只安装 /usr/bin/AdGuardHome 本体，不再安装
# init.d / uci 配置 / sysctl —— 服务的配置、启停、DNS 接管与内核升级全部交给
# luci-app-adguardhome-lite（Ozero-top/luci-app-adguardhome-lite）管理，避免两套
# init 脚本同时抢占 53 端口。
#
# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=adguardhome
PKG_VERSION:=1.0.2
PKG_RELEASE:=1

PKG_SOURCE:=AdGuardHome_linux_arm64.tar.gz
PKG_SOURCE_URL:=https://github.com/AdguardTeam/AdGuardHome/releases/download/v$(PKG_VERSION)
PKG_HASH:=811d8c8a0ef66cc2950b98b0becf62d2f065b0306d2d8b5fba4f60c763ea0835
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE.txt
PKG_CPE_ID:=cpe:/a:adguard:adguardhome
PKG_MAINTAINER:=uioprr

# 注意：不能在这里用 $(error) 检查 ARCH —— 构建系统的元数据扫描阶段（scan.mk 的
# DUMP=1）里 ARCH 还是空的，一旦在解析期报错，整个包会从 packageinfo 里消失，
# kconfig 里的 CONFIG_PACKAGE_adguardhome 就会被静默丢掉（第一次构建踩过）。
# 架构校验放在 install 阶段，那时 ARCH 已确定。

include $(INCLUDE_DIR)/package.mk

define Package/adguardhome
  SECTION:=net
  CATEGORY:=Network
  TITLE:=AdGuard Home core (prebuilt aarch64 binary, managed by luci-app-adguardhome-lite)
  URL:=https://github.com/AdguardTeam/AdGuardHome
  DEPENDS:=+ca-bundle
endef

define Package/adguardhome/description
  Network-wide ads and trackers blocking DNS server, shipped as the official
  prebuilt aarch64 binary. No init script or uci config is installed: the
  luci-app-adguardhome-lite plugin owns the service lifecycle.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(TAR) -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)
endef

# 只有预编译二进制，没有 Makefile：默认 Build/Compile 会在解包目录里跑 make 而失败
# （run 49302321944：No targets specified and no makefile found）
define Build/Compile
endef

define Package/adguardhome/install
	[ "$(ARCH)" = "aarch64" ] || { echo "adguardhome: prebuilt binary is aarch64-only, got ARCH=$(ARCH)"; exit 1; }
	$(INSTALL_DIR) $(1)/usr/bin/AdGuardHome
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/AdGuardHome/AdGuardHome $(1)/usr/bin/AdGuardHome/AdGuardHome
	$(INSTALL_DIR) $(1)/usr/share/licenses/adguardhome
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/AdGuardHome/LICENSE.txt $(1)/usr/share/licenses/adguardhome/LICENSE.txt
endef

$(eval $(call BuildPackage,adguardhome))
