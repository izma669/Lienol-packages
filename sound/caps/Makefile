#
# CAPS - C* Audio Plugin Suite (LADSPA), provides the Eq10 plugin.
#
include $(TOPDIR)/rules.mk

PKG_NAME:=caps
PKG_VERSION:=0.9.26
PKG_RELEASE:=2

PKG_SOURCE:=caps_$(PKG_VERSION).orig.tar.bz2
PKG_SOURCE_URL:=https://deb.debian.org/debian/pool/main/c/caps/
PKG_HASH:=e7496c5bce05abebe3dcb635926153bbb58a9337a6e423f048d3b61d8a4f98c9
PKG_LICENSE:=GPL-3.0+

PKG_BUILD_DIR:=$(BUILD_DIR)/caps-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/caps
  SECTION:=sound
  CATEGORY:=Sound
  TITLE:=C* Audio Plugin Suite (LADSPA, eq10)
  URL:=http://quitte.de/dsp/caps.html
  DEPENDS:=+libstdcpp
endef

define Package/caps/description
 C* Audio Plugin Suite: a collection of LADSPA plugins, including Eq10.
endef

define Build/Compile
	cd $(PKG_BUILD_DIR) && \
	$(TARGET_CXX) $(TARGET_CXXFLAGS) -O3 -ffast-math -funroll-loops -fPIC -DPIC -shared -I. \
		-o caps.so *.cc dsp/polynomials.cc -lm
endef

define Package/caps/install
	$(INSTALL_DIR) $(1)/usr/lib/ladspa
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/caps.so $(1)/usr/lib/ladspa/caps.so
	$(LN) caps.so $(1)/usr/lib/ladspa/eq10.so
endef

$(eval $(call BuildPackage,caps))
