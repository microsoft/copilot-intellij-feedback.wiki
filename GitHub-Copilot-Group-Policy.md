# GitHub Copilot Group Policy Templates for Windows

## Template Location

These templates are installed with the GitHub Copilot Language Server at:
```
[Language Server Installation Directory]/policy-templates/win32/
```

Common installation locations:
- **NPM Global Install**: `%APPDATA%\npm\node_modules\@github\copilot-language-server\dist\policy-templates\win32`
- **Local NPM Install**: `.\node_modules\@github\copilot-language-server\dist\policy-templates\win32`

## Files

- `IDEGitHubCopilot.admx` - Administrative template definition file
```
<?xml version="1.0" encoding="utf-8"?>
<!--
Administrative Template for GitHub Copilot IDE Integration
This template defines Group Policy settings for GitHub Copilot in IDE environments.
-->
<policyDefinitions xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" revision="1.0" schemaVersion="1.0" xmlns="http://schemas.microsoft.com/GroupPolicy/2006/07/PolicyDefinitions">
  <policyNamespaces>
    <target prefix="ideGitHubCopilot" namespace="Microsoft.Policies.IDEGitHubCopilot" />
    <using prefix="windows" namespace="Microsoft.Policies.Windows" />
  </policyNamespaces>
  
  <supersededAdm fileName="" />
  
  <resources minRequiredRevision="1.0" />
  
  <categories>
    <category name="Cat_IDEGitHubCopilot" displayName="$(string.Cat_IDEGitHubCopilot)" explainText="$(string.Cat_IDEGitHubCopilot_Explain)" />
    <category name="Cat_IDEGitHubCopilot_MCP" displayName="$(string.Cat_IDEGitHubCopilot_MCP)" explainText="$(string.Cat_IDEGitHubCopilot_MCP_Explain)">
      <parentCategory ref="Cat_IDEGitHubCopilot" />
    </category>
  </categories>
  
  <policies>
    <!-- Enable Extension-Contributed MCP Servers Policy -->
    <policy name="McpContributionPointEnabled" class="Both" displayName="$(string.McpContributionPointEnabled)" explainText="$(string.McpContributionPointEnabled_Explain)" key="SOFTWARE\Policies\Microsoft\IDEGitHubCopilot" valueName="mcp.contributionPoint.enabled">
      <parentCategory ref="Cat_IDEGitHubCopilot_MCP" />
      <supportedOn ref="windows:SUPPORTED_Windows_10_0" />
      <enabledValue>
        <decimal value="1" />
      </enabledValue>
      <disabledValue>
        <decimal value="0" />
      </disabledValue>
    </policy>
  </policies>
</policyDefinitions>
```

