# Motivation

To separate the background operation in the service from the interactive app. RxJava will be used for all async communication,

The service will be only in use if background operation is enabled.

# Current setup

The app service is used to retrieve data from the service and to persist current parameters during rotation and other app lifecycle transitions.

# Target setup

## App state persistence

All objects representing the application state are persisted in a retained StateFragment. The StateFragment contains the following objects:

* BehaviourSubject<DataEvent> containing the latest Data

## Data retrieval 

All data retrieval operations are perfomed by objects created in the ˋonResume()ˋ method of the Main activity. These operations are deactivated in the ˋonPause()ˋ method.

ˋˋˋ
test code
ˋˋˋ


# Background service operation

The app service is only started for enabled background operation when the app is not running. This includes starting the service at boot time. 