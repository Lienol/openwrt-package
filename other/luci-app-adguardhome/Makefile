# This is free software, licensed under the Apache License, Version 2.0 .
#

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-adguardhome
PKG_RELEASE:=17

LUCI_TITLE:=LuCI support for AdGuardHome
LUCI_PKGARCH:=all

define Package/$(PKG_NAME)/conffiles
/usr/share/AdGuardHome/links.txt
/etc/config/AdGuardHome
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
