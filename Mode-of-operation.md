# Actual Implementation
Mobilewaked will provide DBus and C++ interfaces for setting wakeups at a certain time. Two modes are supported - absolute, and time-relative. 

Absolute wakeup mode will wake the CPU at a certain time, ignoring changes in system time. This is useful for setting alarm clocks.
Time-relative wakeup will wake the CPU in a period relative to the current time, and will wake the CPU after that period even if system time is changed. 

Apart from set