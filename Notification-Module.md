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
        fun clearAllLightningNotifications()

        //Display a Notification to the User
        fun showNotification(notification: UserNotification)
    }

    fun createNotificationHandler(context: Context): NotificationHandle

    sealed class UserNotification {
        class Lightning(val time: Date, val distanceList: List<LightningDistance>, val action: () -> Unit) : UserNotification()

        class Toast(val: message: String, val duration: Int) : UserNotification()

        class Message(val title: String, val message: String, val action: () -> Unit) : UserNotification()
    }

    data class LightningDistance(val direction: String, val distance: Int)