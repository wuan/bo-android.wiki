The LocationHandler is responsible for providing informations about the location status.

# Behaviour

We should be listening for Location-Updates when at least one of the two prerequisites are fulfilled.

- Warnings are enabled
- The Map is shown (Maybe just use BackgroundHandler??) and
    - The user wants to see his own location and/or
    - The Radar-View is displayed

Listening can be started/stopped with the appropriate methods of the interface.

## Locations

Locations are instances of android.location.Location.

At least the following Properties are set:
- Provider
- Longitude
- Latitude
- Time


#Observables

When a client registers for updates from any of the 2 Observables,
it receives the last known status and all subsequent ones.

LocationHandler provides 2 Observables:

1. Observable returns current status whether the LocationProvider in use is running.
If it is running, it returns LocationProviderRunningEvent.
When the LocationProvider is not running, a LocationProviderStoppedEvent is sent containing the reason.

2. Observable sends out and stores the current Location of the User when we receive a Location from Android.
When the LocationProvider is stopped or the Provider is changed,
we send out NULL as Location to invalidate all existing locations.
Furthermore we store NULL to tell new clients that there is currently no Location available.


# Interface
    interface LocationHandler {
        requestLPAvailabilityUpdates((LocationProviderAvailableEvent) -> Unit)
        removeLPAvailabilityUpdates((LocationProviderAvailableEvent) -> Unit)

        requestLocationUpdates((LocationEvent) -> Unit)
        removeLocationUpdates((LocationEvent) -> Unit)

        //Other parts of the app should tell the Locationhandler to start/stop listening
        start()
        stop()

        //Get the name of the current LocationProvider
        getCurrentLocationProvider(): String
    }

    //Creates a LocationHandler
    fun createLocationHandler(context: Context, backgroundHandler: BackgroundHandler): LocationHandler

    class LocationProviderAvailableEvent(val provider: String)

    class LocationProviderRunningEvent(provider: String): LPAvailableEvent(provider)

    class LocationProviderStoppedEvent(provider: String, val reason: LocationproviderStoppedReason): LocationProviderAvailableEvent(provider)

    enum class LocationProviderStoppedReason {
        //User disabled the Location Provider (GPS or Network Provider)
        LocationProviderDisabled,

        //We do not have the permission to request updates from the selected LocationProvider
        MissingPermission,

        //If Warnings are disabled, Main-Activity is not shown, own location and Radar-View are not shown
        Stopped

        //Exception occured
        Error
    }