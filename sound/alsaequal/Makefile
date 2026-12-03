#
# alsaequal - realtime adjustable equalizer plugin for ALSA
#
include $(TOPDIR)/rules.mk

PKG_NAME:=alsaequal
PKG_VERSION:=0.6.1
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/bassdr/alsaequal.git
PKG_SOURCE_VERSION:=a161736fc488d857dca91b40d648c86ef3e75a4c
PKG_MIRROR_HASH:=skip
PKG_LICENSE:=LGPL-2.1+

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/alsaequal
  SECTION:=sound
  CATEGORY:=Sound
  TITLE:=ALSA equalizer plugin
  URL:=https://github.com/bassdr/alsaequal
  DEPENDS:=+alsa-lib
endef

define Package/alsaequal/description
 Real-time adjustable equalizer plugin for ALSA (type equal).
endef

define Build/Compile
	$(MAKE) -C $(PKG_BUILD_DIR) \
		CC="$(TARGET_CC)" \
		LD="$(TARGET_CC)" \
		CFLAGS="$(TARGET_CFLAGS) -I. -I$(STAGING_DIR)/usr/include -fPIC -DPIC" \
		LDFLAGS="$(TARGET_LDFLAGS) -shared -L$(STAGING_DIR)/usr/lib -lasound -ldl"
endef

define Package/alsaequal/install
	$(INSTALL_DIR) $(1)/usr/lib/alsa-lib
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/libasound_module_pcm_equal.so $(1)/usr/lib/alsa-lib/
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/libasound_module_ctl_equal.so $(1)/usr/lib/alsa-lib/
endef

$(eval $(call BuildPackage,alsaequal))
