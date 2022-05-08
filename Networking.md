When your mobile phone wakes up to synchronise updates from the internet, it has to wake a modem (be that wifi or LTE), which is a power intensive exercise. The fewer connections your phone has to make, the less time the modem spends awake, and the less battery is wasted when the phone is in your pocket. Minimising these is can give a significant battery life gain, and while not being the focus of this project, is definitely something worth discussing. 
# Push notifications
A 'push notification' is a small amount of data sent by a server to a target device to let the user know that there is an update. Usually, a push notification will include info such as the sender and a small text preview or full message content, but they can be adapted to show different things in different situations. 
## How android does it
An android device running Google services will use a system called [FCM](https://firebase.google.com/) (Firebase Cloud Messaging). Firebase is used by nearly all apps that make use of notifications to centralise their data and reduce the network load on your device.
<!---
TODO: add images to illustrate point
--->

Every time an app using Firebase wants to notify the user of something, it has to send a command to the Firebase servers. The Firebase servers temporarily store all these push notifications, so that when your android wakes up it only has to make one connection to Firebase to check for push notifications instead of having to query the server of every app you have installed, which could be more than 20 connections every time your phone wakes up! 
While this is an effective power management strategy, it comes with compromises. It is more of a hack than a solution, as your device is now dependent on Google services, which is problematic both for liberty and data privacy reasons. And of course, it only works on android, which means it is of no use to mobile Linux users. 

## UnifiedPush
UnifiedPush is an open source system that is very similar to Firebase, while permitting decentralisation. UnifiedPush can allow you to host your own server, or use a public one, but carries out the same function of collating all your push notifications until your device wants to fetch them. While it has all the advantages of Firebase while also being libre, it is still a hack, as your device is now tethered to a server at home and is not entirely independent. 
While UnifiedPush doesn't currently run on Linux, there is nothing stopping that on the protocol level and the community is excited about expanding in this direction.

## The 'proper' solution
It should, in theory, be possible for a phone to set up communication with a server and then listen for update packets coming from the server. This way, the phone could go to sleep and wake up when it gets some data, process it, notify the user if needed, and then go back to sleep. The need for push notification aggregators would finally be gone, as the push notifications could be sent directly to your phone.
In practice that does not work. Modems are actually awake most of the time, and they have a dedicated CPU that is processing incoming data to work out what's a call and what's a text message, and wakes up the main CPU when it gets one of those. Unfortunately that is basically all they do, and most cellular modems don't give interrupts when you get an incoming packet, but there is nothing in the hardware that should stop that from working. 
Ideally, a custom firmware would be written for the modem that would cache any incoming packets until the CPU wakes up and then send them over for processing, and you could even have a simple allow/denylist to stop spam and unneeded wakeups.
This would, however, require a lot of work to get working on one modem, as very little is known about modem architecture outside of the people developing them, and would be an astronomical task to get working on different modem as they all have unique implementations. Another question is 'Why isn't this already a feature? Wouldn't android really want to have these kinds of massive power management gains without all the complexity of Firebase?' and there are no definite answers. It wouldn't be the first time Google collaborates with chip manufacturers to make custom features, so it's possible that there is some hardware quirk that gets in the way of this. Despite all these challenges, I am fully in support of anyone who wants to take a crack at this. 

# VOIP
VOIP means any voice call made over the internet, and even extends to video calls, which are a bit of a problem with suspend, because if your system only wakes up every minute. While it may be acceptable to receive text messages several seconds or even a minute after it was sent, this kind of delay can cause calls to get missed. 

There is no real solution to this. Since your phone cannot wake up on incoming network packets as it can on an incoming cellular call, we can only ping the server (be that the server of the application itself, or a push notification aggregator like UnifiedPush) to see if a call is incoming. To increase the reliability of VOIP calls, the best tactic is just to increase the frequency at which we check for updates.

# Continuous updates
Some applications (such as [Quotient](https://matrix.org/docs/projects/sdk/quotient) library for building matrix clients) do not make use of websockets or push notifications, and just repeatedly connect to their servers, check for updates. Quotient specifically triggers an update as soon as the previous has come in - while this causes some issues with suspending the application, it definitely gives a good experience as the application is always up to date with the server.

These kinds of applications need to be updated to work with push notifications. This makes for a good experience when the application is open, but can significantly harm battery life and cause all sorts of other problems in the context of a device with power management issues.