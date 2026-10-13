## Cannot execute commands with run_in_terminal tool, throw NPE
Use Classic Terminal or upgrade IDE version to 252+. It is a known issue in Jetbrains, we are working with Jetbrains team on a new terminal API

## I cannot see models in model selector

Open https://github.com/settings/copilot, check if corresponding models are available and enabled. If a model is disabled, it will not be shown on the model selector. 
For models in the preview state, the visibility also depends on whether `Editor Preview Features` is enabled or not. Also check `telemetry.business.githubcopilot.com` accessibility, see [Case2](#I-cannot-see-Agent-mode-or-other-preview-features)

## I cannot see preview features
e.g., features like **Agent Mode** are not showing up.

Case 1. Visit https://github.com/settings/copilot to check if `Editor Preview Features` is enabled. If it's turned off, preview features won't be available.

Case 2. Check `telemetry.business.githubcopilot.com` accessibility. You might encounter a message like this in `idea.log`:

> Request to https://telemetry.business.githubcopilot.com/telemetry failed... FetchError: getaddrinfo ENOTFOUND

This typically means your system was unable to resolve the domain, often due to a network or DNS issue.
* Check firewall, VPN, or proxy settings that may block outbound requests.

* If custom DNS is used, try switching to a public DNS (e.g., Google DNS 8.8.8.8) to rule out resolution issues. Or add the following entry to the hosts file: `140.82.114.22 telemetry.business.githubcopilot.com`

* Check your `/etc/hosts` file (on macOS/Linux) or `C:\Windows\System32\drivers\etc\hosts` (on Windows) to ensure the domain isn't being redirected or blocked.


## How to invalidate IDE caches

Follow https://www.jetbrains.com/help/idea/invalidate-caches.html

## Networking issue

Follow https://docs.github.com/en/copilot/troubleshooting-github-copilot/viewing-logs-for-github-copilot-in-your-environment?tool=jetbrains#viewing-network-connectivity-diagnostics-logs to check connectivity to the required services first.

## How to enable debug logging for Copilot

See [wiki](https://github.com/microsoft/copilot-intellij-feedback/wiki/How-to-enable-debug-logging-for-Copilot-plugin-in-JetBrains-IDEs).

## Resolving the ENOSPC File Watcher Error on Linux

When a workspace is large, Linux's inotify watch limit can be exhausted, producing an `ENOSPC` error. Increase the limit as follows.

### Step 1: Check the current limit

```bash
cat /proc/sys/fs/inotify/max_user_watches
```

### Step 2: Increase the limit persistently

Append the new value to /etc/sysctl.conf (or create a file under /etc/sysctl.d/, e.g. /etc/sysctl.d/99-inotify.conf):

```
fs.inotify.max_user_watches=524288
```

### Step 3: Apply the new value

```bash
sudo sysctl --system
```

Memory Consideration

524288 is the maximum supported. Each watch consumes ~1,080 bytes, so full utilization costs roughly 540 MiB of kernel memory. On memory-constrained systems, choose a lower value.

## Native-module loading fails, or the default native cache is blocked

`PKG_NATIVE_CACHE_PATH` changes where Copilot extracts native modules and runtime binaries. If the default location is not writable or is blocked by security policy, use an IT-approved directory and restart the IDE and launcher. Changing the location does not fix every `ERR_DLOPEN_FAILED` or `Module did not self-register` error.

See [Configure the native cache path with `PKG_NATIVE_CACHE_PATH`](https://github.com/microsoft/copilot-intellij-feedback/wiki/Configure-the-native-cache-path) for platform-specific instructions and troubleshooting.

## To be added