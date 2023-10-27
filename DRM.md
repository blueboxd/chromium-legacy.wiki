# using DRM
**NB: HIGHLY EXPERIMENTAL**  
Chromium can partly use DRM with [Widevine](https://www.widevine.com/) from Chrome.  

## usage

### WidevineCdm
- Download [latest Chrome](https://dl.google.com/chrome/mac/stable/GGRO/googlechrome.dmg)
- Copy `Google\ Chrome.app/Contents/Frameworks/Google\ Chrome\ Framework.framework/Versions/98.0.4758.102/Libraries/WidevineCdm` to `Chromium.app/Contents/Frameworks/Chromium\ Framework.framework/Libraries`
  ```bash
  # assume Chrome is at /Volumes/Google\ Chrome
  # assume Chromium is at /Applications/Chromium.app
  rsync -av "/Volumes/Google\ Chrome/Google Chrome.app/Contents/Frameworks/Google\ Chrome\ Framework.framework/Versions/98.0.4758.102/Libraries/WidevineCdm" /Applications/Chromium.app/Contents/Frameworks/Chromium\ Framework.framework/Libraries/
  ```
You may need to adapt the version number `98.0.4758.102` as it will be different for the next Chrome release.

### on 10.7
Need to link umbrella frameworks:
```bash
sudo ln -sv /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/CoreGraphics.framework /System/Library/Frameworks/
sudo ln -sv /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/CoreText.framework /System/Library/Frameworks/
```

### on 10.7 - 10.9
Need to install dummy `pmenergy/pmsample` libraries.
- Download [dummy libraries](https://github.com/blueboxd/chromium-legacy/files/6339324/dummylibs.zip)
- Copy libraries to `/usr/lib`
  ```bash
  # assume dummy libraries are at ~/Downloads/dummylibs/
  sudo rsync -av ~/Downloads/dummylibs/*.dylib /usr/lib/
  ```

### on 10.7 - 10.11
Need to install support libraries.
- Download [support libraries](https://github.com/blueboxd/chromium-legacy/releases/download/116.0.5845.140.1-stable.lion/supportlibs.zip)
- Copy support libraries to `Chromium Framework.framework/Libraries`
  ```bash
  # assume Chromium is at /Applications/Chromium.app
  # assume support libraries are at ~/Downloads/supportlibs/
  rsync -av ~/Downloads/supportlibs/*.dylib /Applications/Chromium.app/Contents/Frameworks/Chromium\ Framework.framework/Libraries/
  ```

### on 10.10
Need to unsign `libwidevinecdm.dylib` due to lack of sha1 `CandidateCDHash`
```bash
# assume Chromium is at /Applications/Chromium.app
codesign -fs - /Applications/Chromium.app/Contents/Frameworks/Chromium\ Framework.framework/Libraries/WidevineCdm/_platform_specific/mac_x64/libwidevinecdm.dylib
```

## service list
### working
- Amazon prime video 
  - limited to SD for Chromium, not by OS limitation?
### not working
- HBO Max