The **Linux Subsystem for Windows** (LSW) is a new Windows 10 feature from Microsoft. It replaces clumsier compatibility layer solutions from decades past like Cygwin and MSys with a full Linux compatible kernel running on Windows. As a result, the same Linux binaries and Linux distros you run on your servers or VMs now run natively on Windows via LSW. No, this is not a joke.

Setup is a bit involved. You can find detailed instructions here:

https://msdn.microsoft.com/en-us/commandline/wsl/install-win10

In short, you need:

* To upgrade Windows 10 to the absolute latest version
* To open PowerShell as an Administrator, and execute the following command
  * `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`
* To Reboot
* To open the Windows Store (the one built in to Windows 10), and install **Ubuntu**

Once finished, you'll have to start up and wait a bit longer for **Ubuntu** to finish setting itself up. Once it's ready, using it is no different than any other Ubuntu server.

- more