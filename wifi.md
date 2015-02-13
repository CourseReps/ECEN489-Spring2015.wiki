# WifiManager in Android


Applications developed on Android can have access to the state of Wireless connections at very low level, these applications can have access to almost all functionalities of a WiFi Connection.

The information that an application can access includes connected network's link speed,IP address, negotiation state, other networks information. Applications can also scan, add, save, terminate and initiate WiFi connections.

This WifiManager class object can be instantiated using following syntax  
`WifiManager wifimanager = (WifiManager) getSystemService(Context.WIFI_SERVICE);`   
This `wifimanager` object can access many methods that can provide almost all details as mentioned in second paragraph. List of some common syntax's are as follows   
`To get BSSID :: wifiManager.getConnectionInfo().getBSSID()`   
`To get RSSID :: wifiManager.getConnectionInfo().getRssi()` 