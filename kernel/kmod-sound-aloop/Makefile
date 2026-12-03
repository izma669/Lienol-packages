#
# ALSA loopback kernel module (snd-aloop)
#
include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=kmod-sound-aloop
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0

include $(INCLUDE_DIR)/package.mk

define KernelPackage/sound-aloop
  SUBMENU:=Sound
  TITLE:=ALSA loopback device
  KCONFIG:=CONFIG_SND_ALOOP
  FILES:=$(LINUX_DIR)/sound/drivers/snd-aloop.ko
  AUTOLOAD:=$(call AutoLoad,50,snd-aloop)
  DEPENDS:=+kmod-sound-core
endef

define KernelPackage/sound-aloop/description
 Kernel module for the ALSA loopback virtual sound card.
endef

Build/Compile:=:

$(eval $(call KernelPackage,sound-aloop))
