# Behaviour

The LocationHandler is responsible for providing informations about the location status.

#Observables

LocationHandler provides 2 Observables:

1. Observable returns current status whether the LocationProvider in use is running.
If it is running, it returns LPAvailableEvent.
When the LocationProvider is not running, a LPNotAvailableEvent is sent containing the reason.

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

    class LPAvailableEvent(val provider: String)

    class LPAvailableEvent(provider: String): LPAvailableEvent(provider)

    class LPNotAvailableEvent(provider: String, val reason: LPNotAvailableReason): LPAvailableEvent(provider)

    enum class LPNotAvailableReason {
        LPDisabled,
        MissingPermission,
        Stopped
        Error
    }