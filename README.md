# <img src="assets/NSS-128x128.png" align="left" />nsign

[![Build](https://github.com/nefarius/NSign/actions/workflows/build.yml/badge.svg)](https://github.com/nefarius/NSign/actions/workflows/build.yml)
[![NuGet](https://img.shields.io/nuget/v/Nefarius.Tools.NSign.svg)](https://www.nuget.org/packages/Nefarius.Tools.NSign)
[![NuGet downloads](https://img.shields.io/nuget/dt/Nefarius.Tools.NSign.svg)](https://www.nuget.org/packages/Nefarius.Tools.NSign)
[![GitHub release](https://img.shields.io/github/v/release/nefarius/NSign.svg)](https://github.com/nefarius/NSign/releases)

Silent Authenticode signer for a SafeNet Authentication Client hardware token.

> [!TIP]
> Drop-in replacement for the Windows SDK `signtool sign` argv that SignRelay (and similar agents) already emit.

`nsign` injects the token PIN into the SafeNet CNG KSP through the CNG `SmartCardPin` property (`NCRYPT_PIN_PROPERTY`) and performs private-key operations with `NCRYPT_SILENT_FLAG`, then signs via `SignerSignEx3`. The SafeNet PIN dialog is not shown. PIN-change and PIN-expiry dialogs are **not** automated; those stay a manual operator task.

## Features

- `signtool`-compatible `sign` verb (`/` or `-` prefixes).
- PIN stored in the current user's Windows Credential Manager (DPAPI) for later logon sessions of that same user on this computer.
- One process unlocks the token once and signs every file on the command line.
- RFC3161 timestamping (`/tr`, `/td`).
- `list-certs` and `verify` helpers.

## Limitations

- Windows x64 only. The agent/token path is a Windows smart-card KSP.
- Requires SafeNet Authentication Client and a connected token (USB, USB-over-IP, etc.).
- Unknown `signtool` flags are **rejected** (nonzero exit). Supported flags are listed under [CLI](#cli).
- Credential Manager generic credentials persist for later logon sessions of **the same Windows user on this computer** and are readable by any process running as that user. Other users cannot read them. This is not isolation from same-user malware.
- Running a signing service as the token-owning interactive user lets the service see that user's cert store and PIN vault. That is a privilege trade-off, not a hardening step.
- `NCRYPT_SILENT_FLAG` is applied on `NCryptSignHash`, not on the PIN `SetProperty` call. If the token requires UI (PIN change / expiry), the silent sign fails instead of prompting.

## Supported systems

| Component | Supported |
| --- | --- |
| OS | Windows 10/11, **x64** |
| SDK (source build / pack / standalone publish) | [.NET SDK 10.x](https://dotnet.microsoft.com/download/dotnet/10.0) (project includes `net10.0`) |
| SDK (`dotnet tool` install / update) | .NET SDK 8.x, 9.x, or 10.x |
| Runtime (global/local tool) | Matching .NET 8, 9, or 10 **runtime** on Windows x64 |
| Token stack | SafeNet Authentication Client (tested with 10.9.x) + SafeNet Smart Card Key Storage Provider |
| Timestamp | RFC3161 HTTP(S) timestamp servers |

Other architectures, non-Windows hosts, and non-SafeNet KSPs are out of scope. `dotnet tool` is an SDK feature; a runtime-only install cannot install or update the package.

## Installation

### .NET tool

```powershell
dotnet tool install -g Nefarius.Tools.NSign
```

This puts the `nsign` shim on `PATH` (typically `%USERPROFILE%\.dotnet\tools\nsign.exe`). Requires a .NET 8, 9, or 10 **SDK** on Windows x64.

```powershell
dotnet tool update -g Nefarius.Tools.NSign
dotnet tool uninstall -g Nefarius.Tools.NSign
```

Local (repo-scoped) install:

```powershell
dotnet new tool-manifest
dotnet tool install Nefarius.Tools.NSign
```

### Local package (before nuget.org)

```powershell
dotnet pack .\src\nsign\nsign.csproj -c Release -o .\artifacts\nupkg
dotnet tool install -g --add-source .\artifacts\nupkg Nefarius.Tools.NSign
```

### Standalone exe

Tagged releases attach a self-contained `win-x64` zip (`nsign-<version>-win-x64.zip` plus SHA-256 checksums) under [GitHub Releases](https://github.com/nefarius/NSign/releases).

To publish locally for hosts that should not depend on a shared .NET runtime (SignRelay agents, air-gapped machines):

```powershell
dotnet publish .\src\nsign\nsign.csproj -c Release -f net10.0 -p:PublishProfile=Standalone-win-x64
```

Output: `.\artifacts\nsign\nsign.exe`.

## Quick start

1. Install the tool or publish the standalone exe (see [Installation](#installation)).
2. Store the token PIN in the **current user's** Credential Manager:

   ```powershell
   nsign set-pin
   ```

   Target name: `SafeNet:CodeSign`. Re-run after you change the PIN in SafeNet Authentication Client or your password manager.

3. Confirm the signing certificate is visible:

   ```powershell
   nsign list-certs
   ```

   The private-key provider should be `SafeNet Smart Card Key Storage Provider`. Certificates must include the code-signing EKU (`1.3.6.1.5.5.7.3.3`).

4. Sign (pass `/sha1` or `/n`; there is no baked-in default certificate):

   ```powershell
   nsign sign /v /fd sha256 /sha1 <thumbprint> /tr http://timestamp.digicert.com /td sha256 C:\Temp\sample.exe
   ```

5. Verify:

   ```powershell
   nsign verify C:\Temp\sample.exe
   ```

   (`verify` shells out to Windows SDK `signtool verify /pa /v`.)

Standalone publish uses `.\artifacts\nsign\nsign.exe` in place of `nsign`.

## SignRelay integration

No SignRelay source changes. Point the agent at `nsign.exe`; the default SignRelay
installation can continue to run as `LocalSystem` with `SigningExecution=Auto`.

| Setting | Value |
| --- | --- |
| `SignRelayAgent__SignToolPath` | Full path to `nsign.exe` — either the global-tool shim (`<console-user-profile>\.dotnet\tools\nsign.exe`) or the standalone publish output |
| `SignRelayAgent__SigningExecution` | `Auto` (the SignRelay default) |
| `SignRelayAgent__CertificateThumbprint` | SHA-1 thumbprint of the token cert (or use subject) |
| `SignRelayAgent__CertificateSubjectName` | Subject substring, if you prefer `/n` |
| `SignRelayAgent__TimestampServerUrl` | RFC3161 URL (SignRelay default is DigiCert) |

On an existing agent installation, update
`%ProgramData%\SignRelay\Agent\agent.settings.json` as well. Its machine settings can
override values supplied through `appsettings.json` or environment variables; leaving
`SigningExecution=SameProcess` there would still run `nsign` as `LocalSystem`. After
updating it, confirm the service's **Log On** account is still `LocalSystem`, restart the
service, and confirm that the startup log reports `Mode=Auto`.

`SignToolPath` is treated literally: SignRelay does **not** expand environment-variable
references such as `%USERPROFILE%`. While signed in as the console user, run
`Join-Path $env:USERPROFILE '.dotnet\tools\nsign.exe'` in PowerShell and copy its full
output as the setting value (escaping backslashes as `\\` in JSON). Do not assume the
profile is under `C:\Users`. If the configured file does not exist, SignRelay silently
falls back to another `signtool.exe` found on its search path; confirm the startup log
reports `SignTool=explicit path`.

A Windows service does not inherit an interactive user's `PATH`. Prefer the full shim or standalone path over a bare `nsign` command name.

With the default `LocalSystem` service and `Auto` execution, SignRelay launches `nsign`
as the active physical-console user. That user must be logged on and must own the token,
the `CurrentUser\My` certificate, and the `SafeNet:CodeSign` credential created by
`nsign set-pin`. RDP-only sessions are not supported by SignRelay's interactive launcher.
For production, prefer a dedicated console signing account over a daily-driver account,
because any process running as that user can access the stored PIN.

For unattended signing without a logged-on console user:

1. Use a dedicated signing account. Install the global tool as that account and configure
   its full profile path, or deploy the standalone executable somewhere that account can
   read.
2. Make the signing certificate available in that account's `CurrentUser\My` store. Run
   `nsign list-certs` as that account (using the full executable path when necessary) and
   confirm that the certificate and SafeNet private-key provider are listed.
3. Grant the account **List folder** access, applying to the
   `%ProgramData%\SignRelay\Agent` directory only, so the configuration file watcher can
   run. Grant it read access specifically to `agent.settings.json` and modify access to
   the `logs` directory. Preserve the existing `SYSTEM` and Administrators access, and
   do not grant other users access to the settings file because it contains the relay
   token.
4. Change the service's **Log On** account to the signing account and set
   `SigningExecution=SameProcess` in the machine settings file.
5. Run `nsign set-pin` as that same account. For a standalone executable whose directory
   is not on `PATH`, invoke its full path instead:
   `& '<full path to nsign.exe>' set-pin`.
6. Restart the service, verify its **Log On** account is the dedicated signing account,
   and confirm that the startup log reports both `Mode=SameProcess` and
   `SignTool=explicit path`.

If the signing account is replaced or the service returns to `LocalSystem`, remove the
old account's explicit grants from the settings file and Agent directories so it no
longer has access to the relay token or logs.

Do not combine `LocalSystem` with `SameProcess`: `LocalSystem` cannot see another user's
Credential Manager or Current User certificate store.

The agent already emits:

```
sign /v /fd sha256 [/sha1 <thumb>] [/n <subject>] [/tr <url> /td sha256] <file>
```

`nsign` accepts that argv. Exit code `0` is success; the agent only inspects the exit code.

## CLI

| Command | Purpose |
| --- | --- |
| `nsign sign` | Authenticode-sign one or more files |
| `nsign set-pin` | Prompt once (masked) and write Credential Manager |
| `nsign list-certs` | List `CurrentUser\My` code-signing certs and KSP |
| `nsign verify` | `signtool verify /pa /v` wrapper |

`sign` options (each accepts `/x`, `-x`, and `--x` where registered):

| Flag | Meaning |
| --- | --- |
| `/v` | Verbose status |
| `/fd` | File digest (default `sha256`) |
| `/td` | Timestamp digest (default `sha256`) |
| `/sha1` | Certificate thumbprint |
| `/n` | Certificate subject substring |
| `/tr` | RFC3161 timestamp URL (default `http://timestamp.digicert.com`) |
| `/as` | Append signature |
| `/d`, `/du` | Description and description URL |

Either `/sha1` or `/n` is required. The selected certificate must have the code-signing EKU.

## Build

Prerequisites:

- .NET SDK **10.x** (required to build, pack, and publish because the project targets `net10.0`)
- Windows x64
- Windows SDK (only required for `nsign verify`, which locates `signtool.exe`)

```powershell
dotnet restore nsign.sln
dotnet format nsign.sln --verify-no-changes
dotnet build nsign.sln -c Release --no-restore
dotnet test nsign.sln -c Release --no-build
dotnet pack .\src\nsign\nsign.csproj -c Release --no-build -o .\artifacts\nupkg
dotnet publish .\src\nsign\nsign.csproj -c Release -f net10.0 -p:PublishProfile=Standalone-win-x64
```

Package version comes from [MinVer](https://github.com/adamralph/minver) (`v`-prefixed tags). Untagged builds pack as `0.0.0-alpha.0.N`. See [CONTRIBUTING.md](CONTRIBUTING.md) for style and hardware-test notes.

## Security notes

- The PIN never appears on the command line. It is read by `set-pin` and stored as a generic Windows credential.
- Managed strings cannot be reliably wiped. `nsign` keeps the PIN in a disposable `char[]` and zeros that buffer (and the CredWrite blob) after use. This reduces residual copies; it does not make the PIN disappear from process memory.
- Same-user processes can `CredRead` `SafeNet:CodeSign`. The credential persists across later logons of that user on this machine; other Windows users cannot read it. Treat the Windows login that runs `nsign` as the security boundary.
- Report security issues privately; see [SECURITY.md](SECURITY.md).
- If the token would need UI, silent signing returns a mapped error (wrong/blocked PIN, PIN change required, token missing) and a nonzero exit code.

## Support policy

- Use the issue tracker for defects and concrete improvements to this repository.
- Token hardware, SafeNet Authentication Client versions, USB-over-IP, and certificate issuance are operator concerns.
- Issues without reproduction details or requests outside the documented Windows/SAC scope may be closed.

## License

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE).

Copyright (c) 2026 Benjamin Höglinger-Stelzer.

Third-party notices: [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

## Legal / trademark notes

**Windows**, **.NET**, **Authenticode**, **SafeNet**, and **SafeNet Authentication Client** are trademarks of their respective owners. References here are for identification only.

## Sources and credits

- Authenticode `SignerSignEx3` interop and digest-callback flow: [AzureSignTool](https://github.com/vcsjones/AzureSignTool) (MIT)
- CLI: [System.CommandLine](https://learn.microsoft.com/en-us/dotnet/standard/commandline/) 2.0.11
- Typical consumer: [SignRelay](https://github.com/nefarius/SignRelay) (optional; this repo does not depend on it)
