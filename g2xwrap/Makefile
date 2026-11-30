CFLAGS=-I../build -I../openglide -I. -Werror -march=x86-64-v2 -mtune=generic -Os -fomit-frame-pointer
LDFLAGS=-Wl,--disable-auto-image-base,--no-seh,--dynamicbase,--nxcompat
LIBS=-L. -lglide2x.dll
TARGET3=glide3x.dll
TARGET1=glide.dll

# Toolchain. Under MSYS2 MINGW32 the tools are unprefixed (gcc, dlltool); anywhere
# else (a Linux mingw-w64 cross-compile, e.g. g++-mingw-w64-i686 + mingw-w64-tools)
# they carry the target prefix. Override on the command line if yours differ:
#   make HOST=i686-w64-mingw32 CC=... CXX=... DLLTOOL=... GENDEF=...
ifeq ($(MSYSTEM),MINGW32)
HOST=
else
HOST ?= i686-w64-mingw32
endif
CC := $(if $(HOST),$(HOST)-gcc,gcc)
CXX := $(if $(HOST),$(HOST)-g++,g++)
DLLTOOL := $(if $(HOST),$(HOST)-dlltool,dlltool)
GENDEF ?= gendef
export HOST CC CXX DLLTOOL GENDEF

.PHONY: sanity distclean clean

all: sanity $(TARGET3) $(TARGET1)
	@echo "  CFLAGS   $(CFLAGS)"
	@echo "  LDFLAGS  $(LDFLAGS)"

sanity:
	@if [ "$$MSYSTEM" != "MINGW32" ] && [ -z "$(HOST)" ]; then echo "Error: neither MSYSTEM=MINGW32 nor a cross HOST"; exit 1; fi
	@if [ "$$MSYSTEM" != "MINGW32" ] && ! command -v $(GENDEF) >/dev/null 2>&1; then echo "Error: $(GENDEF) not found (MSYS2: mingw-w64-i686-tools-git; Debian/Ubuntu: mingw-w64-tools)"; exit 1; fi
	@$(GENDEF) - ../build/.libs/libglide2x.dll | \
		sed "s/\(@[0-9]*\)@[0-9]*/\1/;s/\;\ Check.*//;s/^_//" >dll.def
	@$(DLLTOOL) -U -d dll.def -l libglide2x.dll.a

$(TARGET3): gl301wrp.def wr301dll.cpp
	@echo "  CXX  $@"
	@$(CXX) -static -mdll $(CFLAGS) -s -o $@ $^ $(LDFLAGS) $(LIBS)

$(TARGET1): gl211wrp.def wr211dll.cpp
	@echo "  CXX  $@"
	@$(CXX) -static -mdll $(CFLAGS) -s -o $@ $^ $(LDFLAGS) $(LIBS)

clean:
	@rm -f *.a dll.def

distclean: clean
	@rm -f $(TARGET1) $(TARGET3)
