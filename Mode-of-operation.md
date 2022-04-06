# Actual Functionality
## Setting timers
Mobilewaked will provide DBus and C++ interfaces for setting wakeups at a certain time. Two modes are supported - absolute, and time-relative. 

- Absolute wakeup mode will wake the CPU at a certain clock time, adjusting for changes in system time. This is useful for setting alarm clocks.
- Time-relative wakeup will wake the CPU in a period relative to the current time, and will wake the CPU after that period even if system time is changed. 

## Suspend management
Mobilewaked will also provide a system for managing suspend, similar to how it is done on android. This consists of rules defining when the system can switch to deeper suspend states, and a scheduler for periodic wakeups. 
### Default behaviour
By default the system will come with two power states:
- Power state one will be enabled provided the battery is above 20% charge. When the power button is pressed, the system will turn off the screen. It will then slow down the CPU after 10 seconds. It will wait for 5 minutes before entering sleep, at which point it will wake up every 180 seconds, allow applications to synchronise and then go back into sleep. 
- Power state two is intended to save battery and enables below 20% charge. The system will enter slow down immediately after the power button is pressed, and will enter sleep after 30 seconds. The system will wake up every 3 minutes to allow applications to synchronise. 

### Customisation
The system will provide an extensive system for customising power states. There are many peripherals that can be used, such as accelerometer or a hardware switch as locks to keep the system from entering a deeper suspend state. By default only the accelerometer will be supported, but it is trivial to add plugins or patch the code to support other functions. 

# Plugins
## Alarms
For writing alarm clock applications, there will be a plugin that provides various conveniences, such as snooze and rescheduling alarms weekly. 
## Always on display demo
A plugin will be provided as a demo of Always on display. If you would like to make use of such functionality, it is best to fork the plugin and customise it to your own needs.