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

## Peripherals
If your phone is suspended, you can do a number of things to wake it up (pushing the power button, tapping on the screen, picking it up). But a number of peripherals are commonly left awake which can emit interrupts without user interaction to wake up the boot CPU, some of which warrant a deeper dive:
### The modem
The modem can wake up the phone on an incoming call or a text message. It is not entirely clear how this works everywhere as this is mostly NDA'd proprietary knowledge and is different in nearly every individual case. 

However, my very rough understanding of Qualcomm modems is as follows: 

The cellular modem has a microcontroller attached to it - this is a CPU with it's own ram that is fairly autonomous from the main system running its own firmware. When the Linux boot CPU is suspended, the radio of the modem and this microcontroller remains enabled. The microcontroller is in charge of taking incoming data, working out what it's supposed to be, and waking up the boot CPU when it happens to be an SMS message or an incoming cellular call. 

Qualcomm APQ series mobile SOCs don't have the cellular functionality but the cellular microcontroller is still there. This gets weird, because in some situations this modem controller is misused to handle things such as sensors. 

### Sensor controllers
Some devices, chiefly smartwatches (but also many mobile phones and PDAs), keep a number of sensors awake while the boot CPU is suspended. Heartrate monitors, and [IMUs](https://en.wikipedia.org/wiki/Inertial_measurement_unit) are commonly left awake, with many IMUs having their own dedicated processor that carries out functions such as step counting and figuring out when you're tilting the device towards you (tilt-to-wake). These are generally connected to some sort of low power microcontroller that also stays awake while the boot CPU is shut down. Implementations vary:
- on the LG watch urbane, Fossil gen4, Ticwatch C2 and Zenwatch 3 watches the modem controller is misused, as mentioned above. Since these watches are running APQ series Qualcomm chips that lack cellular functionality, the microcontroller that would be in charge of controlling the modem is not used and so is reprogrammed to monitor the sensors and issue interrupts from them. 
- on the Ticwatch Pro/LTE, there is a separate microcontroller called `nanohub`, which is in charge of controlling all the sensors and also the secondary LCD. It is unclear whether why this was done - it may be because the cellular variant could not use the modem controller both for modem control and sensors and the second display, or it may be because the controller is running some more advanced code that consumes more resources than are available to the modem. 
- Huawei's watch 1 and 2 both use a similar solution to Ticwatch Pro, called `shd` (sensorhubdaemon). This might be because the Huawei watch 2 comes in a cellular version, so the modem could not be used, but does that does not explain why it's also done on the wifi-only Huawei watch 1. 

There are no universal solutions to this problem, but most android smartwatches seem to make use of the modem controller. 
TODO: add some info relevant to smartphones.

### The WIFI module
The WIFI controller can wake up the phone on an incoming network packet. 

### RTC
The RTC is the dedicated hardware in charge of keeping time on your system, even when powered off. Most (if not all) RTC solutions made over the last 30 years also provide a programmable interrupt (or several). Using this interrupt, the [Linux RTC driver](https://www.kernel.org/doc/html/latest/admin-guide/rtc.html) provides the functionality of an 'alarm', where you can set the time you want an alarm and the code to call back to - the RTC will then send an interrupt when this time is reached, waking up the system if need be and calling back to the code you requested. 