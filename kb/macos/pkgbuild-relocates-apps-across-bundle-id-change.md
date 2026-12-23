---
tech: macos
tags: [pkgbuild, packagekit, installer, relocation, bundle-id, localized]
severity: high
---
# pkgbuild without a component plist relocates apps into .localized folders across a bundle-ID change

## PROBLEM

Running `pkgbuild --root` without `--component-plist` emits `<strict-identifier>`, `<bundle-version>`, and (prior to macOS 27) `<relocate>` entries for every `.app` bundle in the payload. When an upgrade changes an app's `CFBundleIdentifier` (for example, `com.old.myapp` to `com.example.myapp`) while keeping the same path (`/Applications/MyApp.app`), `installd` evaluates the on-disk bundle *before* `preinstall` runs, logs:

```text
PackageKit: Ignoring on-disk component at /Applications/MyApp.app since identifier (com.old.myapp) does not match package (com.example.myapp)
```

and relocates the incoming bundle into `/Applications/MyApp.localized/MyApp.app`. Deleting `/Applications/MyApp.app` in `preinstall` runs too late to change the install plan. `installer` still exits `0` and writes a receipt listing `Applications/MyApp.app`, leaving `/Applications/MyApp.app` missing on disk so LaunchServices registration, tray launchers, and `postinstall` steps silently miss the app.

Default `BundleIsVersionChecked=true` also causes rollback or downgrade installs to silently skip replacing `.app` bundles while replacing plain CLI binaries. On macOS 27+, `pkgbuild` flips only `BundleIsRelocatable` default to `false` while keeping `BundleHasStrictIdentifier` and `BundleIsVersionChecked` enabled.

## WRONG

```bash
# No --component-plist: emits strict-identifier, bundle-version, and (pre-macOS 27) relocate.
pkgbuild \
    --root "$GUI_ROOT" \
    --identifier "com.example.gui" \
    --version "$APP_VERSION" \
    --install-location "/" \
    "$GUI_PKG"

# Fails on pkgbuild --analyze output because the root element is an array, not a dict.
plutil -replace BundleIsRelocatable -bool NO components.plist
```

## RIGHT

Generate a component plist with `pkgbuild --analyze`, update every array entry (and nested `ChildBundles`) via `/usr/libexec/PlistBuddy`, lint it, pass `--component-plist`, and verify the built component `PackageInfo` with `/usr/bin/xmllint --xpath`:

```bash
set_plist_key() {
    local plist="$1" keypath="$2" ptype="$3" value="$4"
    /usr/libexec/PlistBuddy -c "Set ${keypath} ${value}" "$plist" >/dev/null 2>&1 \
        || /usr/libexec/PlistBuddy -c "Add ${keypath} ${ptype} ${value}" "$plist" >/dev/null
}

disable_relocation_array() {
    local plist="$1" prefix="$2" i=0
    while /usr/libexec/PlistBuddy -c "Print ${prefix}:${i}" "$plist" >/dev/null 2>&1; do
        set_plist_key "$plist" "${prefix}:${i}:BundleIsRelocatable" bool false
        set_plist_key "$plist" "${prefix}:${i}:BundleHasStrictIdentifier" bool false
        set_plist_key "$plist" "${prefix}:${i}:BundleIsVersionChecked" bool false
        set_plist_key "$plist" "${prefix}:${i}:BundleOverwriteAction" string upgrade
        if /usr/libexec/PlistBuddy -c "Print ${prefix}:${i}:ChildBundles" "$plist" >/dev/null 2>&1; then
            disable_relocation_array "$plist" "${prefix}:${i}:ChildBundles"
        fi
        i=$((i + 1))
    done
}

pkgbuild --analyze --root "$GUI_ROOT" "$PLIST" >/dev/null
disable_relocation_array "$PLIST" ""
plutil -lint "$PLIST" >/dev/null

pkgbuild \
    --root "$GUI_ROOT" \
    --component-plist "$PLIST" \
    --identifier "com.example.gui" \
    --version "$APP_VERSION" \
    --install-location "/" \
    "$GUI_PKG"

# Verify PackageInfo into a non-existent destination directory.
tmp_base="$(mktemp -d)"
pkgutil --expand "$GUI_PKG" "${tmp_base}/expanded"
pkginfo="${tmp_base}/expanded/PackageInfo"
# Assert count(//relocate/bundle)==0, count(//strict-identifier/bundle)==0,
# count(//bundle-version/bundle)==0, and count(//upgrade-bundle/bundle)==count(/pkg-info/bundle).
rm -rf "$tmp_base"
```

To self-heal hosts already affected by an earlier relocatable upgrade, surgically remove `/Applications/<Name>.localized/<Name>.app`, `.DS_Store`, and an empty `.localized` marker in `preinstall` and `uninstall`, then remove the wrapper with `rmdir` (never `rm -rf "$localized_dir"` so unrelated user files stay intact).

## NOTES

- `pkgutil --expand <pkg> <dest>` fails if `<dest>` already exists; pass a child path inside `mktemp -d`.
- On macOS 27+, default `pkgbuild` emits `<relocate/>` empty while still populating `<strict-identifier>` and `<bundle-version>`, so negative tests must check those two elements in addition to `<relocate>`.
- Never register `trap ... EXIT` inside a sourced helper script, or sourcing it will overwrite the caller's cleanup trap.
- Keep macOS installer scripts compatible with `/bin/bash` 3.2 (no `declare -A`, `mapfile`, or `${var,,}`).
