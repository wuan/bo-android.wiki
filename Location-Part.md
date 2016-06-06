# Behaviour

The LocationHandler is responsible for providing informations about the location status.

We should be listening for Location-Updates when at least one of the two prerequisites are fulfilled.

- Warnings are enabled
- The Map is shown and
    - The user wants to see his own location
    - The Radar-View is displayed



#Observables

LocationHandler provides 2 Observables:

1. Observable returns current status whether the LocationProvider in use is running.
If it is running, it returns LocationProviderRunningEvent.
When the LocationProvider is not running, a LocationProviderStoppedEvent is sent containing the reason.

2. Observable returns the current Location of the User.
When the LocationProvider is stopped or the Provider is changed,
we send out and store NULL as Location to invalidate all existing locations.


# Interface
    interface LocationHandler {
        requestLPAvailabilityUpdates((LPAvailableEvent) -> Unit)
        removeLPAvailabilityUpdates((LPAvailableEvent) -> Unit)

        requestLocationUpdates((LocationEvent) -> Unit)
        removeLocationUpdates((LocationEvent) -> Unit)

        start()
        stop()
    }

    class LocationProviderAvailableEvent(val provider: String)

    class LocationProviderRunningEvent(provider: String): LPAvailableEvent(provider)

    class LocationProviderStoppedEvent(provider: String, val reason: LocationproviderStoppedReason): LocationProviderAvailableEvent(provider)

    enum class LocationProviderStoppedReason {
        LocationProviderDisabled,
        MissingPermission,
        Stopped
        Error
    }