- `en-US/IDEGitHubCopilot.adml` - English language resource file
```
<?xml version="1.0" encoding="utf-8"?>
<!--
Administrative Template Language File for GitHub Copilot IDE Integration (English)
This file contains the localized display strings for the GitHub Copilot Group Policy settings.
-->
<policyDefinitionResources xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" revision="1.0" schemaVersion="1.0" xmlns="http://schemas.microsoft.com/GroupPolicy/2006/07/PolicyDefinitions">
  <displayName>GitHub Copilot IDE Integration Policy Definitions</displayName>
  <description>This file contains the policy definitions for GitHub Copilot IDE integration settings.</description>
  
  <resources>
    <stringTable>
      <!-- Category Names -->
      <string id="Cat_IDEGitHubCopilot">GitHub Copilot</string>
      <string id="Cat_IDEGitHubCopilot_Explain">Policy settings for GitHub Copilot IDE integration (JetBrains IDE, Eclipse and Xcode). These settings control various aspects of GitHub Copilot functionality within IDE environments.</string>
      
      <string id="Cat_IDEGitHubCopilot_MCP">Model Context Protocol (MCP)</string>
      <string id="Cat_IDEGitHubCopilot_MCP_Explain">Policy settings for Model Context Protocol (MCP) integration with GitHub Copilot. MCP allows extensions to provide additional context to Copilot for improved code suggestions.</string>
      
      <!-- Policy Names and Descriptions -->
      <string id="McpContributionPointEnabled">Enable Extension-Contributed MCP Servers</string>
      <string id="McpContributionPointEnabled_Explain">This policy setting determines whether GitHub Copilot can use Model Context Protocol (MCP) servers that are contributed by IDE extensions.

When this policy is enabled:
- Extensions can register MCP servers that provide additional context to GitHub Copilot
- Copilot can access extension-provided data sources through the MCP protocol
- This may improve code suggestions by incorporating extension-specific context

When this policy is disabled:
- Extension-contributed MCP servers will not be loaded or used by GitHub Copilot
- Only built-in MCP functionality will be available
- Extensions cannot extend Copilot's context through MCP

If this policy is not configured:
- The default behavior depends on the IDE and extension configuration
- Users may be able to control this setting through IDE preferences

Note: This setting only affects extension-contributed MCP servers. Built-in MCP functionality may still be available when this policy is disabled.

Registry Location:
- Machine: HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\IDEGitHubCopilot\mcp.contributionPoint.enabled
- User: HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\IDEGitHubCopilot\mcp.contributionPoint.enabled

Value Type: REG_DWORD
- 1 = Enable extension-contributed MCP servers
- 0 = Disable extension-contributed MCP servers</string>
    </stringTable>
  </resources>
</policyDefinitionResources>
```

- `Install-PolicyTemplates.ps1` - PowerShell script for automated installation
```
#Requires -RunAsAdministrator

<#
.SYNOPSIS
    Installs GitHub Copilot Group Policy Administrative Templates
    
.DESCRIPTION
    This script copies the GitHub Copilot ADMX and ADML files to the Windows PolicyDefinitions
    directory to enable Group Policy management of GitHub Copilot settings.
    
    The script must be run from the win32 directory containing the template files.
    
.PARAMETER Uninstall
    Remove the GitHub Copilot policy templates instead of installing them
    
.EXAMPLE
    .\Install-PolicyTemplates.ps1
    Installs the GitHub Copilot policy templates
    
.EXAMPLE
    .\Install-PolicyTemplates.ps1 -Uninstall
    Removes the GitHub Copilot policy templates
#>

param(
    [switch]$Uninstall
)

$ErrorActionPreference = "Stop"

# Paths
$PolicyDefinitionsPath = "$env:WINDIR\PolicyDefinitions"
$ScriptPath = Split-Path -Parent $MyInvocation.MyCommand.Path
$SourceADMX = Join-Path $ScriptPath "IDEGitHubCopilot.admx"
$SourceADML = Join-Path $ScriptPath "en-US\IDEGitHubCopilot.adml"
$TargetADMX = Join-Path $PolicyDefinitionsPath "IDEGitHubCopilot.admx"
$TargetADMLDir = Join-Path $PolicyDefinitionsPath "en-US"
$TargetADML = Join-Path $TargetADMLDir "IDEGitHubCopilot.adml"

function Test-AdminRights {
    $currentUser = [Security.Principal.WindowsIdentity]::GetCurrent()
    $principal = New-Object Security.Principal.WindowsPrincipal($currentUser)
    return $principal.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
}

function Install-Templates {
    Write-Host "Installing GitHub Copilot Group Policy Templates..." -ForegroundColor Green
    
    # Verify source files exist
    if (-not (Test-Path $SourceADMX)) {
        throw "ADMX file not found: $SourceADMX"
    }
    
    if (-not (Test-Path $SourceADML)) {
        throw "ADML file not found: $SourceADML"
    }
    
    # Verify PolicyDefinitions directory exists
    if (-not (Test-Path $PolicyDefinitionsPath)) {
        throw "PolicyDefinitions directory not found: $PolicyDefinitionsPath"
    }
    
    # Copy ADMX file
    Write-Host "Copying ADMX file to $TargetADMX"
    Copy-Item $SourceADMX $TargetADMX -Force
    
    # Ensure en-US directory exists
    if (-not (Test-Path $TargetADMLDir)) {
        Write-Host "Creating directory: $TargetADMLDir"
        New-Item -Path $TargetADMLDir -ItemType Directory -Force | Out-Null
    }
    
    # Copy ADML file
    Write-Host "Copying ADML file to $TargetADML"
    Copy-Item $SourceADML $TargetADML -Force
    
    Write-Host "GitHub Copilot Group Policy Templates installed successfully!" -ForegroundColor Green
    Write-Host ""
    Write-Host "To use the templates:"
    Write-Host "1. Run 'gpupdate /force' to refresh Group Policy"
    Write-Host "2. Open Group Policy Editor (gpedit.msc)"
    Write-Host "3. Navigate to Administrative Templates > GitHub Copilot"
}

function Uninstall-Templates {
    Write-Host "Removing GitHub Copilot Group Policy Templates..." -ForegroundColor Yellow
    
    # Remove ADMX file
    if (Test-Path $TargetADMX) {
        Write-Host "Removing ADMX file: $TargetADMX"
        Remove-Item $TargetADMX -Force
    } else {
        Write-Host "ADMX file not found: $TargetADMX"
    }
    
    # Remove ADML file
    if (Test-Path $TargetADML) {
        Write-Host "Removing ADML file: $TargetADML"
        Remove-Item $TargetADML -Force
    } else {
        Write-Host "ADML file not found: $TargetADML"
    }
    
    Write-Host "GitHub Copilot Group Policy Templates removed successfully!" -ForegroundColor Green
    Write-Host "Run 'gpupdate /force' to refresh Group Policy"
}

# Main execution
try {
    # Check for administrator rights
    if (-not (Test-AdminRights)) {
        throw "This script requires administrator privileges. Please run PowerShell as Administrator."
    }
    
    if ($Uninstall) {
        Uninstall-Templates
    } else {
        Install-Templates
    }
    
} catch {
    Write-Error "Error: $($_.Exception.Message)"
    exit 1
}
```

