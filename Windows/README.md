# |/|/ 1 |/| |) 0 |/|/ 5

- [Awesome Windows](https://github.com/Awesome-Windows/Awesome) - 💻 🎉 An awesome & curated list of best applications and tools for Windows.

## Activate Windows 11 for free
- [source](https://www.guidingtech.com/how-to-activate-windows-11-for-free/)
  ```cmd
  # 1. Open cmd as admin and run:   slmgr /ipk  <KEY>     using one of the following keys:
  Windows Home:        TX9XD-98N7V-6WMQ6-BX7FG-H8Q99
  Windows Home N:      3KHY7-WNT83-DGQKR-F7HPR-844BM
  Windows Pro:         W269N-WFGWX-YVC9B-4J6C9-T83GX
  Windows Pro N:       MH37W-N47XK-V7XM9-C7227-GCQG9
  Windows Education:   NW6C2-QMPVW-D7KKK-3GKT6-VCFB2
  Windows Education N: 2WH4N-8QGBV-H22JP-CT43Q-MDWWJ
  
  # Example
  slmgr /ipk 2WH4N-8QGBV-H22JP-CT43Q-MDWWJ
  
  # 2. Run:
  slmgr /skms kms.msguides.com
  
  # 3. Run
  slmgr /ato
  ```

## Anti-Virus and Anti-Rootkit
- [OpenArk](https://github.com/BlackINT3/OpenArk) - OpenArk is an open source anti-rookit(ARK) tool for Windows [openark.blackint3.com](https://openark.blackint3.com).

## Gaming
- [Halo Infinite](https://store.steampowered.com/app/1240440/Halo_Infinite/)
- [Total Conflict: Resistance](https://store.steampowered.com/app/1860510/Total_Conflict_Resistance/)

## Hardware
- [CPU-Z](https://www.cpuid.com/softwares/cpu-z.html) - Gathers info about processor, mainboard, chipset, memory ++.
- [FanControl.Releases](https://github.com/Rem0o/FanControl.Releases) - This is the release repository for Fan Control, a highly customizable fan controlling software for Windows.
  - [FanControl.HWInfo](https://github.com/Rem0o/FanControl.HWInfo) - Plugin for FanControl that provides support for HWInfo sensors using its shared memory feature.
  - [FanControl.DellPlugin](https://github.com/Rem0o/FanControl.DellPlugin) - Plugin for FanControl that provides support for Dell laptops using DellFanManagement.
- [GPU-Z](https://www.techpowerup.com/download/techpowerup-gpu-z) - Lightweight utility designed to give you all information about your video card and GPU.
- [Speccy](https://www.ccleaner.com/speccy) - Light system information tool, free and pro version.

## Media
- [OSMC (Open Source Media Center)](https://osmc.tv)

## Network
- [Proxychains-windows](https://github.com/shunf4/proxychains-windows) - Windows and Cygwin port of proxychains, based on MinHook and DLL Injection.
- [TraceWrangler - Packet Capture Toolkit](https://www.tracewrangler.com)

## Productivity
- Auto login - https://docs.microsoft.com/en-us/sysinternals/downloads/autologon - nice to use in VMs when frequently testing
- [GreenShot](https://github.com/greenshot/greenshot) - Greenshot is a light-weight screenshot software tool for Windows. [https://getgreenshot.org/](https://getgreenshot.org/)
- [PowerToys](https://github.com/microsoft/PowerToys) - Windows system utilities to maximize productivity. PowerShell/CMD `winget install Microsoft.PowerToys --source winget`
- [WinDirStat](https://windirstat.net/) - Visualize big files on any harddisk. Very helpful when the disk is running low on space.
- [QuickLook](https://github.com/QL-Win/QuickLook) - QuickLook enables a very quick preview of file contents by pressing the Spacebar. [Windows Store](https://apps.microsoft.com/store/detail/quicklook/9NV4BS3L1H4S?hl=en-us&gl=us) 

## Security
- [EmoCheck](https://github.com/JPCERTCC/EmoCheck) - Emotet detection tool for Windows OS.
- [ESET SysInspector](https://www.eset.com/us/download/tools-and-utilities/sysinspector/)
- [HardeningKitty](https://github.com/scipag/HardeningKitty) - Invoke-HardeningKitty - Checks and hardens your Windows configuration.
- [HashTab](https://hashtab.en.softonic.com/)
- Secure deletion
  - [Eraser](https://eraser.heidi.ie/) - Free. Eraser is an advanced security tool for Windows which allows you to completely remove sensitive data from your hard drive by overwriting it several times with carefully selected patterns. 
  - [SDelete](https://docs.microsoft.com/en-us/sysinternals/downloads/sdelete)
- [Secunia Personal Software Inspector](https://secunia-personal-software-inspector.en.softonic.com/#older-versions) - Discover security vulnerabilities.
- [Screwed-Drivers](https://github.com/eclypsium/Screwed-Drivers) - "Screwed Drivers" centralized information source for code references, links, etc.
- [Windows_hardening](https://github.com/0x6d69636b/windows_hardening) - Windows Hardening settings and configurations.

<details><summary> How to Activate sandboxing in Windows Defender (Expand/toggle) </summary>

  ````
1. Open Start and Search for "CMD" or "Command Prompt”
2. Right Click on it and select "Run as administrator."
3. Type: "setx /M MP_FORCE_USE_SANDBOX 1" and then press ENTER
4. Then restart your computer, that’s it
````
</details>

### Anti-malware
- [YouTube video - Free Malware Removal Tools That Actually Work! ](https://www.youtube.com/watch?v=hmrSn9RNnPQ) - uses the ones below
- [RKill](https://www.bleepingcomputer.com/download/rkill/)
- [MalwareBytes](http://www.malwarebytes.org) 
- [HitMan Pro](https://www.bleepingcomputer.com/download/hitmanpro/)
- [Roguekiller](https://www.bleepingcomputer.com/download/roguekiller/)
- [Tronscript](https://www.majorgeeks.com/files/details/tron.html)
- RootkitRevealer - https://learn.microsoft.com/en-us/sysinternals/downloads/rootkit-revealer

## Setup stuff
#### BIOS / UEFI / Bootloaders
- [Quibble](https://github.com/maharmstone/quibble) - the custom Windows bootloader 

### Privacy & debloating
- [**Win11Debloat**](https://github.com/Raphire/Win11Debloat) - nice!
- [Windows10Debloater](https://github.com/Sycnex/Windows10Debloater) - Script/Utility/Application to debloat Windows 10, to remove Windows pre-installed unnecessary applications, stop some telemetry functions, stop Cortana from being used as your Search Index, disable unnecessary scheduled tasks, and more.
- [**Winutil**](https://github.com/ChrisTitusTech/winutil) - **nice**

## Terminal / CMD / PowerShell
- [Awesome Windows Command-line](https://github.com/Awesome-Windows/awesome-windows-command-line) - ◼️ Use your Windows terminal to do awesome things.
- [Windows Terminal](https://github.com/Microsoft/Terminal) - The new Windows Terminal and the original Windows console host, all in the same place!
- [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) - Windows Subsystem for Linux.
  - [Awesome WSL](https://github.com/sirredbeard/Awesome-WSL) | Awesome list dedicated to Windows Subsystem for Linux.
  - [WSL gui](https://github.com/microsoft/wslg) - Enabling the Windows Subsystem for Linux to include support for Wayland and X server related scenarios.

### Package managers
- [https://scoop.sh/](https://scoop.sh/) - [git](https://github.com/ScoopInstaller/Scoop)
  ```powershell
  # Installation
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
  ```
- Winget - https://learn.microsoft.com/en-us/windows/package-manager/winget/
  - winget install Google.Chrome
  - winget install Devolutions.UniGetUI 
  ```powershell
  # install on windows sanbox - https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/
  $progressPreference = 'silentlyContinue'
  Write-Host "Installing WinGet PowerShell module from PSGallery..."
  Install-PackageProvider -Name NuGet -Force | Out-Null
  Install-Module -Name Microsoft.WinGet.Client -Force -Repository PSGallery | Out-Null
  Write-Host "Using Repair-WinGetPackageManager cmdlet to bootstrap WinGet..."
  Repair-WinGetPackageManager -AllUsers
  Write-Host "Done."
  ```
- chocolatey
