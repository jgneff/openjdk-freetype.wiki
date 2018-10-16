When the ClearType methods are enabled, we get:

* severe color fringes when the FreeType client fails to set the LCD filter, or
* ClearType-style subpixel rendering with a color filter applied when the client sets the default LCD filter.

When the ClearType methods are disabled, we get:

* grayscale anti-aliasing in FreeType 2.8.0 and earlier, or
* *Harmony* subpixel rendering in FreeType 2.8.1 and later, equal in quality to ClearType but with no requirement for the client to set an LCD filter.

| ClearType Enabled, No Filter | ClearType Enabled, Default Filter |
|:----------------------------:|:---------------------------------:|
| ![Text rendered without an LCD filter. Screenshot.](images/01-system-lcdnone.png) | ![Text rendered with the default LCD filter. Screenshot.](images/02-system-lcddefault.png) |
| ClearType-style rendering with severe color fringes | ClearType-style rendering with filtered colors |

| ClearType Disabled |
|:------------------:|
| ![Detail of text rendered without an LCD filter.](images/03-bundled-lcdnone.png) |
| FreeType 2.8.1 Harmony rendering (filter ignored) |

| Details Scaled by 800 Percent |
|:-----------------------------:|
| ![Detail of text rendered without an LCD filter.](images/zoom-TTF-01-system-lcdnone.png) |
| **ClearType Enabled, No Filter:** ClearType-style rendering with severe color fringes |
| ![Detail of text rendered without an LCD filter.](images/zoom-TTF-02-system-lcddefault.png) |
| **ClearType Enabled, Default Filter:** ClearType-style rendering with filtered colors |
| ![Detail of text rendered with the default LCD filter.](images/zoom-TTF-03-bundled-lcdnone.png) |
| **ClearType Disabled:** FreeType 2.8.1 Harmony rendering (filter ignored) |