## Installation Methods

### Option 1: PowerShell Script (Recommended)

1. **Open PowerShell as Administrator**
2. **Navigate to the policy templates directory:**
   ```powershell
   cd "[Language Server Installation Directory]\policy-templates\win32"
   ```
3. **Execute the installation script:**
   ```powershell
   .\Install-PolicyTemplates.ps1
   ```

### Option 2: Manual Installation

1. **Copy ADMX file:**
   ```
   Copy IDEGitHubCopilot.admx to C:\Windows\PolicyDefinitions\
   ```

2. **Copy ADML file:**
   ```
   Copy en-US\IDEGitHubCopilot.adml to C:\Windows\PolicyDefinitions\en-US\
   ```

### Option 3: Microsoft Intune Configuration

For cloud-based management with Microsoft Intune, create a Custom Configuration Profile with OMA-URI settings (see details below).

## Accessing Group Policy Settings

After installation:

1. **Open Group Policy Editor:**
   - Run `gpedit.msc` (Local Group Policy Editor)
   - Or use `gpmc.msc` (Group Policy Management Console) for domain environments

2. **Navigate to GitHub Copilot policies:**
   - Computer Configuration → Administrative Templates → GitHub Copilot
   - User Configuration → Administrative Templates → GitHub Copilot

## Available Policies

### Enable Extension-Contributed MCP Servers

Controls whether GitHub Copilot can use Model Context Protocol (MCP) servers contributed by IDE extensions.

**Registry Locations:**
- **Machine Policy:** `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\IDEGitHubCopilot\mcp.contributionPoint.enabled`
- **User Policy:** `HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\IDEGitHubCopilot\mcp.contributionPoint.enabled`

**Values:**
- `1` (REG_DWORD) = Enable extension-contributed MCP servers
- `0` (REG_DWORD) = Disable extension-contributed MCP servers

### Enable Copilot Harness

