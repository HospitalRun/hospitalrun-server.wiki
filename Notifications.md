This document is meant to capture the outcomes of the planning meeting from 5/26/16 https://github.com/HospitalRun/planning/blob/master/projects/notifications/README.md

# Purpose of Notifications

# Notification Attributes
The following attributes will be needed in the frontend to properly display notifications.

- msg: markup message to be displayed in the notification
- route_msg: markup message to be displayed at the top of a template when the notification is the basis of the route navigation
- route: slash-based route of the given object
- object_id: internal identifier of the object referenced in the route
- object_type: object type of the internal object referenced in the route
- user_id: identifier of the user who should receive this notification
- read_flag: boolean true/false marking whether a message has been read



