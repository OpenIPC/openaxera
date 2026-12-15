CHIPARCH ?= ax620e
CROSS_COMPILE ?= aarch64-openipc-linux-musl-
CC := $(CROSS_COMPILE)gcc
STRIP := $(CROSS_COMPILE)strip
SDK_VERSION ?= V3.0.0_20250319114413

TOP := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))/..)
SNS := $(TOP)/libraries/sensor/$(CHIPARCH)
OUT ?= $(TOP)/libraries/build/$(CHIPARCH)

NOT_SENSORS := common i2c include makebin mipi_switch
SENSORS ?= $(filter-out $(NOT_SENSORS),$(notdir $(patsubst %/,%,$(wildcard $(SNS)/*/))))

MIPI_SWITCH := omnivision_os04a10 omnivision_os04d10 smartsens_sc035hgs smartsens_sc200ai
PARAMS_smartsens_sc035hgs := smartsens_sc200ai

CFLAGS ?= -O2
CFLAGS += -fPIC -Wall -Wno-unused-variable -DLINUX -fvisibility=hidden -DUSE_DEFAULT_PARAM

mod = $(if $(filter dummysensor,$(1)),dummy,$(lastword $(subst _, ,$(1))))
libs := $(foreach s,$(SENSORS),$(OUT)/libsns_$(call mod,$(s)).so)

all: $(libs)

define sensor
$(OUT)/libsns_$(call mod,$(1)).so: $(wildcard $(SNS)/$(1)/*.c $(SNS)/$(1)/*.h)
	@mkdir -p $(OUT)/gen/$(1)
	@printf '#define AXERA_MODULE_VERSION "[Axera version]: libsns_%s.so %s"\n' \
		$(call mod,$(1)) $(SDK_VERSION) > $(OUT)/gen/$(1)/ax_module_version.h
	$(CC) $(CFLAGS) -shared -Wl,-soname,libsns_$(call mod,$(1)).so -o $$@ \
		-I$(SNS)/i2c -I$(TOP)/include -I$(SNS)/include -I$(SNS)/common/include \
		-I$(SNS)/mipi_switch -I$(OUT)/gen/$(1) \
		-I$(SNS)/$(or $(PARAMS_$(1)),$(1))/params_file/$(CHIPARCH) \
		$(wildcard $(SNS)/i2c/*.c) $(wildcard $(SNS)/common/src/*.c) \
		$(wildcard $(SNS)/$(1)/*.c) \
		$(if $(filter $(1),$(MIPI_SWITCH)),$(wildcard $(SNS)/mipi_switch/*.c)) \
		$(LDFLAGS)
	$(STRIP) --strip-unneeded $$@
endef
$(foreach s,$(SENSORS),$(eval $(call sensor,$(s))))

install: all
	install -d $(DESTDIR)/usr/lib/sensors
	install -m 644 $(libs) $(DESTDIR)/usr/lib/sensors

clean:
	rm -rf $(OUT)

.PHONY: all install clean
