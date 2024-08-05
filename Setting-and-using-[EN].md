# Timer for Donathon

## First Launch

After launching the application, there will be an initial timer setup.  
Set the time. (If nothing is entered, it will remain 00:00:00)

![](https://i.imgur.com/tpvgyor.png)

## Timer Time Management

![](https://i.imgur.com/iKGW24M.png)

Start/Pause — start/stop the timer.

-1 Min — subtract 1 minute from the timer.  
+1 Min — add 1 minute to the timer.  
-10 Min — subtract 10 minutes from the timer.  
+10 Min — add 10 minutes to the timer.
 
Input field `+- Minutes [+24 | -42]`:  
- You can enter `300` and click "Add/Subtract", and 300 minutes (5 hours) will be added.  
- If you enter with a `-` sign, like `-120`, the time will be reduced by 120 minutes (2 hours). 

## Setting Up Integration with DonationAlerts

✦ Menu -> Settings ✦

![](https://i.imgur.com/32XsUBp.png)

By default, **TOKEN** is not set.

### Item `Minutes per 100 rub.` ✦ Default is `10.0` [in minutes]  
- Sets how much time will automatically be added to the timer for 100 rubles.
- If 50 rubles are donated, 5 minutes will be added.
- To subtract time from the timer for a donation, you can put `-` before the value.

### Item `DonationAlerts Widget Link` ✦ The same link that is inserted into OBS for donation alerts.  

- Taken from your DonationAlerts widget with donations.
- You can get the link here: https://www.donationalerts.com/dashboard/widgets/alerts.
- Select the desired group and click `Show embedding link`.
- Copy the link and paste it into this field.

After you save the settings, if everything is done correctly, a green message `Token: xxx...xxx` will appear in the settings. This means the integration is successfully set up!

## Embedding the Timer in OBS

✦ Menu -> Copy link for OBS ✦

![](https://i.imgur.com/q7Xn0Uh.gif)

1. Create a Browser source
2. Paste the copied link into the `URL` field ✦ Default is `http://localhost:8080/timer`
3. If necessary, you can customize the timer's style in the CSS section of the Browser source properties

## Port Settings ✦ For experienced users and more

✦ Menu -> Port Settings ✦

![](https://i.imgur.com/8dT4Rzl.png)

HTTP — the port on which all interfaces are available, including the timer overlay for OBS.  
WebSocket — the port that receives/sends WebSocket requests (necessary for real-time timer updates).  

Ports should only be configured if there are conflicts with other programs using them.

## Reset All Settings

Resets all settings and the timer **TIME**.

## Change Timer Time

Exact timer time setup (as in the first launch)

## Control the Timer from Your Phone

✦ Menu -> Phone Control ✦

Scan the QR code with your phone, and the web interface of the application will open.

**!!! Only available on the local network (WIFI) !!!**

![](https://i.imgur.com/2TUApfe.png)

## Clear Statistics

✦ Menu -> Clear Statistics ✦

Clears the statistics of top donations and recent donations.