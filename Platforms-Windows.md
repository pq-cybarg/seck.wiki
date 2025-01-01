# Platforms: Windows

Windows uses AppContainer + Job Object + a mitigation cascade as the boundary. Plan 16 ships the sandbox, the HANDLE-handoff orchestrator, the IExplorerCommand shellext, and the PowerShell wrapper — **code-only**: full end-to-end runtime testing happens in CI on `windows-2022`, not on the dev box.

## Requirements

- Windows 10 ≥ build 19041 (AppContainer baseline). Windows 11 works.
- Visual Studio 2022 Build Tools for the C++ shellext (`microsoft/setup-msbuild@v2` in CI).
- Rust toolchain (`rustup default stable`).
- ARM64 Windows: PRs welcome; we don't currently test it.

## Install

### From source

```powershell
# Rust workspace
cargo build --release --workspace

# C++ shellext
msbuild platform\windows\shellext\Seck.sln /p:Configuration=Release /p:Platform=x64
# → produces platform\windows\shellext\x64\Release\SeckShellExt.dll
```

### From release tarball

The signed installer ships seck.exe, the shellext DLL, and an MSIX sparse package that registers the right-click handler. Run from an elevated PowerShell:

```powershell
.\install-seck.ps1 -Version v0.1.0
```

The script verifies the SLH-DSA signature + SHA3-256 before installing. See [[Releases]].

## Sandbox details

`seck_sandbox::WindowsSandbox` provisions:

1. **AppContainer profile** — `Seck.Analyzer` per-app SID via `CreateAppContainerProfile` (idempotent — `ERROR_ALREADY_EXISTS` is fine).
2. **Restricted token** — `CreateRestrictedToken(DISABLE_MAX_PRIVILEGE, ...)` drops every group SID's permissions to "deny only".
3. **Job Object** — `CreateJobObjectW` + `SetInformationJobObject` with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE | JOB_OBJECT_LIMIT_DIE_ON_UNHANDLED_EXCEPTION`. Killing the parent kills the sandboxed child.
4. **Mitigation cascade** — `SetProcessMitigationPolicy(...)` for:
   - **ACG** (Arbitrary Code Guard — no JIT, no `VirtualAlloc(PAGE_EXECUTE)`)
   - **CIG** (Code Integrity Guard — only Microsoft-signed images may load)
   - **DEP** (Data Execution Prevention)
   - **ASLR** (Address Space Layout Randomization, force-on)
   - **EAF** (Export Address Filtering)
   - **Strict Handle Check** (catch use-after-close)
   - **Image-Load Policy** (refuse remote shares, refuse low-integrity)
   - **Extension-Point Disable** (AppInit DLLs, IME, etc.)
   - **Syscall Disable** (Win32k — we never call user32/gdi32)

The profile-hash is `SHA3-256("windows-appcontainer-v1" || SECK_APPCONTAINER_NAME || "acg|cig|dep|aslr|eaf|strict-handle|syscall-disable")` and is reported in every `sandbox_attestation`.

## HANDLE-handoff orchestrator

`crates/seck-host/src/orchestrator_windows.rs`:

```
host
  CreateFileW(path, GENERIC_READ, FILE_SHARE_READ, OPEN_EXISTING,
              FILE_FLAG_BACKUP_SEMANTICS, inheritable=TRUE)
  → file_handle

  InitializeProcThreadAttributeList(1 entry)
  UpdateProcThreadAttribute(PROC_THREAD_ATTRIBUTE_HANDLE_LIST, { file_handle })

  CreateProcessW(NULL, "seck.exe analyze --handle=<N>",
                 inherit=TRUE, EXTENDED_STARTUPINFO_PRESENT,
                 lpAttributeList=above)

  CloseHandle(file_handle)  // parent drops its copy; child has the only one
```

The HANDLE-list mechanism is the Windows analog of the Unix `dup2(fd,3) + close-everything-else` pattern. Nothing else is inherited; the path string never reaches `seck.exe`'s argv (the HANDLE value is passed numerically as `--handle=<N>`).

## IExplorerCommand shellext

`platform/windows/shellext/`:

- `SeckShellExt.vcxproj` — DLL: ControlFlowGuard, /MT, COMDAT folding, image-has-safe-exception-handlers (x86-only — explicitly omitted for x64, as `/SAFESEH` raises LNK1246 on x64).
- `SeckCommand.cpp` — `IExplorerCommand` implementation. Pinned CLSID `A8B0F0C0-8A41-4F8B-B2C2-6F2C5E2C0F01`. On `Invoke`, opens each selected item's HANDLE and `CreateProcessW`'s `seck.exe analyze --handle=<N>` with the HANDLE on the inheritance list.
- `AppxManifest.xml` — MSIX Sparse Package registration. Adds the "Analyze with seck" verb under `desktop4:FileExplorerContextMenus` for both `Type="*"` (files) and `Type="Directory"` (folders).

Link dependencies: `shlwapi.lib;ole32.lib;runtimeobject.lib` (the WinRT runtime symbol `RoOriginateError` is needed by WRL's `ClassFactory::LockServer`).

## PowerShell wrapper

`platform/windows/Seck.psm1`:

```powershell
function Invoke-Seck {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)][string]$Path,
        [ValidateSet('a','b')][string]$SandboxMode = 'a',
        [ValidateSet('json','terminal')][string]$Output = 'json'
    )
    & seck.exe analyze $Path --sandbox-mode=$SandboxMode --output=$Output
}
Export-ModuleMember -Function Invoke-Seck
```

```powershell
Import-Module C:\Program Files\seck\Seck.psm1
Invoke-Seck -Path C:\Users\me\Downloads\sus.exe
```

## Escape tests

`tests/escape-windows/`:

| Test | What it tries |
|---|---|
| `cannot_open_sam_hive` | open `C:\Windows\System32\config\SAM` |
| `cannot_spawn_cmd_exe` | (ignored — see below) |
| `cannot_create_socket` | `connect(2)` to localhost:1 |
| `cannot_open_winhello_db` | open `C:\Windows\System32\WinBio\Hello` |

`cannot_spawn_cmd_exe` is marked `#[ignore]`. CIG only blocks NON-Microsoft-signed images; `cmd.exe` IS Microsoft-signed and is allowed. The actual child-process restriction comes from `JOB_OBJECT_LIMIT_ACTIVE_PROCESS = 1` applied to the orchestrator-spawned child, which we don't enforce on the in-process probe. Re-enable after wiring the Job limit into `apply_self_lockdown`.

## Current Plan-16 status

- ✅ AppContainer / Job / mitigation cascade
- ✅ HANDLE-handoff orchestrator
- ✅ IExplorerCommand shellext + MSIX Sparse Package
- ✅ PowerShell wrapper
- ✅ Workspace cross-compiles cleanly on `x86_64-pc-windows-gnu`
- ✅ All Windows CI lanes green (`build` / `escape` / `shellext`)
- ⚠ `seck analyze` on Windows currently bails with a Plan-16-stub message — the CLI dispatch for `--handle=<N>` is not yet wired to `orchestrator_windows`. Use WSL2 for end-to-end analysis until that follow-up lands.

## See also

- [[Sandbox Modes]]
- [[Architecture#fd-handle-handoff]]
