# Actual Functionality
## Setting timers
Mobilewaked will provide DBus and C++ interfaces for setting wakeups at a certain time. Two modes are supported - absolute, and time-relative. 

- Absolute wakeup mode will wake the CPU at a certain clock time, adjusting for changes in system time. This is useful for setting alarm clocks.
- Time-relative wakeup will wake the CPU in a period relative to the current time, and will wake the CPU after that period even if system time is changed. 

## Suspend
Mobilewaked should expose a lot of customisability through configuration files, but some functionality may be added to the daemon but not enabled unless you modify it and compile it yourself. I have no idea how this will end up working, since this is a very unique system and will probably require a bit of invention.

# Plugins
## Alarms
For writing alarm clock applications, there will be a plugin that provides various conveniences, such as snooze and rescheduling alarms weekly. 
## Always on display demo
A plugin will be provided as a demo of Always on display. If you would like to make use of such functionality, it is best to fork the plugin and customise it to your own needs.