## Downloading Vespucci
Installing Vespucci requires first going to the website, vespucciproject.org, and downloading the file containing the program.

![Vespucci-InstallWebPage](http://vespucciproject.org/Vespucci-docs/img/Install1.png)

Selecting the above option allows one to select the desired operating system, after which a file will be downloaded.

### Automated Windows Builds
The latest automated Windows build can be found [here](https://ci.appveyor.com/project/dpfoose/vespucci/build/artifacts)

## "Installing" Vespucci
Vespucci is always distributed as a portable package. There is nothing to "install". Vespucci does not modify any protected system folders or the Windows registry. Uninstalling Vespucci is as easy as deleting its folder.
### Windows
If on Windows, a ZIP file will be downloaded. This file must be extracted before use. It can be extracted anywhere.

![Vespucci-InstallExtract](http://vespucciproject.org/Vespucci-docs/img/Install3.png)

Once extracted, Vespucci can be run from the executable within the extracted folder.

![Vespucci-InstallFolder](http://vespucciproject.org/Vespucci-docs/img/Install4.png)

### macOS
A macOS installation is simple. A DMG file is first downloaded. Double-click this to mount the "disk image." The mounted image should be opened, and the .app file copied to the Applications folder. After this, when using the program for the first time, it must be opened by right-clicking and selecting "Open." After running the first time, Vespucci will act like any other installed application.

![Vespucci-MacInstall](http://vespucciproject.org/Vespucci-docs/img/VespucciMac2.png)

### Linux
On Linux, after extracting the tarball, ensure that the Vespucci shell script is executable:

```
>chmod +x Vespucci
```
