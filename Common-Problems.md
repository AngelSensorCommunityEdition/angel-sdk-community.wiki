# Sensor not reacting
 No signals from the sensor?
 - It might not be charged, if you charge it, how does the light glow?
  * **Pulsating smoothly:** It should be charged enough to react, try resetting it by long pressing the button for at least 10 seconds.
  * **Blinking:** You sensor was out of battery, let it charge for a while and try again. The sensor should vibrate shortly, when it has enough battery to start up again.
  * **No light at all:** Well... either your battery or the led is dead, or your charger doesn't work, try another charger and cable.

# Heart rate not reported
 Heart rate stays at 0 and no graphs are shown in landscape mode.
 - In the current firmware version (will be changed in the next release or
earlier if required), Angel’s heart rate detection mechanism is turned off
by default. In order to turn Angel’s heart rate sensor on or off, press and
hold the button for 2 seconds. Release the button after Angel vibrates
three times.

# Unsteady measurement
Heart rate monitor seems to only be working sometimes
 - Angel is designed to process only the best heart rate signals throughout
the day to get the most reliable results. This means relying on resting
heart rate as much as possible. While in motion, signal interference can
increase significantly at times. In this case, Angel will turn its heart
rate sensor off to preserve battery power. The sensor will be turned on
automatically as soon as the signal is sufficiently strong. In a typical
day, you should expect several hundreds up to thousands of heart rate
measurements.