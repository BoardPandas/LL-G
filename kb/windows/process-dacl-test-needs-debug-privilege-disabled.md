---
tech: windows
tags: [dacl, openprocess, sedebugprivilege, ci, github-actions, testing, security]
severity: medium
---
# Testing a process DACL: an administrator's debug privilege ignores it, so drop privileges in the test first

## PROBLEM
A process can put a DACL on itself so that other programs of the same user cannot read
its memory. A test that calls `OpenProcess(PROCESS_VM_READ, ...)` and expects
`ERROR_ACCESS_DENIED` gives the wrong answer when the caller has `SeDebugPrivilege`
enabled, because that privilege bypasses the DACL. GitHub's hosted Windows runners run
as an administrator. The DACL is fine, but the test says it is not.

The opposite mistake is quieter: `OpenProcess` fails for many reasons (wrong process id,
process already gone), so a test that only checks for a failure can pass with no DACL at all.

## WRONG
```rust
// In the second process, on an administrator's CI runner
let process = unsafe { OpenProcess(PROCESS_VM_READ, 0, pid) };
assert!(process.is_null());
```

## RIGHT
```rust
// 1. Become what an ordinary program is.
let mut token = null_mut();
unsafe {
    assert_ne!(OpenProcessToken(GetCurrentProcess(), TOKEN_ADJUST_PRIVILEGES, &mut token), 0);
    let disable_all = 1;
    assert_ne!(AdjustTokenPrivileges(token, disable_all, null(), 0, null_mut(), null_mut()), 0);
    CloseHandle(token);
}
// 2. Positive control: the same call SUCCEEDS before the target protects itself.
// 3. Then it must fail, and for the right reason.
let process = unsafe { OpenProcess(PROCESS_VM_READ, 0, pid) };
assert!(process.is_null());
assert_eq!(unsafe { GetLastError() }, ERROR_ACCESS_DENIED);
```

## NOTES
- Run the attack from a second process. A process always gets full access to itself
  through `GetCurrentProcess()`.
- Test `WRITE_DAC` and `WRITE_OWNER` as well. A program that can rewrite the DACL is not
  locked out. The owner gets `WRITE_DAC` implicitly unless the DACL has an entry for
  `OWNER RIGHTS` (`S-1-3-4`).
- A DACL does not stop administrators, or a program that opened a handle earlier.
