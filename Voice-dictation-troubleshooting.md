# Voice dictation troubleshooting

This page is for voice dictation in **GitHub Copilot for JetBrains IDEs**.

## Before you troubleshoot

- **IDE requirement:** JetBrains IDE **2026.1 or later (build 261+)**, with a Copilot plugin version that includes voice dictation. Installing additional dependencies does not enable this feature on older IDE builds.
- **macOS x64 is not supported.** This includes Intel Macs and an x64 IDE running under Rosetta on Apple Silicon. On macOS, use Apple Silicon with a native ARM64 IDE/runtime.

The fixes below address runtime startup, model preparation, and microphone access; they do not enable dictation on an unsupported IDE or architecture.

A model preparation or download error does **not always mean a network problem**. A missing native library can prevent the speech runtime from starting before model catalog access or downloading begins. Conversely, a generic library-load error alone does not identify which dependency is missing.

## Quick checks

1. Record your Copilot plugin version from **Settings > Plugins > Installed > GitHub Copilot**, and your IDE/runtime information from **Help > About**.
2. Check the IDE runtime architecture, not just the computer's CPU. `aarch64`/`arm64` means ARM64; `amd64`/`x86_64` means x64. Native libraries must match the process that loads them.
3. Read the error details, if available. Identify whether the failure concerns runtime startup, model catalog/download, or microphone access.
4. For recording problems, first confirm that the operating system shows an input device and can record from it.

