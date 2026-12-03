# Kiln releases

Installers for Kiln, a render and job queue for Windows: it runs GPU and CPU jobs (Houdini, Maya, Blender, any command line) one after another without overloading the PC, and can send jobs to a second PC.

**Download the newest version:** https://github.com/ersizzle/kiln-releases/releases/latest/download/Kiln-Setup.exe

(Or pick a version on the [Releases](https://github.com/ersizzle/kiln-releases/releases) page.)

One file: double-click it and press Install. It installs for the current user only and does not ask for administrator rights. The file carries the whole weeWorks package (Kiln, Mill, Distill); the tool named on the file is the one that is ticked.

Once installed, Kiln updates itself from here: it looks at its start and then at most every 6 hours, shows a bar when a newer version is there, and after you press Update it downloads the installer, checks it against the fingerprint GitHub publishes, and installs it as soon as the tool is idle.

Windows may warn that the installer is from an unknown publisher (it is not code-signed): choose More info, then Run anyway.
