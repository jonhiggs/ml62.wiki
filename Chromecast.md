I tried out Chromecast today to [stream my display to an external monitor](https://support.google.com/nexus/answer/2865484?p=settings_remote_display&rd=1). It was an abysmal failure. I was worried about latency which turned out to be not too bad. What was horrible was the video compression turned nice crisp text into a blurry mess. It would be good enough for watching video across a room, but useless as a monitor.

I don't see this as something that will ever be fixed, at least under the name Chromecast. It appears to me that they are creating a video of what's happening on the tablet, then getting the Chromecast to play it back on the screen. That's suitable for some things, but not as an external display.

In the past, this problem has been solved in a few different ways:
- [RDP](http://en.wikipedia.org/wiki/Remote_Desktop_Protocol) has some smarts to only send parts of the screen that updates. I'm not sure exactly how it works, but it does it really well.
- [XDMCP](http://en.wikipedia.org/wiki/X_display_manager_(program_type)) recreates the display using a local X server.
- [VNC](http://en.wikipedia.org/wiki/Virtual_Network_Computing) sends raw pixel data back to the client. Its slow and very bandwidth heavy without optimisations.
- [Telnet](http://en.wikipedia.org/wiki/TELNET), [SSH](http://en.wikipedia.org/wiki/Secure_Shell), etc. sends your characters back to be drawn by the client.

The point is, streaming a video of your display to recreate your desktop across a network is very bruteforceish but it's what Chromecast does. It's simple, it works, but don't bother if you need a sharp picture.