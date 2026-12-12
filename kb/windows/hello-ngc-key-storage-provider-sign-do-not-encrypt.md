---
tech: windows
tags: [windows-hello, ngc, ncrypt, dpapi, tpm, key-storage-provider, secrets]
severity: high
---
# Windows Hello as a key wrap: sign, do not encrypt, and read the gesture properties back

## PROBLEM
Unlocking a vault with a key from the Hello key storage provider
(`MS_NGC_KEY_STORAGE_PROVIDER`) has traps that all look like working code:

1. **Encrypting the vault key to the Hello public key can be forged.** Encryption
   needs only the public key, so any program of the same user can write a wrap around
   a vault key it knows. The user then unlocks that vault with a real gesture, and the
   program can read everything saved afterwards.
2. **The gesture may not be asked for every time.** The provider can reuse a recent
   one. The property that stops this, `NgcCacheType` (1), is undocumented; older
   Windows 10 calls it `NgcCacheTypeProperty`.
3. **DPAPI alone is not a lock.** Every process of the same user can call
   `CryptUnprotectData`.
4. **The key name must start with the user's SID**: `<SID>//<domain>//<name>`.
   The usual `Impl Type` property cannot be read either; the provider has `NgcKeyImplType`.

## WRONG
```text
wrapped_key = RSA_Encrypt(hello_public_key, vault_key)
unlock:       NCryptDecrypt(hello_key, wrapped_key)
```

## RIGHT
```text
kek = HKDF-SHA256(
    salt = stored random challenge,
    ikm  = NCryptSignHash(hello_key, SHA256(challenge), PKCS#1 v1.5) || DPAPI-protected random entropy,
    info = "example/hello-kek/v1")
wrapped_key = AEAD(kek, vault_key)

before every signature, refuse the key unless:
  NgcCacheType == 1
  NgcKeyImplType has the hardware flag and not the software flag
  Key Usage does not include NCRYPT_ALLOW_KEY_IMPORT_FLAG
```

## NOTES
- Use PKCS#1 v1.5, not PSS. The signature has to be identical every time, and PSS is randomised.
- Keep a master password. A PIN reset or a cleared TPM destroys the key, and Hello is
  not available in a remote desktop session.
- **Evidence level:** the forgery and DPAPI points follow from how they work. The name
  format and the `Ngc*` properties come from other projects' source and field notes, and
  the code using them had been compiled but not yet run against real Hello hardware when
  this was written. CI runners have no Hello, so plan a hands-on test.
- Related: [testing a process access list on a CI runner](process-dacl-test-needs-debug-privilege-disabled.md).
