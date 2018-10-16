# ======================================================================
# Makefile - crops and enlarges details from screenshots
# ======================================================================

# Commands
CONVERT := convert
OPTIPNG := optipng

# Command options
crop  := -crop 80x17+119+140 +repage
scale := -scale 800%

# ======================================================================
# Pattern rules
# ======================================================================

crop-%.png: %.png
	$(CONVERT) $< $(crop) $@

zoom-%.png: crop-%.png
	$(CONVERT) $< $(scale) $@
	$(OPTIPNG) -quiet $@

# ======================================================================
# Lists of prerequisites and targets
# ======================================================================

pnglist := $(wildcard lcd*-libfreetype.so.6.*.*.png)

biglist := $(addprefix zoom-,$(pnglist))

# ======================================================================
# Explicit rules
# ======================================================================

.PHONY: all clean

all: $(biglist)

clean:
	rm -f zoom-*.png crop-*.png
