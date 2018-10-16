Below are my test results using seven versions of FreeType built first with the ClearType methods disabled (the library default) and then again with them enabled. I ran all 14 libraries under OpenJDK 12, first with OpenJDK not setting the LCD filter and then again after adding the change to set the default LCD filter.

## Before the Fix

| Year | FreeType | Library | Included With    | ClearType Off | ClearType On   |
| ---- | -------- | ------- | ---------------- | ------------- | -------------- |
| 2008 | 2.3.5    | 6.3.16  | Ubuntu 8.04 LTS  | Grayscale     | Mild fringes   |
| 2010 | 2.3.11   | 6.3.22  | Ubuntu 10.04 LTS | Grayscale     | Mild fringes   |
| 2012 | 2.4.8    | 6.8.0   | Ubuntu 12.04 LTS | Grayscale     | Severe fringes |
| 2014 | 2.5.2    | 6.11.1  | Ubuntu 14.04 LTS | Grayscale     | Severe fringes |
| 2016 | 2.6.1    | 6.12.1  | Ubuntu 16.04 LTS | Grayscale     | Severe fringes |
| 2018 | 2.8.1    | 6.15.0  | Ubuntu 18.04 LTS | Harmony       | Severe fringes |
| 2019 | 2.9.1    | 6.16.1  | OpenJDK 12       | Harmony       | Severe fringes |

The OpenJDK does not set the FreeType LCD filter, so there are severe color fringes when using a FreeType library built with the ClearType methods enabled. The only reason the older FreeType versions 2.3.5 and 2.3.11 show mild color fringes is because they are more hinted, so the glyphs are simply too skinny to see their colors.

## After the Fix

| Year | FreeType | Library | Included With    | ClearType Off | ClearType On   |
| ---- | -------- | ------- | ---------------- | ------------- | -------------- |
| 2008 | 2.3.5    | 6.3.16  | Ubuntu 8.04 LTS  | Grayscale     | ClearType      |
| 2010 | 2.3.11   | 6.3.22  | Ubuntu 10.04 LTS | Grayscale     | ClearType      |
| 2012 | 2.4.8    | 6.8.0   | Ubuntu 12.04 LTS | Grayscale     | ClearType      |
| 2014 | 2.5.2    | 6.11.1  | Ubuntu 14.04 LTS | Grayscale     | ClearType      |
| 2016 | 2.6.1    | 6.12.1  | Ubuntu 16.04 LTS | Grayscale     | ClearType      |
| 2018 | 2.8.1    | 6.15.0  | Ubuntu 18.04 LTS | Harmony       | ClearType      |
| 2019 | 2.9.1    | 6.16.1  | OpenJDK 12       | Harmony       | ClearType      |

After changing the OpenJDK to set the default LCD filter, there is no version of the FreeType library that shows the severe color fringes. Note that Fedora Workstation 28 includes FreeType 2.8.0 with the ClearType methods disabled, so it displays grayscale anti-aliasing for the OpenJDK whether it sets the LCD filter or not. (FreeType 2.8.0 does not include Harmony.)

## Details

The following images show details from the screenshots taken in each of the 28 tests, scaled by 800 percent, going down the ClearType columns in order starting with the first table.

### Before the Fix

#### ClearType Methods Disabled

The first five images have grayscale anti-aliasing, while the last two image are the FreeType Harmony subpixel rendering, equal in quality to ClearType.

| Before the Fix, ClearType Off |
|:-----------------------------:|
| ![](images/fontdemo/zoom-TTF-lcdnone-default-libfreetype.so.6.3.16.png) |
| FreeType 2.3.5: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcdnone-default-libfreetype.so.6.3.22.png) |
| FreeType 2.3.11: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcdnone-default-libfreetype.so.6.8.0.png) |
| FreeType 2.4.8: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcdnone-default-libfreetype.so.6.11.1.png) |
| FreeType 2.5.2: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcdnone-default-libfreetype.so.6.12.1.png) |
| FreeType 2.6.1: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcdnone-default-libfreetype.so.6.15.0.png) |
| FreeType 2.8.1: Harmony |
| ![](images/fontdemo/zoom-TTF-lcdnone-default-libfreetype.so.6.16.1.png) |
| FreeType 2.9.1: Harmony |

#### ClearType Methods Enabled

All of these images show severe color fringes because OpenJDK does not set the LCD filter.

| Before the Fix, ClearType On |
|:----------------------------:|
| ![](images/fontdemo/zoom-TTF-lcdnone-enabled-libfreetype.so.6.3.16.png) |
| FreeType 2.3.5: ClearType - no filter |
| ![](images/fontdemo/zoom-TTF-lcdnone-enabled-libfreetype.so.6.3.22.png) |
| FreeType 2.3.11: ClearType - no filter |
| ![](images/fontdemo/zoom-TTF-lcdnone-enabled-libfreetype.so.6.8.0.png) |
| FreeType 2.4.8: ClearType - no filter |
| ![](images/fontdemo/zoom-TTF-lcdnone-enabled-libfreetype.so.6.11.1.png) |
| FreeType 2.5.2: ClearType - no filter |
| ![](images/fontdemo/zoom-TTF-lcdnone-enabled-libfreetype.so.6.12.1.png) |
| FreeType 2.6.1: ClearType - no filter |
| ![](images/fontdemo/zoom-TTF-lcdnone-enabled-libfreetype.so.6.15.0.png) |
| FreeType 2.8.1: ClearType - no filter |
| ![](images/fontdemo/zoom-TTF-lcdnone-enabled-libfreetype.so.6.16.1.png) |
| FreeType 2.9.1: ClearType - no filter |

