## What is suspend?
Suspend refers to various lower power modes that can be entered by a system. 

ACPI defines a number of suspend states [states](https://en.wikipedia.org/wiki/Advanced_Configuration_and_Power_Interface#Power_states). Generally, the idea is to [switch off various peripherals](https://docs.kernel.org/driver-api/pm/devices.html), and then either put the CPU into a low power mode, offline all but one CPU core or shut down the CPU completely (in which case everything is put into RAM, which remains powered).

On ARM CPUs, [several](https://www.kernel.org/doc/Documentation/devicetree/bindings/arm/idle-states.txt) similar suspend states are supported. Full suspend to RAM is rare, so the suspend process for your average smartphone SOC looks like this:
- Power hungry peripherals powered off
- Non-boot CPU cores are offlined
- cpu0 is put into a low power state
At this point, the CPU is doing close to nothing. Your only option for getting it out of that state is an interrupt.

## What is an interrupt?
An interrupt is a pin on the CPU that will cause it to jump to a specific piece of code and execute it, no matter what it is doing. 

In the context of suspend, an interrupt can be set up to make the CPU wake up. As far as the hardware is concerned, there are many interrupts which are all connected to various peripherals on the device. The power button has an interrupt, but so does the modem, the touchscreen, the tilt sensor or the USB controller. Pressing the button will wake up your CPU and cause your device to start doing things (turn on the screen, spin the vibration motor?).

## Interrupts on smartphones
If your phone is suspended, you can do a number of things to wake it up (pushing the power button, tapping on the screen, picking it up). But the phone can also wake itself up, and some of these interrupts warrant a deeper dive:
### The modem
The modem can wake up the phone on an incoming call or a text message. 
### The WIFI module
The WIFI controller can wake up the phone on an incoming network packet. 
### RTC
The RTC is the dedicated hardware in charge of keeping time on your system, even when powered off. Most (if not all) RTC solutions made over the last 30 years also provide a programmable interrupt (or several). Using this interrupt, the [Linux RTC driver](https://www.kernel.org/doc/html/latest/admin-guide/rtc.html) provides the functionality of an 'alarm', where you can set the time you want an alarm and the code to call back to - the RTC will then send an interrupt when this time is reached, waking up the system if need be and calling back to the code you requested. 