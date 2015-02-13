# LocationManager #

The basic concepts involved in accessing the current geographical location(latitude, longitude) from a GPS enabled android device will be discussed in this tutorial. 
LocationManager class provides access to the system location services. These services allow applications to obtain periodic updates of the device's geographical location, or to fire an application-specified `Intent` when the device enters the proximity of a given geographical location.

The instance of this class is generally retrieved through
 `Context.getSystemService(Context.LOCATION_SERVICE)` 


## Important Public Methods and Constants ##

1. `String GPS_PROVIDER` is a constant that has the name of the GPS location provider.

2. `String NETWORK_PROVIDER` is a constant that has the name of the network location provider. 

3. `public Location getLastKnownLocation (String provider)`
 * Returns a Location indicating the data from the last known location fix obtained from the given provider.
 * This can be done without starting the provider. Note that this location could be out-of-date, for example if the device was turned off and moved to another location.
 * If the provider is currently disabled, null is returned.

4. `public LocationProvider getProvider (String name)`
 * Returns the information associated with the location provider of the given name, or null if no provider exists by that name.
 * Note that this method returns an object of the class `LocationProvider`. This object can be used to get information about the location service provider. Some example methods that `LocationProvider` class implements are `getPowerRequirement()`, `hasMonetaryCost()`, `requiresCell()`, `requiresNetwork()` etc.

5. `public boolean isProviderEnabled (String provider)`
 * Returns the current enabled/disabled status of the given provider.
 * The result from this method can be used to alert the user to enable GPS.

6. `public void requestLocationUpdates (String provider, long minTime, float minDistance, LocationListener listener)`
 Parameters:
 *`provider` - the name of the provider with which to register
 *`minTime`  - minimum time interval between location updates, in milliseconds
 *`minDistance` - minimum distance between location updates, in meters
 *`listener` - a LocationListener whose onLocationChanged(Location) method will be called for each location update

7. `public void setTestProviderLocation (String provider, Location loc)`
 * Sets a mock location for the given provider.
 * This location will be used in place of any actual location from the provider. The location object must have a minimum number of fields set to be considered a valid LocationProvider Location, as per documentation on Location class.


