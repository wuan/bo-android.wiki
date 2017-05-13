The Notification Module is responsible for displaying Toasts, Notifications
and alerting the user by playing a sound and/or vibrating.

Three UserNotifications are provided:
- UserNotification.Lightning contains Date+Time when it happened, how far away the lightning strikes are depending on the direction and an optional action to be invoked when the user clicks on the notification
- UserNotification.Toast displays the provided message as a Toast with the specified duration
- UserNotification.Message displays a default notification with an optional action.
    This can be used to tell the User that he has disabled GPS and our app is still trying to receive Location with GPS

# Behaviour

LightningNotifications should only be shown, when the app is in background.
There is no need to display these Notifications when the app is in foreground.

# Interface

    interface NotificationHandler {
        fun removeLightningNotifications()

        fun showLightningNotification(time: Date, distanceList: List<LightningDistance>, action: () -> Unit)

        fun showNotification(title: String, message: String, action: () -> Unit)

        fun displayToast(message: String, duration: Int)
    }

    data class LightningDistance(val direction: String, val distance: Int)