| Symptom | Start here |
| --- | --- |
| A Windows native DLL cannot load | [Windows runtime dependencies](#windows-runtime-dependencies) |
| `libatomic.so.1` is missing on Ubuntu ARM64 | [Linux runtime dependencies](#linux-runtime-dependencies) |
| No microphone is available, or the selected microphone is unavailable | [Microphone and recording problems](#microphone-and-recording-problems) |
| Catalog or download access fails after the runtime starts | [Model catalog and download problems](#model-catalog-and-download-problems) |
| The cause is unclear or a suggested fix does not help | [Collect diagnostic information](#collect-diagnostic-information) |

## Windows runtime dependencies

Expand the section matching your **IDE/runtime architecture**.

<details>
<summary><strong>Windows x64</strong></summary>

### Windows x64

The speech runtime requires Visual C++ runtime libraries. A missing dependency can produce a DLL load failure or:

```text
The specified module could not be found.
```

The named DLL can be present while one of its dependencies is missing. However, this error can also have other causes, including architecture or loader search-path problems. Do not assume every DLL load failure is caused by Visual C++.

For an x64 IDE/runtime, install or repair the latest [Microsoft Visual C++ Redistributable for x64](https://aka.ms/vc14/vc_redist.x64.exe).

[ONNX Runtime's installation requirements](https://onnxruntime.ai/docs/install/#requirements) recommend the latest Visual C++ runtime for Windows builds. Many computers already have this prerequisite; working on another computer does not mean the dependency is unnecessary.

After installation:

1. Follow any reboot request from the installer.
2. Fully close and reopen the IDE.
3. Retry model preparation in the Copilot voice dictation settings.

Installation may require administrator approval. On a managed device, ask IT to install the runtime. Do not copy individual DLLs from another computer or replace DLLs inside the IDE's bundled Java runtime.

</details>

<details>
<summary><strong>Windows ARM64</strong></summary>

### Windows ARM64

The native ARM64 speech runtime also requires Visual C++ runtime libraries. A DLL can be present while one of its dependencies is missing, but a general load error alone does not prove that Visual C++ is the cause.

For a native ARM64 IDE/runtime, install or repair the latest [Microsoft Visual C++ Redistributable for ARM64](https://aka.ms/vc14/vc_redist.arm64.exe).

On a Windows 11 ARM64 environment, installing this prerequisite resolved a speech-runtime startup failure and allowed model preparation and transcription to work.

Choose the runtime appropriate to the IDE process architecture. Microsoft also documents that its current x64 Redistributable installer includes ARM64 binaries; check the [official download documentation](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) rather than relying only on an installer's filename.

After installation:

1. Follow any reboot request from the installer.
2. Fully close and reopen the IDE.
3. Retry model preparation in the Copilot voice dictation settings.

Installation may require administrator approval. On a managed device, ask IT to install the appropriate runtime. Do not copy individual DLLs from another computer or replace DLLs inside the IDE's bundled Java runtime.

</details>

## Linux runtime dependencies

<details>
<summary><strong>Ubuntu ARM64: missing libatomic.so.1</strong></summary>

### Ubuntu ARM64: missing `libatomic.so.1`

On **Ubuntu 24.04.4 LTS with a native ARM64 IDE/runtime**, the following error prevented the local speech runtime from loading before a model download began:

```text
libatomic.so.1: cannot open shared object file: No such file or directory
```

Installing the official Ubuntu package **`libatomic1:arm64`** resolved this specific failure. Model download and voice transcription subsequently worked.

Run the following in the **Ubuntu environment where the IDE runs**, not on a separate host computer. First confirm the native package architecture:

```sh
dpkg --print-architecture
```

For the native ARM64 case described above, this should print `arm64`. Then install the missing dependency:

```sh
sudo apt-get update
sudo apt-get install libatomic1:arm64
```

Confirm that the package is installed:

```sh
dpkg-query -W -f='${Package} ${Architecture} ${Status}\n' libatomic1:arm64
```

Retry model preparation in the IDE. If the IDE still reports the previous error, close and reopen it before retrying.

The Ubuntu release above describes the environment in which this repair was confirmed; it is **not a minimum Ubuntu, glibc, or package-version requirement**.

Installing `libatomic1` does not configure an audio input device or remote microphone redirection.

</details>

<details>
<summary><strong>Linux x64 and other Linux configurations</strong></summary>

### Other Linux configurations

On a native Ubuntu/Debian installation, APT normally selects the native architecture when installing `libatomic1` without an architecture suffix. Do not assume that this is the correct package for an emulated or mixed-architecture IDE process.

Package names and availability differ across distributions. Use your distribution's supported package manager to resolve the specific missing library for the IDE/runtime architecture. Do not apply an ARM64 package command to an x64 installation, replace system libraries manually, or assume that installing `libatomic1` fixes all model preparation failures. Other Linux configurations have not been verified by the case described here.

Installing `libatomic1` does not configure an audio input device or remote microphone redirection.

</details>

## macOS

<details>
<summary><strong>macOS ARM64 (Apple Silicon)</strong></summary>

### macOS ARM64

Use a native ARM64 IDE/runtime. macOS x64, including an x64 IDE under Rosetta, is not supported for voice dictation.

For recording problems, check **System Settings > Privacy & Security > Microphone** and allow access for the application that runs the IDE. Try the microphone test or start dictation to trigger a permission request if needed, then reopen the IDE after changing permissions.

For a native library or `.dylib` load failure, check the IDE/runtime architecture and use the appropriate Copilot plugin distribution. A general load error is not evidence that a particular package is missing.

No additional macOS native dependency installation workaround is established by this guide. Do not apply the Windows Visual C++ installers or Linux package commands to macOS. If a native startup failure remains, collect the error details and report it.

</details>

## Other problems and diagnostics

<details>
<summary><strong>No microphone, unavailable input device, or recording permissions</strong></summary>

### Microphone and recording problems

If the operating system reports **no input devices**, Copilot cannot record audio. Resolve device availability first; reinstalling or downloading the speech model will not create a microphone.

1. Confirm that the operating system lists a working input device. On Windows, check **Settings > System > Sound > Input**; on Ubuntu, check the system sound settings; on macOS, check **System Settings > Sound > Input**.
2. Check operating-system microphone permissions. On Windows, include the option allowing desktop apps to access the microphone.
3. Select an available input device in the Copilot voice dictation settings. Re-select it if a headset was disconnected or the device changed.
4. Run **Test Mic**, if available, before trying transcription.

</details>

<details>
<summary><strong>Remote Desktop and virtual machine microphone redirection</strong></summary>

### Remote Desktop and virtual machines

Audio output redirection does not automatically enable microphone input redirection. Seeing a **Remote Audio** output device is not proof that a remote session has a microphone.

For a Windows Remote Desktop Connection (`mstsc`):

1. On the computer initiating the connection, confirm that a microphone is available.
2. Open **Show Options > Local Resources > Remote audio > Settings**.
3. Under **Remote audio recording**, select **Record from this computer**.
4. Disconnect and reconnect, allowing microphone/audio recording device redirection when prompted.
5. Confirm that the remote operating system now shows an input device, then retry the microphone test.

If you connect using an `.rdp` file, the corresponding input-redirection setting is:

```text
audiocapturemode:i:1
```

See Microsoft's [audio capture RDP property documentation](https://learn.microsoft.com/en-us/azure/virtual-desktop/rdp-properties#audiocapturemode). Host or organizational policy can override client settings; ask your administrator if recording redirection is blocked.

If the connection passes through another remote desktop, input redirection must work along the entire connection path. For Linux/xrdp sessions, the server also needs working audio input integration; the client setting alone might not create a Linux input device. Confirm device availability in the remote operating system before troubleshooting Copilot.

</details>

<details>
<summary><strong>Model catalog or download access fails</strong></summary>

### Model catalog and download problems

If the runtime starts successfully but catalog access or downloading fails:

- Check the detailed error for connectivity, proxy, certificate, disk-space, or write-permission failures.
- Check available disk space and whether the reported model/cache location is writable.
- On managed devices, share the specific error with IT to determine whether network or security policy blocks the request.

Do not disable security controls, certificate validation, or endpoint protection as a general troubleshooting step. Avoid deleting caches unless the error establishes a cache problem and you have instructions appropriate to that failure.

If details identify a missing native library, resolve that dependency first; network troubleshooting cannot fix a runtime that has not started.

</details>

<details>
<summary><strong>Collect diagnostic information and report an issue</strong></summary>

### Collect diagnostic information

If the issue remains, [report it in the public feedback repository](https://github.com/microsoft/copilot-intellij-feedback/issues). Include:

- Copilot plugin version, IDE version/build, OS version, and IDE/runtime architecture.
- Whether the failure occurs during runtime startup, catalog/model preparation, microphone testing, or transcription.
- The exact error message and the relevant timestamp.
- Whether the operating system can record from the selected microphone.
- Whether you are using a local desktop, VM, or remote desktop session.
- The actions you tried and what changed.

The [plugin version guide](https://github.com/microsoft/copilot-intellij-feedback/wiki/Get-plugin-version) and [debug logging guide](https://github.com/microsoft/copilot-intellij-feedback/wiki/Enable-debug-logging) explain how to collect version information and locate IDE logs.

**Review all attachments before posting publicly.** Remove credentials, tokens, dictated text, project/source content, private repository references, account details, machine addresses, and sensitive file paths. Prefer the relevant sanitized error excerpt to uploading an entire diagnostic archive.

</details>
