# Implementations on linux
There are currently several approaches to suspending the system. This functionality is generally handled by the desktop environment.
## KDE
KDE's powerdevil provides an interface for setting RTC wakeups, but is currently largely unused, apart from the alarms application, and this component is largely undocumented.
### Plasma Mobile
Plasma mobile is one of the two most common mobile linux desktop environments. Pushing the power button will wake the system, along with most other sources of interrupts (modem, wifi controller, tilt sensor). This means that the cell network component of the smartphone will be fully functional, but internet-based communication services will not work while the device is suspended, since the client has to initiate communication with the server to check for changes. 

## SailfishOS
timed, and some other elements of the stack such as MCE and DSME (initially coming from the Maemo project) provide a system for creating alarms and a limited number of other wakeup calls. The options for creating alarms are limited, the interface is completely undocumented and the codebase is very difficult to navigate.

## AsteroidOS
AsteroidOS uses the same stack as SailfishOS, but with patches to introduce an interface for Always On Display. This is not a good solution, as timed must be patched whenever new functionality is needed, and so suffers from the same issues as with SailfishOS.

## Honourable mention: Phosh
Phosh is the other of the two popular mobile Linux UIs. Phosh sidesteps the issue of not having periodic wake by not suspending the CPU at all - instead, the display is turned off and the CPU is slowed down to a crawl. This is similar to the first stage of suspend in android. This means that internet-based communication services can still function, but power draw is significantly greater than in a proper suspend system.

## Everything else
Most other systems _can_ make use of RTC wakeups for simple functions (nothing is stopping you from talking directly to the [RTC in sysfs](https://linux.die.net/man/4/rtc)) but RTC is not integrated into the system in any real capacity. 

# Android
Obviously, android is not linux. However, it is open source, and the power management system has proven itself to be somewhat robust and thus serves a good example of what we want to do and what we might _not_ want to do. 

Essentially android has 3 states when the screen is off:
1) just the screen is off. The device continues to run as normal.
2) the device shuts off power hungry peripherals, shuts off secondary CPU cores and slows the boot CPU to a crawl. 
3) the device sets an alarm for several minutes, wakes itself up, allows network applications to check for updates (messages, calls) and then sets another alarm and sleeps again. The period of sleep can last from 5 minutes to several hours. 

Android's system will always turn the screen off and soon enter mode 2. According to the documentation, it will even keep track of the accelerometer activity to help decide whether it is in your pocket and a number of other factors, but after spending some time in mode 2 it will eventually enter mode 3. However, due to the complex logic of shutting down, and due to the latency of checking messages, android devices actually spend most of their time in mode 1 or 2. 
## Push notifications
However, there is also another trick android uses to save battery - [push notifications](https://unifiedpush.org/users/faq/#what-are-push-notifications). Your average android (with google play services) uses [Firebase](https://firebase.google.com/) for this, but [UnifiedPush](https://unifiedpush.org/) reproduces this behaviour but lets you run it on your own server. Essentially, these are servers that collect all the 'updates' from all the services you subscribe to (whatsapp, telegram, signal, facebook) and cache them. Instead of pinging, say, 15 different servers, your phone now pings only one server.

However, Firebase and UnifiedPush are a battery life _hack_ (Firebase is also a centralised google service, but UnifiedPush does not suffer from that issue). Your phone is essentially tethered to these servers for it's IM functionality. 