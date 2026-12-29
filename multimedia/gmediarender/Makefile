# SPDX-License-Identifier: GPL-3.0-only
#
# Copyright (C) 2021-2023 ImmortalWrt.org

include $(TOPDIR)/rules.mk

PKG_NAME:=gmediarender
PKG_RELEASE=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/hzeller/gmrender-resurrect.git
PKG_SOURCE_DATE:=2023-07-16
PKG_SOURCE_VERSION:=3a1234f8694c0f406717c34f700cb07324d29076
PKG_MIRROR_HASH:=9c7248cda65fae04e06378afde5b739030730cf6db3db2f992c73d617a206c0c

PKG_FIXUP:=autoreconf
PKG_BUILD_PARALLEL:=1
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk

define Package/gmediarender
  SECTION:=multimedia
  CATEGORY:=Multimedia
  TITLE:=Resource efficient UPnP/DLNA renderer
  DEPENDS:=+glib2 +libupnp +libgstreamer1 +gstreamer1-utils \
    +gst1-mod-alsa +gst1-mod-app +gst1-mod-audioconvert +gst1-mod-audiorate \
    +gst1-mod-audioresample +gst1-mod-gio +gst1-mod-ogg +gst1-mod-opus \
    +gst1-mod-playback +gst1-mod-tcp +gst1-mod-typefindfunctions \
    +gst1-mod-volume +gst1-mod-vorbis \
    +gst1-mod-alaw +gst1-mod-apetag +gst1-mod-audioparsers +gst1-mod-auparse \
    +gst1-mod-autodetect +gst1-mod-flac +gst1-mod-icydemux +gst1-mod-id3demux \
    +gst1-mod-isomp4 +gst1-mod-mpg123 +gst1-mod-mulaw +gst1-mod-soup \
    +gst1-mod-wavparse \
    +gst1-mod-aiff +gst1-mod-faad +gst1-mod-hls +gst1-mod-id3tag \
    +gst1-mod-opusparse
endef

define Package/gmediarender/description
  gmediarender implements the server component that provides UPnP
  controllers a means to render media content (audio, video and images)
  from a UPnP media server.
endef

define Package/gmediarender/config
	select PACKAGE_gstreamer1-plugins-base
	select PACKAGE_gstreamer1-plugins-good
	select PACKAGE_gstreamer1-plugins-bad
endef

define Package/gmediarender/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/gmediarender $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/usr/share/gmediarender
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/share/gmediarender/grender-*.png $(1)/usr/share/gmediarender/
endef

$(eval $(call BuildPackage,gmediarender))
