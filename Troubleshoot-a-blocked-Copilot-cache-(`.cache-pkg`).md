# Move Copilot's cache with `PKG_NATIVE_CACHE_PATH`

## Audience and scenarios

**Most users do not need this setting.** This page is for JetBrains IDE users whose Copilot cannot start or work normally because:

- File permissions prevent Copilot from writing to its default cache.
- On a managed device, IT or security logs confirm that security policy blocks loading libraries or running binaries from that cache.

You may see `ERR_DLOPEN_FAILED` or `Module did not self-register` in Copilot logs. **Those errors alone do not mean you need to change the cache location**; they can have other causes. This setting does not help with sign-in, networking, or missing-model issues.

## What does it change?

`PKG_NATIVE_CACHE_PATH` changes where Copilot stores the native libraries and binaries it needs to run. The default is `%USERPROFILE%\.cache\pkg` on Windows or `~/.cache/pkg` on macOS / Linux.

The value is a **base directory**: setting it to `D:\CopilotCache` stores files under `D:\CopilotCache\pkg`. It does not move your projects or IDE caches.

## How to change it

Choose an absolute directory you can write to and are allowed to load libraries and run binaries from. On a managed device, **ask IT for an approved location**; choosing another random folder may still be blocked.

Fully close the IDE before following the steps below. Replace the example path with your chosen directory.

### Windows

In PowerShell, save the variable for your user account:

```powershell
[Environment]::SetEnvironmentVariable('PKG_NATIVE_CACHE_PATH', 'D:\CopilotCache', 'User')
```

Restart the IDE and JetBrains Toolbox if you use it. If the new value is not picked up, sign out of Windows and sign back in.

### macOS / Linux

In a terminal:

```sh
export PKG_NATIVE_CACHE_PATH='/path/to/approved-cache'
```

Launch the IDE executable directly from **that same terminal**. Setting this only in the IDE's integrated terminal will not work. IDEs started from Finder, desktop shortcuts, or Toolbox may not inherit your shell's variables.

## If Copilot still fails

Check the [Copilot debug logs](https://github.com/microsoft/copilot-intellij-feedback/wiki/How-to-enable-debug-logging-for-Copilot-plugin-in-JetBrains-IDEs). If a cache path is reported, it should use the new directory. If it does and the error remains, changing the cache location is not sufficient; share the error with IT or report an issue with your IDE and Copilot plugin versions, removing sensitive information from logs.
