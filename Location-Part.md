# Behaviour

The LocationHandler is responsible for providing informations about the location status.

##Observables

LocationHandler provides 2 Observable.

1. Observable returns current status if LocationProvider is running.
If everything is running, it returns LPAvailableEvent.
When something is not working as expected, an LPNotAvailableEvent ist sent containing the reason.

2. Observable returns the current Location of the User.
When the LocationProvider is stopped or the Provider is changed,
we send out and store NULL as Location to invalidate all existing locations.


# Interface

    sealed class LPAvailableEvent {
        class LPAvailable(val string: Provider)

        class LPNotAvailableEvent(val string: Provider, val reason: LPNotAvailableReason)
    }

    class enum LPNotAvailableReason {
        LPDisabled,
        MissingPermission,
        NotStarted,
        Stopped
        Error
    }