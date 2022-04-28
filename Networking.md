When your mobile phone wakes up to synchronise updates from the internet, it has to wake a modem (be that wifi or LTE), which is a power intensive exercise. The fewer connections your phone has to make, the less time the modem spends awake, and the less battery is wasted when the phone is in your pocket. Minimising these is can give a significant battery life gain, and while not being the focus of this project, is definitely something worth discussing. 
# Push notifications
A 'push notification' is a small amount of data sent by a server to a target device to let the user know that there is an update. Usually, a push notification will include info such as the sender and a small text preview or full message content, but they can be adapted to show different things in different situations. 
## How android does it
An android device running Google services will use a system called Firebase. Firebase is used by nearly all apps that make use of notifications to centralise their data and reduce the network load on your device.
<!---
TODO: add images to illustrate point
--->

Every time an app using Firebase wants to notify the user of something, it has to send a command to the Firebase servers. The Firebase servers temporarily store all these push notifications, so that when your android wakes up it only has to make one connection to Firebase to check for push notifications instead of having to query the server of every app you have installed, which could be more than 20 connections every time your phone wakes up! 
While this is an effective power management strategy, it comes with compromises. It is more of a hack than a solution, as your device is now dependent on Google services, which is problematic both for liberty and data privacy reasons. And of course, it only works on android, which means it is of no use to mobile Linux users. 


## The 'proper' solution


