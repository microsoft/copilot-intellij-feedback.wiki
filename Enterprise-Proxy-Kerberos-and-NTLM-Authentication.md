# Enterprise Proxy Authentication: Kerberos and NTLM (`Negotiate`)

Recent Nightly builds of the **GitHub Copilot** plugin for JetBrains IDEs include experimental support for multi-step HTTP proxy authentication, covering:

- **Kerberos (`Negotiate` / SPNEGO)** proxies, including proxies that reply to `407 Proxy Authentication Required` with `Connection: close`.
- **NTLM** proxies on Windows (both `Negotiate`-wrapped NTLM and Windows SSPI raw `NTLM` challenges) using your Windows Integrated Authentication session.

This behavior is **opt-in** while in testing so default proxy behavior remains unchanged until you enable it.

---

## 1. Install the Nightly Plugin Build

1. Download **`1.23.1-nightly.42115`** or a newer **`1.23.1-nightly.*`** (or **`1.24.0+`**) build matching your IDE platform (`-261`, `-253`, etc.) and OS/architecture from the [JetBrains Marketplace Nightly channel](https://plugins.jetbrains.com/plugin/17718-github-copilot--your-ai-pair-programmer/versions/nightly) (these builds bundle language server `1.582.0` or newer).
   > **Important:** Do **not** install **`1.23.x-rc.*`** builds (such as `1.23.0-rc.*`, `1.23.1-rc.*`, etc.), even though they appear on the Nightly channel — RC builds on the `1.23.x` line do **not** include these enterprise proxy authentication changes.
2. Install the downloaded ZIP from disk following [Install nightly version of Copilot plugin](https://github.com/microsoft/copilot-intellij-feedback/wiki/Install-nightly-version-copilot-plugin).

---

## 2. Enable the Experimental Proxy Flag

Choose **one** of the following options. Accepted values are `true` or `1` to enable, and `false` or `0` to disable (precedence: Custom VM Options > Custom Properties > Environment Variable).

### Option A: IDE Custom Properties (Recommended)

1. In your JetBrains IDE, open **Help -> Edit Custom Properties...** (click **Create** if prompted).
2. Add the following line (**without** a `-D` prefix):
   ```properties
   github.copilot.experimentalProxySupport=true
   ```
3. Save the file and **restart the IDE completely**.

### Option B: IDE Custom VM Options

1. In your JetBrains IDE, open **Help -> Edit Custom VM Options...**.
2. Add the following line:
   ```text
   -Dgithub.copilot.experimentalProxySupport=true
   ```
3. Save the file and **restart the IDE completely**.

### Option C: Environment Variable

Set the following environment variable before launching your IDE:

```text
GH_COPILOT_EXPERIMENTAL_PROXY_SUPPORT=1
```

- **Windows (PowerShell, current user):**
  ```powershell
  [Environment]::SetEnvironmentVariable("GH_COPILOT_EXPERIMENTAL_PROXY_SUPPORT", "1", "User")
  ```
- **macOS / Linux:** Export `GH_COPILOT_EXPERIMENTAL_PROXY_SUPPORT=1` in the environment that launches the IDE (note that desktop launchers may not read shell profile files like `~/.zshrc`; if unsure, use **Option A**).

After setting the variable, **restart the IDE completely** (and JetBrains Toolbox if you launch IDEs through Toolbox).

---

## 3. Configure Copilot Network & Proxy Settings

Open **Settings** (macOS: **Preferences**) -> **Tools** -> **GitHub Copilot** -> **Network**:

1. **Networking mode:** Set the **Networking** dropdown to **`Native`**.
   - `Native` routes requests through the native proxy authentication stack with multi-step Kerberos / NTLM support.
2. **Proxy settings:**
   - If your IDE already uses a **Manual HTTP proxy** (**Settings -> Appearance & Behavior -> System Settings -> HTTP Proxy**), Copilot can use it automatically.
   - If your IDE uses **Auto-detect proxy settings** or a **PAC URL** — or if you want Copilot to use a dedicated proxy host / bypass list — check **Customize HTTP proxy** and fill in:
     - **Host name:** Your proxy host name only, without `http://` (for example, `proxy.corp.example`).
     - **Port number:** Your proxy port (for example, `8080` or `3128`).
     - **No proxy for** *(optional)*: Comma-separated hosts/patterns that should bypass the proxy (for example, `*.corp.example, localhost, 127.0.0.1`).
     - **Proxy authentication:** Leave **unchecked** for Kerberos / NTLM Single Sign-On (Windows Integrated Authentication). Checking this sends Basic credentials instead of negotiating with your OS credentials.
3. **Override Kerberos Proxy Service Principal Name** *(optional)*:
   - Leave empty for most setups (Copilot defaults to `HTTP/<proxy-host>`).
   - Set an explicit SPN (for example, `HTTP/proxy.corp.example`) only if you connect to the proxy by IP address, through a load-balancer alias, or if your organization uses a non-default SPN.
4. Click **Apply** and **OK**, then **restart the IDE** so all Copilot processes pick up the updated proxy configuration.

---

## 4. Check `idea.log` to Confirm It Is Enabled

Open your IDE log via **Help -> Show Log in Explorer** (Windows), **Help -> Show Log in Finder** (macOS), or **Help -> Open Log in Editor**.

The verification lines below are logged at standard `INFO` / `WARN` level — you do **not** need to turn on verbose debug logging just to check whether the flag is active.

### Step A: Confirm the experimental flag is enabled

Search `idea.log` for `Experimental proxy support flag resolved`:

- **Enabled via Custom Properties (`idea.properties`) or Custom VM Options (expected):**
  ```text
  Experimental proxy support flag resolved (initial): experimentalProxySupport=true, source=system-property, key=github.copilot.experimentalProxySupport
  ```
- **Enabled via environment variable (expected):**
  ```text
  Experimental proxy support flag resolved (initial): experimentalProxySupport=true, source=env, key=GH_COPILOT_EXPERIMENTAL_PROXY_SUPPORT
  ```
- **Not enabled:**
  ```text
  Experimental proxy support flag resolved (initial): experimentalProxySupport=false, source=default
  ```
  If you see `false`, verify that you edited `idea.properties` (without a `-D` prefix) or VM options for the same IDE installation/version (or that the environment variable is visible to the IDE process) and fully restart the IDE.
- **Typo or invalid value warning:**
  ```text
  Ignoring unrecognized value for system property github.copilot.experimentalProxySupport; expected true, false, 1 or 0
  ```
  Fix the value to `true` or `1` and restart.

### Step B: Confirm which proxy settings Copilot is using

Search `idea.log` for `HTTP proxy settings prepared for the language server`:

- **Using Copilot's Customize HTTP proxy:**
  ```text
  HTTP proxy settings prepared for the language server (initial): source=plugin-custom-proxy, noProxyCount=0
  ```
- **Using IDE Manual HTTP proxy:**
  ```text
  HTTP proxy settings prepared for the language server (initial): source=ide-manual-http, noProxyCount=0
  ```
- **PAC or Auto-detect detected (proxy not forwarded automatically):**
  ```text
  HTTP proxy settings prepared for the language server (initial): source=none, reason=ide-pac, noProxyCount=0 (language server falls back to environment proxy variables)
  ```
  If you see `reason=ide-pac` or `reason=ide-auto-detect`, enable **Customize HTTP proxy** in Step 3 with your resolved proxy host and port (or configure `HTTPS_PROXY` / `HTTP_PROXY` and `NO_PROXY` environment variables) and restart the IDE.

You can also search for `Effective HTTP proxy configuration for the language server.` to verify the language server received your proxy URL (not `none` or `<invalid-proxy-url>`) and that `hasProxyAuthorization` is `false` for SSO Kerberos / NTLM.

### Step C: Collect detailed handshake logs (if it still fails)

If sign-in, completions, or chat still fail after Steps A and B look right:

1. Enable verbose logging using [Enable debug logging](https://github.com/microsoft/copilot-intellij-feedback/wiki/Enable-debug-logging).
2. Restart the IDE and reproduce the failure.
3. Search `idea.log` for:
   - `Proxy authentication starting`
   - `Proxy authentication succeeded:`
   - `Proxy authentication stopped:`
4. Remove any sensitive internal hostnames or corporate details before sharing logs on a public issue.

---

## 5. Known Limitations

- **Restart required:** Always restart the IDE after changing Custom Properties (`idea.properties`), Custom VM Options, environment variables, or proxy settings.
- **PAC / Auto-detect proxies:** Automatic PAC script resolution is not yet forwarded from IDE settings; configure the explicit proxy host and port under **Customize HTTP proxy** (or via `HTTPS_PROXY` / `HTTP_PROXY`).
- **macOS / Linux Kerberos tickets:** Make sure you have a valid Kerberos ticket (`klist` / `kinit`) before testing Kerberos / `Negotiate`.
- **Windows Entra ID-joined devices without an on-premises Domain Controller:** Raw NTLM fallback uses Windows SSPI (`Negotiate` package). On Entra ID-joined machines with no line-of-sight Domain Controller connecting to an NTLM-only proxy by hostname, SSPI negotiation may still fail. If you hit this case, please mention it when reporting back.
- **Custom corporate Root CA / TLS inspection:** If your proxy performs TLS interception with an internal Root CA and you see certificate errors (`UNABLE_TO_VERIFY_LEAF_SIGNATURE` / `SELF_SIGNED_CERT_IN_CHAIN`), make sure `NODE_EXTRA_CA_CERTS` points to your PEM bundle (or import your corporate Root CA into the OS trust store).

---

## 6. Reporting Results

When replying to an issue after testing, please include:

1. Plugin version and IDE version / OS.
2. Proxy authentication type (`Negotiate`/Kerberos, NTLM, or `407` with `Connection: close`).
3. Whether **Networking** is set to **`Native`** and whether you used **IDE HTTP Proxy** or **Customize HTTP proxy**.
4. The two `INFO` lines from Step 4 (`Experimental proxy support flag resolved ...` and `HTTP proxy settings prepared for the language server ...`).
5. What worked (sign-in, inline completions, Chat / Agent mode) and any remaining errors (with sensitive details redacted).
