### Q: How do I download the app?
A: All packages and updates are delivered through Play Store.

### Q: Holy Crap there's a bug!
A: If the app force closes, please try to press the report button.
If it is a design artifact, please email me (mkcyyin+MCU(at)gmail.com).

### Q: When will there be an IOS version?
A: Long answer short -- until 2046.
Officially: Development on IOS platform involves lots of capital, including purchase of expensive Apple MacBooks, expensive Apple Developer Account, painful Apps Store approvals, etc.
Also, the Android version is already enough work for me, :).

### Q: By logging in, is my password shared to any third party platform?
A: This App serves as a transparent middle-man, it logs-in for you and gather all info from MCU's webpages. This is no different from logging in with a browser. Your credentials are saved on the device only.

### Q: Do I add a lot of load to the MCU server?
A: One of the things we keep in mind when designing MCU for Android is not adding too much load to the MCU server, since we know exactly how vulnerable it is.

When we load the data from MCU, we save the information we get for a particular period of time (e.g. 7 days). Within this period, the app refrains from contacting the MCU server. i.e. no matter how frequently you visit the app, the MCU server is left alone.

After these 7 days the app will contact MCU again to see if there are updates, download them if applicable, and wait for another 7 days.

You can set the length of this period under "Settings->Auto update interval".


