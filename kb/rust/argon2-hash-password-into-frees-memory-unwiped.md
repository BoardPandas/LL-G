---
tech: rust
tags: [argon2, rustcrypto, zeroize, key-derivation, secrets, memory]
severity: high
---
# argon2: hash_password_into frees its working memory without wiping it, even with the zeroize feature

## PROBLEM
`Argon2::hash_password_into` (RustCrypto `argon2` 0.6.0) allocates the block memory
itself and its `Drop` only deallocates. The output key is computed from the last
pass over those blocks, so whoever reads the freed memory can recompute the key
without the password. The crate's `zeroize` feature looks like it covers this. It
wipes the initial hash and gives `Block` a `Zeroize` impl, but nothing calls that
impl on the blocks the crate allocated. Nothing fails or warns.

## WRONG
```rust
// argon2 = { version = "0.6", features = ["zeroize"] }
let mut key = Zeroizing::new([0u8; 32]);
argon2.hash_password_into(password, salt, &mut *key)?; // the key is wiped, the blocks are not
```

## RIGHT
```rust
// Bring the memory, so you can wipe it.
let count = argon2.params().block_count();
let mut blocks = Zeroizing::new(vec![Block::default(); count]);
let mut key = Zeroizing::new([0u8; 32]);
argon2.hash_password_into_with_memory(password, salt, &mut *key, blocks.as_mut_slice())?;
```

## NOTES
- Found by reading the 0.6.0 source (`src/block.rs`, `impl Drop for Blocks`). Check it
  again after a version bump.
- `Zeroizing` around a `Vec` wipes the current buffer only. Allocate the full size
  up front, because a `Vec` that grows leaves unwiped copies behind.
- Use `try_reserve_exact` first if running out of memory must be an error, not an abort.