### After the Fix

#### ClearType Methods Disabled

The function to set the filter, `FT_Library_SetLcdFilter`, returns the error `FT_Err_Unimplemented_Feature` (7), which is ignored by OpenJDK.

| After the Fix, ClearType Off |
|:----------------------------:|
| ![](images/fontdemo/zoom-TTF-lcddefault-default-libfreetype.so.6.3.16.png) |
| FreeType 2.3.5: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcddefault-default-libfreetype.so.6.3.22.png) |
| FreeType 2.3.11: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcddefault-default-libfreetype.so.6.8.0.png) |
| FreeType 2.4.8: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcddefault-default-libfreetype.so.6.11.1.png) |
| FreeType 2.5.2: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcddefault-default-libfreetype.so.6.12.1.png) |
| FreeType 2.6.1: Grayscale |
| ![](images/fontdemo/zoom-TTF-lcddefault-default-libfreetype.so.6.15.0.png) |
| FreeType 2.8.1: Harmony |
| ![](images/fontdemo/zoom-TTF-lcddefault-default-libfreetype.so.6.16.1.png) |
| FreeType 2.9.1: Harmony |

#### ClearType Methods Enabled

The function to set the filter, `FT_Library_SetLcdFilter`, returns success (0), so FreeType applies the default LCD filter to the output of its ClearType methods.

| After the Fix, ClearType On |
|:---------------------------:|
| ![](images/fontdemo/zoom-TTF-lcddefault-enabled-libfreetype.so.6.3.16.png) |
| FreeType 2.3.5: ClearType - default filter |
| ![](images/fontdemo/zoom-TTF-lcddefault-enabled-libfreetype.so.6.3.22.png) |
| FreeType 2.3.11: ClearType - default filter |
| ![](images/fontdemo/zoom-TTF-lcddefault-enabled-libfreetype.so.6.8.0.png) |
| FreeType 2.4.8: ClearType - default filter |
| ![](images/fontdemo/zoom-TTF-lcddefault-enabled-libfreetype.so.6.11.1.png) |
| FreeType 2.5.2: ClearType - default filter |
| ![](images/fontdemo/zoom-TTF-lcddefault-enabled-libfreetype.so.6.12.1.png) |
| FreeType 2.6.1: ClearType - default filter |
| ![](images/fontdemo/zoom-TTF-lcddefault-enabled-libfreetype.so.6.15.0.png) |
| FreeType 2.8.1: ClearType - default filter |
| ![](images/fontdemo/zoom-TTF-lcddefault-enabled-libfreetype.so.6.16.1.png) |
| FreeType 2.9.1: ClearType - default filter |

## Screenshots

The images below are screenshots of the full application window at normal scale showing after the fix, with and without ClearType methods enabled.

### ClearType Methods Disabled

| After the Fix, ClearType Off |
|:----------------------------:|
| ![](images/fontdemo/lcddefault-default-libfreetype.so.6.3.16.png) |
| FreeType 2.3.5: Grayscale |
| ![](images/fontdemo/lcddefault-default-libfreetype.so.6.3.22.png) |
| FreeType 2.3.11: Grayscale |
| ![](images/fontdemo/lcddefault-default-libfreetype.so.6.8.0.png) |
| FreeType 2.4.8: Grayscale |
| ![](images/fontdemo/lcddefault-default-libfreetype.so.6.11.1.png) |
| FreeType 2.5.2: Grayscale |
| ![](images/fontdemo/lcddefault-default-libfreetype.so.6.12.1.png) |
| FreeType 2.6.1: Grayscale |
| ![](images/fontdemo/lcddefault-default-libfreetype.so.6.15.0.png) |
| FreeType 2.8.1: Harmony |
| ![](images/fontdemo/lcddefault-default-libfreetype.so.6.16.1.png) |
| FreeType 2.9.1: Harmony |

### ClearType Methods Enabled

| After the Fix, ClearType On |
|:---------------------------:|
| ![](images/fontdemo/lcddefault-enabled-libfreetype.so.6.3.16.png) |
| FreeType 2.3.5: ClearType - default filter |
| ![](images/fontdemo/lcddefault-enabled-libfreetype.so.6.3.22.png) |
| FreeType 2.3.11: ClearType - default filter |
| ![](images/fontdemo/lcddefault-enabled-libfreetype.so.6.8.0.png) |
| FreeType 2.4.8: ClearType - default filter |
| ![](images/fontdemo/lcddefault-enabled-libfreetype.so.6.11.1.png) |
| FreeType 2.5.2: ClearType - default filter |
| ![](images/fontdemo/lcddefault-enabled-libfreetype.so.6.12.1.png) |
| FreeType 2.6.1: ClearType - default filter |
| ![](images/fontdemo/lcddefault-enabled-libfreetype.so.6.15.0.png) |
| FreeType 2.8.1: ClearType - default filter |
| ![](images/fontdemo/lcddefault-enabled-libfreetype.so.6.16.1.png) |
| FreeType 2.9.1: ClearType - default filter |
