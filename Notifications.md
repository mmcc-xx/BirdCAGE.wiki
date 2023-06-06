# Notifications
If you wish to receive notifications when birds are detected, go to Notifications Settings in the Settings menu.

![Notifications Settings screenshot](https://github.com/mmcc-xx/BirdCAGE/blob/main/screenshots/notifications.jpg?raw=true)

Here you can define up to 3 services, such as email, SMS, Slack, etc., that you wish to get notifications through. These notifications are powered by Apprise, so check out the [Apprise wiki](https://github.com/caronc/apprise/wiki) to see how to define the URLs for these services.

By just defining the services, you won't getting any notifications. To get notifications you must associate one or more of your services with your Detection Filters settings. 

For example, if you want to get a notification through Service 1 for any bird that is detected that is logged but not recorded, click the Service 1 checkbox in the Log row. If you wan to get a notification through Service 2 for any bird that is detected that is recorded but is not considered at the alert level, click the Service 2 checkbox in the Record row. If you want to get a notification through Services 1, 2 and 3 for birds at the Alert level, click all three boxes in the Alert row.