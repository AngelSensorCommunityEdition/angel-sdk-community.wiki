## Documentation
 - [developers protocols](http://angelsensor.com/protocols/)
 - [heart rate](https://developer.bluetooth.org/gatt/services/Pages/ServiceViewer.aspx?u=org.bluetooth.service.heart_rate.xml)
 - [facebook group](https://www.facebook.com/groups/angelsensor/)


## Forks and Repos
 - [vaggos2002](https://github.com/vaggos2002/py-angel-sensor)

   Python samples without the need of a BLED112

 - [more Bluetooth](https://gist.github.com/williamsdoug/2c0bf95c068fbe6f027c56927b41a62d)

 - [frals](https://github.com/frals/angel-sdk/)

   sample-app now stays active in the background, so your device stays connected
   * still crashes when in landscape-mode

 - [NodeJS interface](https://github.com/tobiasfabian/Angel-Sensor-Node.js)

   For those who are easier with JavaScript

## Compatible apps
### [Sleep as Android](http://sleep.urbandroid.org/)([Google Play](https://play.google.com/store/apps/details?id=com.urbandroid.sleep))
   
   Angelsensor can connect to the app and the heartrate is recored. The have some votingsystem for suggestions. One of the suggestions is the [integration of Angelsensor](https://urbandroid.uservoice.com/forums/264867-sleep-as-android/suggestions/12299820-angel-sensor-integration).
 
### [RunnerUp](https://github.com/jonasoreland/runnerup) ([Google Play](play.google.com/store/apps/details?id=org.runnerup), [F-Droid](https://f-droid.org/repository/browse/?fdid=org.runnerup))

   [Current bug-tracker-bug](https://github.com/jonasoreland/runnerup/issues/418)

   Bluetooth SMART (BLE) recognizes AngelSensor right out of the box if you are on Android 4.3 or lower.
   Even though the same UUID is advertised by AngelSensor, the app won't find it when scanned with it.

   A simple workaround is the following patch which activates the legacy without scan:
  ```
@@ -65,7 +66,7 @@ public class AndroidBLEHRProvider extends BtHRBase implements HRProvider {
     static final UUID[] SCAN_UUIDS = {
         HRP_SERVICE
     };
-    static boolean AVOID_SCAN_WITH_UUID = false;
+    static boolean AVOID_SCAN_WITH_UUID = true;
     static boolean CONNECT_IN_OWN_THREAD_FROM_ON_LE_SCAN = false;
 
     static {
  ```
   The downside would be that you have to compile it yourself from sources.
