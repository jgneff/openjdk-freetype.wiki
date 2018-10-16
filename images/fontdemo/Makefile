# ======================================================================
# Makefile - crops and enlarges details from screenshots
# ======================================================================

# Commands
CONVERT := convert
OPTIPNG := optipng

# Command options
cropTTF := -crop 67x14+253+73 +repage
cropOTF := -crop 67x14+253+265 +repage
scale := -scale 800%

# ======================================================================
# Pattern rules
# ======================================================================

crop-TTF-%.png: %.png
	$(CONVERT) $< $(cropTTF) $@

crop-OTF-%.png: %.png
	$(CONVERT) $< $(cropOTF) $@

zoom-%.png: crop-%.png
	$(CONVERT) $< $(scale) $@
	$(OPTIPNG) -quiet $@

# ======================================================================
# Lists of prerequisites and targets
# ======================================================================

pnglist := $(wildcard lcd*-libfreetype.so.6.*.*.png)

otflist := $(addprefix OTF-,$(pnglist))

ttflist := $(addprefix TTF-,$(pnglist))

biglist := $(addprefix zoom-,$(otflist) $(ttflist))

# ======================================================================
# Explicit rules
# ======================================================================

.PHONY: all clean

all: $(biglist)

clean:
	rm -f zoom-?TF-*.png crop-?TF-*.png
