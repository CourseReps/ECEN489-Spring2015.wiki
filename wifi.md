# WifiManager in Android


Applications developed on Android can have access to the state of Wireless connections at very low level, these applications can have access to almost all functionalities of a WiFi Connection.

The information that an application can access includes connected network's link speed,IP address, negotiation state, other networks information. Applications can also scan, add, save, terminate and initiate WiFi connections.

This WifiManager class object can be instantiated using following syntax  
`WifiManager wifimanager = (WifiManager) getSystemService(Context.WIFI_SERVICE);`   
This `wifimanager` object can access many methods that can provide almost all details as mentioned in second paragraph. List of some common syntax's are as follows   
`To get BSSID :: wifiManager.getConnectionInfo().getBSSID()`   
`To get RSSID :: wifiManager.getConnectionInfo().getRssi()`   
`To get MAC ID:: wifiManager.getConnectionInfo().getMacAddress()`  
`To reconnect :: wifiManager.reconnect()`  
`To disconnect:: wifiManager.disconnect()`  
`To get List of available networks :: wifiManager.startScan()`

Here to get the list of available networks i.e to read the startScan() of wifimanager results one should take care to register the BroadcastReceiver, which can be done using register method with scanreceiver class object and Intent as an input arguments. The syntax for the same will be as follows.  
`class WifiScanReceiver extends BroadcastReceiver { //This class can be nested class inside your Activity class`  
`public void onReceive(Context c, Intent intent) { //This method is used to read the scan results`  
`}`  
`}`  
`The following syntax can be called in onCreate() method of the activity class`  
`WifiScanReceiver wifiReciever = new WifiScanReceiver();`  
`registerReceiver(wifiReciever, new IntentFilter(WifiManager.SCAN_RESULTS_AVAILABLE_ACTION));`  

The list returned by this `startScan()` method of wifimanger is of ScanResult type. The information in these list objects can be accessed as follows:  
`List<ScanResult> wifiList = wifimanager.startScan();`  
`(wifiList.get(1)).toString(); //converts data of ScanResult() to String`  
  
