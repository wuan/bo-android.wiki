The Notfication Module is responsible for displaying Toasts and Notifications
and alert the User by playing a sound or vibrating.

# Behaviour

# Interface

    interface NotificationHandler {
        fun displayToast(val message: String, val length: Int)

        fun showLightningNotification(val time: Date, 
                                      val lightningDistanceList: List<LightningDistance>,
                                      val title: String)

        fun closeLightningNotification()

        //Needs to be called, when the user should be alerted with sound and/or vibration
        fun signal()
    }

    fun createNotificationHandler(context: Context): NotificationHandler