Controls whether Copilot harness is available in the agent picker.

**Registry Locations:**
- **Machine Policy:** `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\IDEGitHubCopilot\copilotAgent.ide.enabled`
- **User Policy:** `HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\IDEGitHubCopilot\copilotAgent.ide.enabled`

**Values:**
- `1` (REG_DWORD) = Enable Copilot harness
- `0` (REG_DWORD) = Disable Copilot harness

## Microsoft Intune Deployment

For cloud-based management with Microsoft Intune:

1. **Create a Custom Configuration Profile:**
   - Go to Microsoft Endpoint Manager admin center
   - Navigate to Devices → Configuration profiles
   - Create a new profile with platform "Windows 10 and later"
   - Profile type: "Custom"

2. **Add the registry setting:**
   ```
   Name: Enable Extension-Contributed MCP Servers
   OMA-URI: ./Device/Vendor/MSFT/Policy/Config/ADMX_IDEGitHubCopilot/McpContributionPointEnabled
   Data type: Integer
   Value: 1 (enabled) or 0 (disabled)
   ```

3. **Assign to device groups** as needed

## Policy Precedence

1. **Machine Policy** (highest precedence)
   - `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\IDEGitHubCopilot\`
2. **User Policy** 
   - `HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\IDEGitHubCopilot\`
3. **Default Behavior** (lowest precedence)
   - Determined by application defaults when no policy is set

## Troubleshooting

1. **Templates not appearing in Group Policy Editor:**
   - Verify ADMX/ADML files are copied to the correct directories
   - Run `gpupdate /force` to refresh Group Policy
   - Restart Group Policy Editor

2. **Policies not taking effect:**
   - Check registry values are being set correctly
   - Restart the IDE or GitHub Copilot service
   - Verify policy precedence (machine vs user)

3. **Permission errors during template copy:**
   - Ensure the application is running with administrator privileges
   - Manually copy templates using an elevated command prompt

## References

- [VS Code Group Policy Documentation](https://code.visualstudio.com/docs/setup/enterprise#_group-policy-on-windows)
- [@vscode/policy-watcher Documentation](https://github.com/microsoft/vscode-policy-watcher)
- [Microsoft Group Policy Documentation](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-start-page)


# GitHub Copilot macOS Policy Configuration

## Overview

The `IDEGitHubCopilot.mobileconfig` file is a macOS Configuration Profile that allows administrators to manage GitHub Copilot policies across their organization. This profile defines settings that control extension behavior, particularly for MCP (Model Context Protocol) servers.

`IDEGitHubCopilot.mobileconfig` template:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>PayloadContent</key>
        <array>
            <dict>
                <key>PayloadDisplayName</key>
                <string>GitHub Copilot Policy</string>
                <key>PayloadIdentifier</key>
                <string>IDEGitHubCopilot</string>
                <key>PayloadType</key>
                <string>IDEGitHubCopilot</string>
                <key>PayloadUUID</key>
                <string>12345678-1234-1234-1234-123456789012</string>
                <key>PayloadVersion</key>
                <integer>1</integer>
                <key>PayloadEnabled</key>
                <true/>
                <key>mcp.contributionPoint.enabled</key>
                <false/>
                <key>copilotAgent.ide.enabled</key>
                <true/>
            </dict>
        </array>

        <key>PayloadDescription</key>
        <string>Configures GitHub Copilot policies for IDEs</string>
        <key>PayloadDisplayName</key>
        <string>GitHub Copilot Policy</string>
        <key>PayloadIdentifier</key>
        <string>IDEGitHubCopilot</string>
        <key>PayloadOrganization</key>
        <string>Microsoft Corporation</string>
        <key>PayloadRemovalDisallowed</key>
        <false/>
        <key>PayloadScope</key>
        <string>System</string>
        <key>PayloadType</key>
        <string>Configuration</string>
        <key>PayloadUUID</key>
        <string>87654321-4321-4321-4321-210987654321</string>
        <key>PayloadVersion</key>
        <integer>1</integer>
    </dict>
</plist>
```

