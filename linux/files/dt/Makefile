DTC ?= dtc

# Falls von außen (aus der post-image.sh) ein O übergeben wird, 
# wird es genommen. Wenn nicht, wird "." genutzt.
O ?= .
OUTDIR = $(O)

# Unser finale Datei, die wir bauen wollen
DTB := $(OUTDIR)/vcmlpydrofoil_minimal2.dtb

all: $(DTB)

$(OUTDIR):
	mkdir -p $@

$(OUTDIR)/vcmlpydrofoil_minimal2.dtb: vcmlpydrofoil_minimal2.dts | $(OUTDIR)
	$(DTC) -I dts -O dtb -o $@ $<

clean:
	$(RM) $(DTB)

.PHONY: all clean