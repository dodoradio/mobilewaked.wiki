Mobilewaked aims to provide a daemon that handles various suspend functions on mobile devices running Linux. 
The project generally 
Mobilewaked will be written from the ground up to provide a balance of minimalism and functionality. 
## Justification
While hardware support for power management on Linux systems is generally excellent, good implementations of these features are limited. Obvious functions like screen blanking and battery level-dependent CPU throttling are commonly implemented across many desktop environments and dedicated daemons, but the more nuanced control required for mobile devices is limited, if not completely absent on most mobile Linux systems.
The main difference in software between a laptop and a smartphone is the behaviour of suspend - while laptops generally completely shut off once the lid is closed, smartphones continue to carry out various tasks in the background. These tasks can also be broken into three groups:
- those that need to be carried out at certain times (setting off alarms and timers)
- those that need to be set off at definite regular intervals (periodic recording of statistics such as in health apps, updating always on displays)
- those that need to be set off far less precisely but still need to be carried out frequently, the main target of which are instant messengers, emails and other forms of internet communication that need to be synchronised regularly. 

Mobilewaked aims to provide a framework that can carry out the needs of all three categories of tasks.
## Similar projects
### [Stated](https://github.com/droidian/stated)
- does not do RTC wakeup at the moment, only handles display state at the moment. 
### [waked](https://gitlab.com/seath1/waked)
- does not provide callbacks.