## Available Policies

| Policy Name | Description | Type | Default |
|-------------|-------------|------|---------|
| mcp.contributionPoint.enabled | Controls whether extension-contributed MCP servers are enabled | Boolean | true |
| copilotAgent.ide.enabled | Controls whether Copilot harness is enabled | Boolean | true |

## Installation Methods

### Method 1: Configuration Profile Installation (Recommended for Administrators)

The `IDEGitHubCopilot.mobileconfig` file provides the easiest way to deploy GitHub Copilot policies across multiple macOS systems.

#### Step 1: Install the Configuration Profile
1. **Double-click** the `IDEGitHubCopilot.mobileconfig` file
2. macOS will open **System Settings** (or **System Preferences** on older versions)
3. You'll see a dialog asking if you want to install the profile
4. Click **Install** to proceed
5. Enter your administrator password when prompted
6. The profile will be installed **system-wide**

#### Step 2: Verify Installation
1. Open **System Settings** → **Privacy & Security** → **Profiles**
2. You should see "GitHub Copilot Policy" in the list of installed profiles
3. Click on it to view the configured settings

#### Step 3: Modify Policy Settings
To change the `mcp.contributionPoint.enabled` setting:

1. Open **System Settings** → **Privacy & Security** → **Profiles**
2. Select the "GitHub Copilot Policy" profile
3. Click **Edit** or **Configure**
4. Find the `mcp.contributionPoint.enabled` setting
5. Toggle it to:
   - **true** (checked) - Enable extension-contributed MCP servers
   - **false** (unchecked) - Disable extension-contributed MCP servers
6. Click **Save** or **Apply**

### Method 2: Command Line Installation (Alternative)

You can also install the configuration profile using the command line:

```bash
# Install the profile
sudo profiles -I -F IDEGitHubCopilot.mobileconfig

# Verify installation
profiles -P

# Remove the profile (if needed)
sudo profiles -R -p IDEGitHubCopilot
```

### Method 3: MDM Deployment (Enterprise)

For enterprise environments, the `IDEGitHubCopilot.mobileconfig` file can be deployed through Mobile Device Management (MDM) solutions.

Simply upload the `IDEGitHubCopilot.mobileconfig` file to your MDM solution and deploy it to your target devices.

## Verification

You can verify the current settings with:

```bash
# Check managed preferences
defaults read /Library/Managed\ Preferences/IDEGitHubCopilot 2>/dev/null || echo "No managed settings found"
```

## How It Works

The GitHub Copilot extension uses the `GroupPolicyWatcher` class to monitor policy changes. When policies are updated:

1. The policy watcher detects the change
2. Updates the internal policy state
3. Sends an LSP notification to the client
4. The client adjusts its behavior based on the new policy settings

The extension checks for policies in `/Library/Managed Preferences/IDEGitHubCopilot.plist` (MDM managed)

## Troubleshooting

### Policy changes aren't being detected
1. Verify the configuration profile is properly installed in System Settings
2. Make sure the policy file has the correct name and structure
3. Restart IDE to ensure the policy watcher is reinitialized
4. Check the extension logs for policy-related messages

### Configuration Profile won't install
1. Ensure you have administrator privileges
2. Check that the `.mobileconfig` file isn't corrupted
3. Try installing via command line: `sudo profiles -I -F IDEGitHubCopilot.mobileconfig`

### Settings don't take effect
1. Verify the policy is correctly configured in System Settings
2. Restart IDE completely
3. Check that no user-level settings are overriding system policies

## References

- [VS Code Enterprise Setup - Configuration Profiles on macOS](https://code.visualstudio.com/docs/setup/enterprise#_configuration-profiles-on-macos)
- [Apple Configuration Profile Reference](https://developer.apple.com/documentation/devicemanagement/configuring_multiple_devices_using_profiles)
- [macOS defaults command reference](https://ss64.com/osx/defaults.html)