The Notfication Module is responsible for displaying Toasts, Notifications
and alerting the user by playing a sound and/or vibrating.

# Behaviour

LightningNotifications should only be shown, when the app is in background.
There is no need to display these Notifications when the app is in foreground.

# Interface

    interface NotificationHandler {
        fun displayToast(val message: String, val length: Int)

        fun showLightningNotification(time: Date, 
                                      lightningDistanceList: List<LightningDistance>,
                                      title: String,
                                      action: () -> Unit)

        fun clearAllLightningNotifications()

        //Used to display notifications such as "Disabled LocationProvider while app is in background"
        fun showNotification(title: String, message: String, action: () -> Unit)

        //Should be called, when the user is going to be alerted with sound and/or vibration
        fun signal()
    }

    fun createNotificationHandler(context: Context): NotificationHandler

    data class LightningDistance(val direction: String, val distance: Int)