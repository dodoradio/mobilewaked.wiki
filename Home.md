Mobilewaked aims to provide a daemon that handles various suspend functions on mobile devices running Linux. The main feature that is not consistently available is RTC-based wakeup. 
### Current implementations
Several implementations of RTC wake exist in:

KDE: KDE's powerdevil provides an interface for setting RTC wakeups, but is currently largely unused, apart from the alarms application, and this component is largely undocumented. 

SailfishOS: timed, and some other elements of the stack such as MCE and DSME (initially coming from the Maemo project) provide a system for creating alarms and a limited number of other wakeup calls. The options for creating alarms are limited, the interface is completely undocumented and the codebase is very difficult to navigate. 

AsteroidOS: AsteroidOS uses the same stack as SailfishOS, but with patches to introduce an interface for Always On Display. This is not a good solution, as timed must be patched whenever new functionality is needed, and so suffers from the same issues as with SailfishOS.
