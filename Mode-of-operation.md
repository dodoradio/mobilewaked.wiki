## Needs
While hardware support for power management on Linux systems is generally excellent, good implementations of these features are limited. Obvious functions like screen blanking and battery level-dependent CPU throttling are commonly implemented across many desktop environments and dedicated daemons, but the more nuanced control required for mobile devices is limited, if not completely absent on most mobile Linux systems. The main difference in software between a laptop and a smartphone is the behaviour of suspend - while laptops generally completely shut off once the lid is closed, smartphones continue to carry out various tasks in the background. These tasks can also be broken into two groups:

- those that need to be carried out at certain times (setting off alarms and timers) or regularly (updating always on display, recording health data)
- synchronising updates to instant messengers and 

The first group could easily be handled by a system such as the [timed stack on SailfishOS](https://github.com/dodoradio/mobilewaked/wiki/Current-state-of-suspend#sailfishos), where the daemon just needs to expose an interface for setting the timers and then writing the nearest one to the [RTC](https://github.com/dodoradio/mobilewaked/wiki/Lower-level-information#rtc), and then calling back to the source of the request. Unfortunately timed is not very good at doing even this. 

The second group is much more difficult. Ideally, these applications would just ping their servers at regular intervals of, say, a minute. 