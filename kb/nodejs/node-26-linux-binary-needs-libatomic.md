---
tech: nodejs
tags: [node-26, libatomic, linux, self-hosted-runner, ci, shared-libraries, exit-127, upgrade]
severity: medium
---
# Node 26's official Linux x64 binary needs libatomic.so.1, so a minimal host fails at the first `node` call

## PROBLEM
The nodejs.org `linux-x64` build of Node 26 links `libatomic.so.1`; the Node 24 and Node 22 binaries do not. A host without the library (a minimal server install with no C toolchain, typical of a self-hosted CI runner) cannot start `node` at all:

```text
node: error while loading shared libraries: libatomic.so.1: cannot open shared object file: No such file or directory
```

with exit 127. In CI this surfaced inside `pnpm/action-setup`'s self-installer (the "Install pnpm" step), not at a step that names Node, right after a Node 24 to 26 bump. Every developer machine passed every local gate, because a compiler toolchain brings libatomic with it, and the official `node:26` Docker images include it. Only the bare runner broke.

Checked with `readelf -d <binary> | grep NEEDED` on one machine:

```text
v26.13.0  nodejs.org linux-x64 tarball   libatomic.so.1 libdl.so.2 libm.so.6 libstdc++.so.6 ...
v26.13.1  node:26 Docker image           libatomic.so.1 libdl.so.2 libm.so.6 libstdc++.so.6 ...
v24.22.1                                  libdl.so.2 libstdc++.so.6 libm.so.6 ...   (no libatomic)
v22.16.0                                  libdl.so.2 libstdc++.so.6 libm.so.6 ...   (no libatomic)
```

## WRONG
```bash
# Node major bump verified only on a developer machine
sed -i 's/node-version: "24"/node-version: "26"/' .github/workflows/ci.yml
pnpm test && git push              # green locally; the self-hosted runner exits 127
```

## RIGHT
```bash
# Before the bump, check the new binary's shared libraries ON the runner host
readelf -d ./node-v26*/bin/node | grep NEEDED          # or: ldd ./node-v26*/bin/node | grep 'not found'
rpm -q libatomic || sudo dnf install -y libatomic                          # Fedora / RHEL
dpkg -s libatomic1 >/dev/null 2>&1 || sudo apt-get install -y libatomic1   # Debian / Ubuntu
```

## NOTES
- Put the package in whatever provisions the runner (bootstrap script, configuration management, runner image); a host rebuilt by hand loses it on reinstall.
- pnpm's standalone `@pnpm/exe` binary needs the same library, so installing it also unblocks `pnpm/action-setup` with `standalone: true`. See [pnpm 12 records the package manager IN the lockfile](../pnpm/v12-lockfile-pins-the-package-manager.md).
- If CI dies at "Install pnpm" or "Setup Node" with exit 127, run `ldd "$(command -v node)" | grep 'not found'` on the runner before suspecting the action.
- The 26.13.0 tarball reports `process.config.variables.clang === 1` where the 24.22.1 binary reports 0, which suggests the dependency arrived with a compiler change in the release build; not confirmed against release notes.
