---
tech: chrome
tags: [chromium-fork, rebrand, windows, registry, external-extensions, external_registry_loader_win]
severity: high
---
# A non-Google Chromium build on Windows installs extensions registered for Google Chrome

## PROBLEM
On Windows, Chromium reads "external extensions" (extensions that other software asks the browser to install) from the registry key `kRegistryExtensions` in `chrome/browser/extensions/external_registry_loader_win.cc`. That key is hard-coded to `Software\Google\Chrome\Extensions` for every build; it is not derived from the install mode. So a rebranded fork reads Google Chrome's key, in the 32-bit view of `HKLM` (`SOFTWARE\WOW6432Node\Google\Chrome\Extensions` on 64-bit Windows) and in `HKCU`.

Any program that registered an extension for Chrome (Adobe Acrobat does) then makes the fork download that extension from the Chrome Web Store on first start and install it disabled until the user approves it (`disable_reasons` 8192, external extension; `location` 6, `kExternalPrefDownload`). Nothing logs an error. The only visible sign is "Action required" on the menu button (`ExternalInstallMenuAlert`), which looks like a bug in the fork rather than a registry read. Branding the enterprise policy key does not cover this: policy and external extensions are separate readers. Found on Chromium 160.0.8195.19.

## WRONG
```cpp
// chrome/browser/extensions/external_registry_loader_win.cc, upstream, every build
// The Registry subkey that contains information about external extensions.
const wchar_t kRegistryExtensions[] = L"Software\\Google\\Chrome\\Extensions";
```

## RIGHT
```cpp
// One-line patch in the fork: a key of the fork's own.
// The HKLM entry for a 64-bit install then goes under SOFTWARE\WOW6432Node\MyBrowser\Extensions.
const wchar_t kRegistryExtensions[] = L"Software\\MyBrowser\\Extensions";
```

Check it on a PC that has a Chrome registration, with a fresh profile each run:

```powershell
# 1. Chrome's entry is present, and a fresh profile must NOT pick it up.
Test-Path 'HKLM:\SOFTWARE\WOW6432Node\Google\Chrome\Extensions\<extension-id>'
# 2. The same entry under the fork's key (HKCU of the account running the browser) MUST be picked up.
New-Item -Path 'HKCU:\Software\MyBrowser\Extensions\<extension-id>' -Force | Out-Null
New-ItemProperty -Path 'HKCU:\Software\MyBrowser\Extensions\<extension-id>' -Name 'update_url' `
  -Value 'https://clients2.google.com/service/update2/crx' -PropertyType String -Force | Out-Null
# After each run, look for extensions.settings.<extension-id> in <profile>\Default\Secure Preferences
# (or Preferences), then remove the test key one level at a time.
```

## NOTES
- Upstream's `ExternalProviderImplTest` (`chrome/browser/extensions/external_provider_impl_unittest.cc`) still writes the Google key, so it fails against the patched loader if your `unit_tests` run includes it.
- Enterprise policy has the same shape of problem with a different reader: non-Google builds read `SOFTWARE\Policies\Chromium` (`CHROMIUM_POLICY_KEY` in `components/policy/tools/generate_policy_source.py`), so a Chromium policy on the same PC governs the fork too. Fix both.
- Whether a fork should honour what other software registered for Chrome is a product decision; reading Chrome's key by accident is not.
- After each Chromium bump, look for other hard-coded Google or Chromium registry paths: `git grep -n 'Google\\\\Chrome' -- '*.cc' '*.h'`.
- Related: [A rebranded Chromium fork still registers the chromium: protocol handler](rebranded-fork-still-registers-chromium-protocol-handler.md).
