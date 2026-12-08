---
tech: windows
tags: [programdata, acl, junction, reparse-point, system-service, privilege-escalation, go, desktop-agent]
severity: high
---
# A ProgramData folder that a SYSTEM service creates and then secures can be planted first by a standard user

## PROBLEM
A SYSTEM service creates a working folder under `%ProgramData%` on first use and then tightens
its ACL. It later downloads, extracts or runs files from that folder.

`C:\ProgramData` lets `BUILTIN\Users` create subfolders. A standard user who creates the folder
before the service does is its owner, and an owner can always rewrite the ACL. The user can also
place a directory junction at that path, or at an ancestor the service has not created yet.

It is not obvious because:
- `os.MkdirAll` returns nil when the folder already exists, so the service cannot tell "I created
  it" from "someone else did".
- Setting the DACL afterwards does not change the owner, so the planted folder still belongs to
  the user after the "fix".
- With a junction in the path, the ACL call and every later write follow it. The service secures
  and writes to a location the user chose.
- Between the create and the ACL call, the folder briefly carries ProgramData's inherited ACL.
- It only shows on a machine where the folder does not exist yet: a first install, or a feature
  that adds a new subfolder to an existing install.

## WRONG
```go
dir := filepath.Join(os.Getenv("PROGRAMDATA"), "Vendor", "tools")
os.MkdirAll(dir, 0o700)        // nil if a user already created it; mode is ignored on Windows
setDACL(dir, "D:P(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)") // owner unchanged; follows a junction
download(filepath.Join(dir, "setup.exe"))
run(filepath.Join(dir, "setup.exe"))                // SYSTEM runs a file from a user-owned tree
```

## RIGHT
```go
// 1. Refuse a reparse point on the folder and on every existing ancestor up to the drive root.
for _, p := range ancestors(dir) { // dir, its parent, ... , C:\
	attrs, err := windows.GetFileAttributes(windows.StringToUTF16Ptr(p))
	if err == nil && attrs&windows.FILE_ATTRIBUTE_REPARSE_POINT != 0 {
		return fmt.Errorf("%s is a reparse point", p)
	}
}

// 2. Create the folder with its owner and protected DACL in the same call.
sd, _ := windows.SecurityDescriptorFromString("O:BAD:P(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)")
sa := &windows.SecurityAttributes{
	Length:             uint32(unsafe.Sizeof(windows.SecurityAttributes{})),
	SecurityDescriptor: sd,
}
err := windows.CreateDirectory(windows.StringToUTF16Ptr(dir), sa)

// 3. If it already existed, it is trusted only when SYSTEM or Administrators own it.
if errors.Is(err, windows.ERROR_ALREADY_EXISTS) {
	if !ownedBySystemOrAdministrators(dir) {
		return errors.New("folder exists with an untrusted owner; refusing to use it")
	}
}
```

## NOTES
- Test for `FILE_ATTRIBUTE_REPARSE_POINT`. Go's `os.ModeSymlink` misses directory junctions; see
  [Go ModeSymlink does not identify every Windows reparse point](go-mode-symlink-misses-windows-reparse-points.md).
- Decide what an untrusted existing folder means. Refusing is safe but lets any user block the
  feature on that PC by creating an empty folder. Taking ownership instead is only safe after the
  reparse check, and anything already inside the folder must be treated as hostile.
- The check and the use are separate calls, so a path-based check narrows the race and does not
  close it. For the files that matter (an installer SYSTEM will run), verify the file itself
  (hash or signature) immediately before running it.
- A guard on a folder that existing installs already use should first ship logging only. A
  refusal there stops the feature on every machine whose folder predates the guard.
- This was found in a security review of new agent code and fixed before release. The WRONG
  pattern passes every functional test, because tests never pre-plant the folder.
- Related: [Per-user secrets in ProgramData are readable by every account, and a pre-planted file survives a DACL fix](programdata-per-user-secrets-acl.md),
  [Privileged cleanup must not walk user-writable trees by path](privileged-cleanup-toctou-link-redirect.md).
