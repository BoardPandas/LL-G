---
tech: chrome
tags: [chromium-fork, rebrand, install_static, windows-installer, protocol-handler, direct-launch]
severity: high
---
# A rebranded Chromium fork still registers the chromium: protocol handler

## PROBLEM
Rebranding a Chromium fork's Windows install identity in `chrome/install_static/chromium_install_modes.h` (app name, app id, ProgIDs, Active Setup GUID, toast CLSID) is easy to do field by field and miss `direct_launch_url_scheme`, which upstream sets to `"chromium"`. Nothing fails: the fork builds, installs and runs. But the installer (`chrome/installer/util/shell_util.cc`, `GetDirectLaunchEntries` plus the `URLAssociations` capability) registers that scheme as an OS protocol handler under `Software\Classes\chromium` pointing at the fork's exe. Installing the fork silently takes `chromium:` links from a real Chromium on the same PC (and uninstall deletes the key). At startup `StripGoogleChromeScheme` also accepts URLs under that scheme. Found on Chromium 160.0.8195.19.

## WRONG
```cpp
inline constexpr auto kInstallModes = [] {
  auto modes = kInstallModes_Chromium;
  InstallConstants& mode = modes[CHROMIUM_INDEX];
  mode.base_app_name = L"MyBrowser";
  mode.base_app_id = L"MyBrowser";
  mode.browser_prog_id_prefix = L"MyBrowserHTM";
  // direct_launch_url_scheme left at upstream "chromium"
  return modes;
}();
```

## RIGHT
```cpp
inline constexpr auto kInstallModes = [] {
  auto modes = kInstallModes_Chromium;
  InstallConstants& mode = modes[CHROMIUM_INDEX];
  mode.base_app_name = L"MyBrowser";
  mode.base_app_id = L"MyBrowser";
  mode.browser_prog_id_prefix = L"MyBrowserHTM";
  // Empty turns direct launch off (Chrome for Testing does the same).
  // A scheme of your own is a product decision: it lets web pages launch you.
  mode.direct_launch_url_scheme = "";
  return modes;
}();
```

## NOTES
- Find every reader after a Chromium bump with `git grep -n GetDirectLaunchUrlScheme`; the field is only consumed on Windows, so a Linux test build never exercises it.
- Audit every `InstallConstants` field against upstream when rebranding, not just the ones with a product name in them.
