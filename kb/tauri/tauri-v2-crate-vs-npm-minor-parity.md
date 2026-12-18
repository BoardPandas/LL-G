---
tech: tauri
tags: [tauri, cargo, npm, ci, versioning]
severity: medium
---
# Tauri v2 crate vs npm minor version parity

## PROBLEM
When Rust crates in `src-tauri/Cargo.lock` (`tauri`, `tauri-plugin-updater`, `tauri-plugin-sql`, etc.) advance to a newer minor version than the corresponding `@tauri-apps/api` or `@tauri-apps/plugin-*` packages in `package.json`, local dev servers may still boot while `tauri build` aborts during bundling/CI with a crate-vs-JS minor version mismatch error.

## WRONG
```json
{
  "dependencies": {
    "@tauri-apps/api": "^2.5.0",
    "@tauri-apps/plugin-updater": "^2.7.0"
  }
}
```
```toml
# Cargo.lock resolves tauri = 2.13.x and tauri-plugin-updater = 2.14.x
```

## RIGHT
Keep `@tauri-apps/*` package specs aligned to the exact minor versions resolved in `src-tauri/Cargo.lock`, and keep `tauri.conf.json` version synced with workspace package versions:
```json
{
  "dependencies": {
    "@tauri-apps/api": "^2.13.0",
    "@tauri-apps/plugin-updater": "^2.14.1"
  }
}
```

## NOTES
- Verify JS/Rust alignment before pushing release tags: compare `package.json` `@tauri-apps/*` versions against `cargo tree -p <app>` or `Cargo.lock`.