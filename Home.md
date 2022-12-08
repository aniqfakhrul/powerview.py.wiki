## What is Powerview.py?

PowerView.py is a Python implementation of the awesome [PowerView.ps1](https://github.com/PowerShellMafia/PowerSploit/blob/master/Recon/PowerView.ps1) script, which is a tool used for performing network reconnaissance and enumeration in a Windows domain.

## Interesting features

- Embeded user session
- Mini PowerView.py console to make you feel like home when using PowerView in Powershell
- Auto-completer, so no more memorizing commands
- Cross-Domain interactions (might or might not work) 
- Maybe more?

## Why not stick with the .ps1 script?

One key difference between PowerView.py and PowerView.ps1 is that PowerView.py does not rely on the Windows PowerShell interface, which is often heavily monitored by security tools. Instead, PowerView.py uses native Python libraries to perform its tasks, which makes it less likely to be detected by security tools that are looking for PowerShell-based activity.

Another advantage of using PowerView.py is that it allows users to perform their tasks in a more stealthy manner. Since PowerView.py does not rely on the PowerShell interface, it can be run in a way that is less likely to be noticed by security tools or other users on the network. This makes it a useful tool for conducting network reconnaissance and enumeration without drawing unwanted attention.

Overall, PowerView.py is a valuable tool for performing network reconnaissance and enumeration in a Windows domain, and it offers several advantages over PowerView.ps1, including a lower likelihood of detection by security tools and a more stealthy execution.