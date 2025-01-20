# VxKex Command-Line Usage

## Overview
KexCfg.exe is the configuration tool included with VxKex that allows users to customize both global settings and application-specific configurations. While it primarily operates through a graphical interface, it can also be used as a command-line tool to configure all VxKex options for individual executables.  

Below is a detailed guide to the command-line parameters available for `KexCfg`

## Command-Line Parameters

### Basic Usage
- `/HELP` or `/?`
  - Displays the help message with available commands

### Core Settings
- `/EXE:<path>`
  - Specifies the full path to the executable to configure
  - Must be an absolute path to a file with `.exe` extension

- `/ENABLE:<boolean>`
  - Enables or disables VxKex
  - Boolean values accepted: `YES`, `1`, `NO`, `0`

- `/DISABLEFORCHILD:<boolean>`
  - Configures whether VxKex will be enabled or disabled for child processes
  - Uses same boolean values as above

- `/DISABLEAPPSPECIFIC:<boolean>`
  - Configures whether app-specific hacks will be used
  - Uses same boolean values as above

### Version Spoofing Options
- `/WINVERSPOOF:<decimal or string>`
  - Configures the spoofed Windows version
  - Can be a member of the `KEX_WIN_VER_SPOOF` enumeration
  - Valid string values: `NONE`, `WINXP1`, `WIN8`, `WIN10`, `WIN11`

- `/STRONGSPOOF:<hex flags>`
  - Configures options for strong version spoofing
  - Takes one or more of the `KEX_STRONGSPOOF_*` bit flags
  - Flags are defined in [KexDll.h](https://github.com/i486/VxKex/blob/a5e41605cae9f68276a84c4d7da952f12ee5c421/00-Common%20Headers/KexDll.h#L121)


## Default Behavior
Any parameters not specified on the command line will use their default values.

## Notes
- All boolean parameters accept case-insensitive values
- Version spoofing can be configured using either decimal values or predefined string constants
- Strong Version Reporting options must be specified using hexadecimal flags

## Usage Examples

### Basic Enable/Disable
```bash
# Enable VxKex for a specific application
KexCfg.exe /EXE:"C:\Program Files\MyApp\App.exe" /ENABLE:1

# Disable VxKex for a specific application
KexCfg.exe /EXE:"C:\Program Files\MyApp\App.exe" /ENABLE:0
```

### Child Process Configuration
```bash
# Enable VxKex and enable for child processes
KexCfg.exe /EXE:"C:\Program Files\MyApp\App.exe" /ENABLE:YES /DISABLEFORCHILD:NO

# Enable VxKex but disable for child processes
KexCfg.exe /EXE:"C:\Program Files\MyApp\App.exe" /ENABLE:YES /DISABLEFORCHILD:YES
```

### Version Spoofing
```bash
# Enable VxKex with Windows 11 version spoofing
KexCfg.exe /EXE:"C:\Program Files\MyApp\App.exe" /ENABLE:YES /WINVERSPOOF:WIN11

# Enable VxKex with Windows 8 version spoofing and strong version reporting(Shared user data and Registry)
KexCfg.exe /EXE:"C:\Program Files\MyApp\App.exe" /ENABLE:YES /WINVERSPOOF:WIN8 /STRONGSPOOF:3
```

### Combined Settings
```bash
# Enable VxKex with Windows 10 spoofing, enable child processes, disable app-specific hacks
KexCfg.exe /EXE:"C:\Program Files\MyApp\App.exe" /ENABLE:YES /WINVERSPOOF:WIN10 /DISABLEFORCHILD:NO /DISABLEAPPSPECIFIC:YES

# Full configuration with all options
KexCfg.exe /EXE:"C:\Program Files\AnyDesk\AnyDesk.exe" /ENABLE:YES /WINVERSPOOF:WIN10 /STRONGSPOOF:2 /DISABLEFORCHILD:YES /DISABLEAPPSPECIFIC:YES
```
## Result:
![image](https://github.com/user-attachments/assets/5870c973-8f65-4dd3-b838-4163527f8e27)

## Default Behavior
Any parameters not specified on the command line will use their default values.

## Notes
- All boolean parameters accept case-insensitive values
- Version spoofing can be configured using either decimal values or predefined string constants
- Strong spoofing options must be specified using hexadecimal flags
- Always use quotes around file paths that contain spaces
- Commands can be combined as needed for more complex configurations