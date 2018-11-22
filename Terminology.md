## Activity
An **activity** is the core item that the user wants to track.  This can be anything such as 
- Eating an apple
- Doing an exercise
- Going for a walk
- Reading a article
- Writing a chapter

An Activity has 2 states: [Active](#active-activity) and [Inactive](#activity-activity).  
An Activity can be [Private](#private-activity) or [Public](#public-activity).

### Active Activity
When an Activity is created, it is in "active" state by default.  In this state, the Activity contains all the normal functionalities such as notifications.

### Inactive Activity
The user can choose to deactivate an Activity.  Doing so puts the Activity into "inactive" state or "read-only" mode.  Some features such as notifications are disabled.

### Private Activity
A private Activity is viewable only by the creator.  It is hidden from all the other users.

### Public Activity
A public Activity is viewable by any user.


## Notification
A notification is a way for the A3D application to alert the user, such as email or SMS.


## Schedule
A **schedule** determines the desired tracking of an activity.  It does not exist by itself, but is tied to an Activity.

Some examples are
- Every day at 05:00 PM (Going for a walk every day.)
- Every Sunday at 12:00 PM (Writing a chapter every Sunday.)
- Every Monday, Wednesday, Friday at 10:30 AM (Doing an exercise every M, W, F.)

