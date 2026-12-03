TARGET := iphone:clang:latest:15.0

ARCHS = arm64e

include $(THEOS)/makefiles/common.mk

BUNDLE_NAME = FakePassPrefs

FakePassPrefs_FILES = FPARootListController.m
FakePassPrefs_FRAMEWORKS = UIKit
FakePassPrefs_PRIVATE_FRAMEWORKS = FrontBoardServices Preferences SpringBoardServices
FakePassPrefs_INSTALL_PATH = /Library/PreferenceBundles
FakePassPrefs_CFLAGS = -fobjc-arc

include $(THEOS_MAKE_PATH)/bundle.mk
