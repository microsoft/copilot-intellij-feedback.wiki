# Configure the native cache path with `PKG_NATIVE_CACHE_PATH`

`PKG_NATIVE_CACHE_PATH` is an environment variable that changes where GitHub Copilot's packaged language server extracts native modules and runtime binaries before loading or running them. It can help when the default cache location is not writable or your organization's security policy blocks executable code from that location.

This setting applies to the standalone language server executable used by the GitHub Copilot plugin for JetBrains IDEs. It does not control native-addon loading in the JavaScript npm distribution (`@github/copilot-language-server`), which loads those addons directly from `node_modules`.

## Default location

When the variable is unset or empty, the cache base is `.cache` in your home directory:

| Platform | Default cache directory |
| --- | --- |
| Windows | `%USERPROFILE%\.cache\pkg` |
| macOS / Linux | `~/.cache/pkg` |

Set the variable to an **absolute base directory**, not to its `pkg` subdirectory. For example, setting it to `D:\CopilotCache` puts cached files under `D:\CopilotCache\pkg`. Native addons are stored in content-specific subdirectories, such as `pkg\<hash>\<addon>.node`.

## Choose a directory

The account running the IDE must be able to create directories and write files there. The operating system and security software must also allow loading native libraries and executing the cached binaries.

On a managed device, ask IT for an approved location and any required permissions. Moving the cache to another arbitrary folder may still be blocked by AppLocker, Windows Defender Application Control (WDAC), or other endpoint protection. **This variable does not bypass security policy.**

## Set the variable before starting the IDE

The language server must receive the variable when it starts. Set it in the environment used to launch the IDE, then fully exit and restart the IDE. Setting it only in the IDE's integrated terminal or a project's Run/Debug configuration does not change the already-running IDE or language server.

If you use JetBrains Toolbox or another launcher, make sure that launcher also receives the updated environment.

### Windows

For a one-session check in PowerShell:

```powershell
$env:PKG_NATIVE_CACHE_PATH = 'D:\CopilotCache'
```

Replace `D:\CopilotCache` with your approved directory, then start the IDE executable from **that same PowerShell session**, with any existing IDE instance fully closed.

To persist the setting for your Windows user account:

```powershell
[Environment]::SetEnvironmentVariable('PKG_NATIVE_CACHE_PATH', 'D:\CopilotCache', 'User')
```

Restart the IDE and its launcher. Existing processes retain their old environment; if the new value is not picked up, sign out of Windows and sign back in.

### macOS / Linux

In a terminal:

```sh
export PKG_NATIVE_CACHE_PATH='/path/to/approved-cache'
```

Replace `/path/to/approved-cache` with your approved directory, then launch the IDE executable directly from **that same terminal**, with any existing IDE instance fully closed.

For persistent configuration, set the variable in the environment used by your IDE launcher. An `export` in a shell startup file does not necessarily reach an IDE started from Finder, a desktop shortcut, or Toolbox.

## Troubleshooting native-module load failures

Errors such as `ERR_DLOPEN_FAILED` or `Module did not self-register` can occur when loading a native module. A path under `.cache\pkg` is the default location, not proof that the cache path is incorrect.

1. Check whether the cache directory is writable and whether your security software reports a blocked library or executable.
2. If the failure is location-related, set `PKG_NATIVE_CACHE_PATH` to an IT-approved directory and restart the IDE and launcher.
3. Reproduce the problem and check the native-module path in the [Copilot debug logs](https://github.com/microsoft/copilot-intellij-feedback/wiki/How-to-enable-debug-logging-for-Copilot-plugin-in-JetBrains-IDEs), if one is reported. It should be under the new base directory. Files in the old cache are not moved automatically.
4. If loading still fails from the new directory, investigate other causes. An incompatible native module or a module loaded more than once can also produce registration errors; changing the cache path will not fix those problems.

Do not disable endpoint protection to test this setting. If you report an issue, include your IDE and Copilot plugin versions, operating system and architecture, and the relevant error, with sensitive information removed.

## Similarly named variables

| Variable | Purpose |
| --- | --- |
| `PKG_NATIVE_CACHE_PATH` | Runtime cache base for extracted native modules and binaries. Use this for cache-location problems. |
| `PKG_NATIVE_CACHE_BASE` | Not a supported environment variable. Setting it has no effect. |
| `PKG_CACHE_PATH` | Build-time cache used when packaging an executable with `pkg`. It does not change the running plugin's native cache. |

## Restore the default

Remove `PKG_NATIVE_CACHE_PATH` from the environment or configuration where you set it, then restart the IDE and launcher.

On Windows, remove a persisted user setting with:

```powershell
[Environment]::SetEnvironmentVariable('PKG_NATIVE_CACHE_PATH', $null, 'User')
```

If you also set it in the current PowerShell session, remove that value with `Remove-Item Env:\PKG_NATIVE_CACHE_PATH`. On macOS / Linux, use `unset PKG_NATIVE_CACHE_PATH` for the current shell and remove any persistent launcher or shell configuration.

## Further reading

[yao-pkg/pkg](https://github.com/yao-pkg/pkg) documents the executable packaging used for native-module extraction.
