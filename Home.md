# Visio PowerShell

Visio PowerShell module (aka VisioPS) is a PowerShell module that simplifies automating tasks with Visio 2010 and above.  


**Watch this video** for a demonstration: **https://vimeo.com/94408016**
# The Visio PowerShell module

## Installing

The official installation method is to [via the PowerShell Gallery](https://www.powershellgallery.com/packages/Visio/)

To install for all users (needs Admin rights)

    Install-Module Visio
    
To Install for current user

    Install-Module Visio CurrentUser

The Install-Module cmdlet comes with PowerShell 5 which comes automatically with Windows 10. For previous versions of windows see the instructions here:https://www.powershellgallery.com/


NOTE: MSIs and ZIP files are no longer released for VisiosPS, instead use the PowerShell Gallery to install the module.



###Hello World

	Import-Module Visio
	New-VisioApplication
	New-VisioDocument
	$basic_u = Open-VisioDocument basic_u.vss
	$master = Get-VisioMaster "Rectangle" $basic_u
	$shape = New-VisioShape $master 3,3
	Set-VisioShapeText "Hello World"

### What you'll like

**Performance** - Whenever possible this module communicates and controls Visio using high-performance techniques.

**PowerShell-Friendly** - This isn't just some object-model wrapper on top of Visio. It was designed from the beginning to work in a way that makes it convenient for PowerShell users.


### Similar Projects
* [PowerShell Visio Automation](https://github.com/jrich523/PSVA)

### Links
* [Hey, Scripting Guy! Can I Make a Microsoft Visio Drawing with Network Shapes and Symbols?](http://blogs.technet.com/b/heyscriptingguy/archive/2010/01/12/hey-scripting-guy-january-12-2010.aspx)