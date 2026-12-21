# LumeAir Home Support

<p class="gh-only">You're reading the source of this page on GitHub. <a href="https://kylebcine.github.io/lumeair-site/Support"><strong>Open it on the LumeAir website</strong></a>.</p>

Need help with your LumeAir sensor or the LumeAir Home app? Start with the answers below. If they don't solve it, [email us](#contact).

## Setting up a sensor

To set up a new sensor, open LumeAir Home, choose **Set up a new sensor**, and follow the steps. Keep your phone close to the sensor, and have your Wi-Fi password ready.

Just before you tap **Connect**, press the sensor's **BOOT** button once (on the current case, the BOOT lever on the lid). A new or factory-reset sensor only accepts setup in the 2 minutes after a press, so someone else nearby can't set it up first. Setting up a sensor this phone already has doesn't need it.

### The app can't find my sensor

- Make sure the sensor is plugged in, and keep your phone within a few meters of it.
- Check that Bluetooth is on, and that LumeAir Home is allowed to use it (on Android, the **Nearby devices** permission).
- A sensor that's already on Wi-Fi only shows up for **2 minutes after it restarts**. Unplug it for a few seconds, plug it back in, then tap **Scan again**.

### The app says the sensor is waiting for its BOOT button

Press the sensor's **BOOT** button once, then tap **Try again** within 2 minutes. Nothing was changed on the sensor. You need LumeAir Home 1.6.0 or later to set up a sensor on firmware 0.12.0 or later.

### My Wi-Fi network isn't in the list

- LumeAir sensors use **2.4 GHz Wi-Fi**. Most home routers offer it alongside 5 GHz, sometimes under a separate network name. A 5 GHz-only network won't appear.
- Move the sensor closer to your router while you set it up.
- You can also choose **Other network** and type the network name yourself.

### "That password didn't work"

Wi-Fi passwords are case-sensitive. Tap **Re-enter password**, check it, and try again. Using the wrong password doesn't cause any problems; you can retry straight away.

### "This sensor is already set up with another phone"

Each sensor accepts changes only from a phone that holds its access key. To use it from a second phone, either:

- **Share it:** on the first phone, go to **Settings › Sensors**, open the sensor's menu, and choose **Share pair code**. On the new phone, choose **Add a sensor already on Wi-Fi** and scan the code. Share the code only with people you trust: it gives full access to the sensor.
- **Start over:** factory reset the sensor (see below), then set it up again on the new phone.

### Setting up stopped working after a firmware update

From firmware 0.11.0, sensors protect the Wi-Fi password and access key sent during setup with post-quantum encryption, so a recording of the setup stays private even from a future quantum computer. Older versions of LumeAir Home don't have it, and the sensor refuses them. Update the app from the App Store or Google Play, then set the sensor up again. Nothing on the sensor changes when it refuses an older app.

## Readings

### A room says "offline" or "Cannot reach sensor"

- Your phone must be on the **same Wi-Fi network** as the sensor. LumeAir Home reads your sensors directly over your home network, so it can't reach them over mobile data or from outside your home.
- Check that the sensor is plugged in.
- Guest networks often stop devices from seeing each other. Keep your phone and sensors on your main network.
- If your router gives the sensor a new address, the app finds it again by itself. Give it a minute.

### When do readings appear, and how often do they update?

| Reading | First reading after the sensor starts | Then updates |
|---|---|---|
| Temperature and humidity | Straight away | Every second |
| PM2.5 and PM10 | Within seconds, fully accurate after 30 seconds | Every second |
| CO₂ | About 6 seconds | Every second |
| VOC index | About a minute | Every second |

The app shows the latest reading every few seconds, and the history keeps one point a minute.

Once a week, at night, the sensor cleans its fan by running it at full speed for 10 seconds. Readings pause for about 12 seconds while it does.

### The VOC index seems off

The VOC index compares the air with what's normal for that room, where about **100 is normal**. It learns the room over its first few hours, so readings settle down after that. The sensor keeps what it has learned through app updates and restarts, and after a short power cut. It only starts learning again after being unplugged for more than an hour.

### Temperature or humidity seem off

The sensor sits in its case, which runs a little warm, so each sensor corrects its temperature and humidity. If they don't match a thermometer or hygrometer you trust, adjust them:

- **In the app:** go to **Settings › Sensors**, open the sensor's menu, and choose **Adjust temperature & humidity…**.
- **In Home Assistant:** on the sensor's device page, under **Configuration**, set **Temperature offset** and **Humidity offset**.

Lower the temperature offset if the room reads too warm. Humidity follows the temperature correction by itself; the humidity offset is only a small extra adjustment. The settings are kept on the sensor, so the app, other phones and Home Assistant all use them, and they apply to the sensor's whole history. **Reset to defaults** in the app puts them back. This needs sensor firmware 0.9.0 or later.

### What do the colors mean?

In the app, go to **Settings › What the colors mean**. Particle ratings follow the US EPA Air Quality Index. Readings are informational and are not medical advice.

## Alerts and notifications

- Turn alerts on in **Settings › Alerts**, then set up **Phone notifications** with ntfy (free) or Pushover. Without one of them, alerts are only listed in each room's alert history.
- Your sensors send the alerts themselves, so they arrive even when LumeAir Home is closed. The sensor needs a working internet connection to send them.
- No alerts arrive during **quiet hours**. If a reading is still high when quiet hours end, you get the alert then.
- After setting up ntfy or Pushover, use the test notification to check that alerts reach your phone.

## Home Assistant

Your sensors can show up in Home Assistant 2026.3 or later, with every reading, an overall air-quality rating, and their alerts. Home Assistant reads each sensor directly on your home network.

1. In the app, go to **Settings › Home Assistant** and tap **Open in Home Assistant**. Download LumeAir from your Home Assistant's Marketplace, then restart Home Assistant.
2. Home Assistant finds your sensors by itself. In **Settings › Devices & services**, tap **Add** next to each LumeAir sensor.
3. Paste the sensor's pair code: in the app's **Settings › Home Assistant**, tap **Copy pair code** next to the sensor.

Firmware updates also show in Home Assistant, under **Settings › Updates**, and can be installed from there (integration 0.4.0 or later).

If you set a sensor up again later, Home Assistant asks for its new pair code. Full instructions are on the [LumeAir for Home Assistant](https://github.com/KyleBcine/lumeair-homeassistant#readme) page.

## Factory reset

A factory reset erases the sensor's Wi-Fi details, access key, alert settings and stored readings. You'll need to set it up again afterwards.

- **From the app:** go to **Settings › Sensors**, open the sensor's menu, and choose **Factory reset…**.
- **On the sensor:** hold its **BOOT** button (on the current case, the BOOT lever on the lid) for **10 seconds**. The light comes on when you press it and starts blinking after 3 seconds; keep holding. Letting go early erases nothing.

## Building your own sensor

The design files and a step-by-step guide are on [Build your own LumeAir](Build.md). To put the firmware back on a sensor, for example after a failed update, use the **Install firmware** button there.

## Finding your versions

When you contact us, it helps to include:

- **App version:** **Settings**, at the bottom, under About.
- **Sensor firmware version:** **Settings › Sensors**, shown under each sensor.

## Contact

Email [lumeair.home@gmail.com](mailto:lumeair.home@gmail.com). Tell us what happened, what you expected, and your app and firmware versions.

For how we handle your information, see our [Privacy policy](Privacy).
