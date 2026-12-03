#
# CamillaDSP - flexible audio DSP engine (prebuilt musl binary)
#
include $(TOPDIR)/rules.mk

PKG_NAME:=camilladsp
PKG_VERSION:=4.1.3
PKG_RELEASE:=1
PKG_LICENSE:=GPL-3.0-only
PKGARCH:=arm_cortex-a7_neon-vfpv4

include $(INCLUDE_DIR)/package.mk

define Package/camilladsp
  SECTION:=sound
  CATEGORY:=Sound
  TITLE:=CamillaDSP audio processor
  URL:=https://github.com/HEnquist/camilladsp
  DEPENDS:=+alsa-lib +kmod-sound-aloop
endef

define Package/camilladsp/description
 CamillaDSP is a flexible audio DSP engine for IIR/FIR filtering,
 equalisation, mixing and routing.
endef

define Package/camilladsp/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) ./files/camilladsp $(1)/usr/bin/camilladsp
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/camilladsp.init $(1)/etc/init.d/camilladsp
	$(INSTALL_DIR) $(1)/etc
	$(INSTALL_CONF) ./files/camilladsp.yml $(1)/etc/camilladsp.yml
endef

Build/Compile:=:

$(eval $(call BuildPackage,camilladsp))