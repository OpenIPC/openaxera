CHIPARCH ?= ax620e
CROSS_COMPILE ?= aarch64-openipc-linux-musl-
CC := $(CROSS_COMPILE)gcc
STRIP := $(CROSS_COMPILE)strip

TOP := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))/..)
OUT ?= $(TOP)/samples/build
AX_LIBDIR ?= $(error AX_LIBDIR: a directory with the vendor libax_*.so)
COMPAT_LIBDIR ?= $(error COMPAT_LIBDIR: a directory with libglibc-compat.so)
AUDIO_SYSROOT ?=
SAMPLE_AUDIO_AAC ?=
SAMPLE_AUDIO_OPUS ?=

COMMON := $(TOP)/samples/common
SWITCH := $(TOP)/libraries/sensor/$(CHIPARCH)/mipi_switch

CFLAGS ?= -O2
CFLAGS += -Wall -DISP_PIPELINE_INVOLE_NPU -I$(TOP)/include -I$(COMMON) -I$(SWITCH)

# glibc-linked vendor libs: glibc-compat first, glibc's default thread stack size
LDFLAGS += -L$(COMPAT_LIBDIR) -lglibc-compat -L$(AX_LIBDIR) -Wl,-rpath-link=$(AX_LIBDIR) \
	-Wl,--allow-shlib-undefined -Wl,-z,stack-size=4194304

VIN_LIBS := -lax_sys -lax_ae -lax_awb -lax_af -lax_proton -lax_engine -lax_mipi \
	-lax_nt_stream -lax_nt_ctrl -lm -lpthread -ldl
VIN_COMMON := $(addprefix $(COMMON)/,common_arg_parse.c common_cam.c common_sys.c \
	common_vin.c common_isp.c common_hw.c common_nt.c) $(SWITCH)/mipi_switch.c

comma := ,
AUDIO_SRCS := $(TOP)/samples/audio/sample_audio_link.c $(TOP)/samples/audio/wave_parser.c
AUDIO_CFLAGS := -I$(TOP)/samples/audio $(if $(AUDIO_SYSROOT),-idirafter $(AUDIO_SYSROOT)/include)
AUDIO_LIBS := -lax_audio -lax_audio_3a -lax_sys \
	$(if $(AUDIO_SYSROOT),-L$(AUDIO_SYSROOT)/lib -Wl$(comma)-rpath-link=$(AUDIO_SYSROOT)/lib) \
	-ltinyalsa -lsamplerate -lm -lpthread
ifeq ($(SAMPLE_AUDIO_AAC),faac)
AUDIO_CFLAGS += -DSAMPLE_AUDIO_AAC_FAAC
AUDIO_LIBS += -lax_faac -lfaac
else ifeq ($(SAMPLE_AUDIO_AAC),fdk)
AUDIO_CFLAGS += -DSAMPLE_AUDIO_AAC_FDK
AUDIO_LIBS += -lax_fdk -lfdk-aac
endif
ifneq ($(SAMPLE_AUDIO_OPUS),)
AUDIO_CFLAGS += -DSAMPLE_AUDIO_OPUS
AUDIO_LIBS += -lax_opus -lopus
endif

SAMPLES := vin snapshot audio

all: $(addprefix $(OUT)/,$(SAMPLES))

$(OUT)/vin $(OUT)/snapshot: $(OUT)/%: $(wildcard $(TOP)/samples/%/*.c) $(VIN_COMMON)
	@mkdir -p $(OUT)
	$(CC) $(CFLAGS) -I$(TOP)/samples/$* -o $@ $(wildcard $(TOP)/samples/$*/*.c) $(VIN_COMMON) \
		$(LDFLAGS) $(VIN_LIBS)
	$(STRIP) $@

$(OUT)/audio: $(AUDIO_SRCS)
	@mkdir -p $(OUT)
	$(CC) $(CFLAGS) $(AUDIO_CFLAGS) -o $@ $(AUDIO_SRCS) $(LDFLAGS) $(AUDIO_LIBS)
	$(STRIP) $@

install: all
	install -d $(DESTDIR)/usr/bin
	install -m 755 $(OUT)/snapshot $(DESTDIR)/usr/bin/ax_snapshot
	install -m 755 $(OUT)/vin $(DESTDIR)/usr/bin/ax_sample_vin
	install -m 755 $(OUT)/audio $(DESTDIR)/usr/bin/ax_sample_audio

clean:
	rm -rf $(OUT)

.PHONY: all install clean
