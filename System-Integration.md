Two M5Stack Core2 are the player handheld devices, which will be communicating with a baseboard node. Two ultrasonic nodes will be connected to the baseboard and positioned towards each player to form the arena. Sensors will be used to determine if a player has fled the arena. The diagram below illustrates this setup.
![Screenshot 2025-05-15 100531](https://github.com/user-attachments/assets/86f8bc35-5ab4-4ae5-8731-79eeefd7b4a6)

1. Ultrasonic Sensors:
Used to detect player distance from the baseboard. The distance measured from the ultrasonic sensors will be in meters and centimetres.
2. Bluetooth RSSI:
Used to estimate the proximity of each Core2 from the baseboard. The type of data will be relative signal strength values (dBm) which will be advertised regularly from each Core2.
 
# Integration

1. The two Ultrasonic Sensors are connected and interfaced via GPIO pins.
2. RSSI Data is captured through BLE receiving on the baseboard device. The baseboard scans for advertising packets and periodically collects RSSI data from the two known Core2 addresses.
3. The data is then processed on the base board by:
-          Aggregating RSSI and ultrasonic data.
-          Determining if a player has moved beyond the threshold of 2 meters
-          Broadcasting flee status using BLE advertising.
