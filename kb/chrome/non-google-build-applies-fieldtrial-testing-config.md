---
tech: chrome
tags: [chromium-fork, field-trials, variations, gn-args, windows, sandbox, crash]
severity: high
---
# A non-Google Chromium build turns on Chromium's testing experiments by default

## PROBLEM
Builds that are not Google-branded apply `testing/variations/fieldtrial_testing_config.json` by default (`ShouldUseFieldTrialTestingConfig` in `components/variations/service/variations_field_trial_creator.cc`). Google Chrome applies it only with `--enable-field-trial-config`. So a fork silently ships with hundreds (about 650 on Windows) of in-progress experiments meant for Chromium's test bots switched on.

On Chromium 160 for Windows, its `NetworkServiceSandboxWindows` study enabled `NetworkServiceSandbox` (off by default). The sandboxed network service then failed to delay-load `ole32.dll` (LastError 1114) and hit `NOTREACHED` in `chrome/common/win/delay_load_failure_support.cc` on every start. The browser restarts the network service, so it reads as a flaky crash rather than a config problem. The crash keys `DelayLoad-ModuleName` and `DelayLoad-LastError` in the minidump name the DLL.

## WRONG
```gn
# args.gn for a rebranded fork: nothing about field trials
is_official_build = true
is_chrome_branded = false
```

## RIGHT
```gn
is_official_build = true
is_chrome_branded = false
# Ship without Chromium's test-bot experiments, as Google Chrome does.
disable_fieldtrial_testing_config = true
```

```bash
# Verify in the build output
grep FIELDTRIAL_TESTING_ENABLED out/<dir>/gen/components/variations/service/buildflags.h   # expect (0)
grep -c NetworkServiceSandboxWindows out/<dir>/chrome.dll                                  # expect 0
```

## NOTES
- To confirm at runtime before rebuilding: `--disable-field-trial-config` or `--disable-features=NetworkServiceSandbox` stops the crash; `chrome://version` lists the active variations.
- Seen on Windows 11 running as SYSTEM, headless; not tested for a signed-in user. Turn the network service sandbox on later only as a deliberate, tested change.
- Related: [rebranded-fork-still-registers-chromium-protocol-handler.md](rebranded-fork-still-registers-chromium-protocol-handler.md).
