## Activity
An **activity** is the core item that the user wants to track.  This can be anything such as 
- Eating an apple
- Doing an exercise
- Going for a walk
- Reading a article
- Writing a chapter
- Tracking "what I am thankful for today"
- Tracking "what did I learn today"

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


## Activity Instance
An Activity Instance is one occurrence of an Activity that is triggered based on the Activity's schedule.  If an Activity is scheduled to trigger every Monday, Wednesday, Friday, then each week, the Activity will have 3 Activity Instances.

An Activity Instance has a timestamp of when it was acknowledged and can be one of 3 types:
- Fully Completed
- Partially Completed
- Not Completed / Skipped

An Activity Instance has a Value property.  This property can be used to to measure progress over time (maybe for graphing).


## Notification
A notification is a way for the A3D application to alert the user, such as email or SMS.


## Schedule
A **schedule** determines the desired tracking of an activity.  It does not exist by itself, but is tied to an Activity.

Some examples are
- Every day at 05:00 PM (Going for a walk every day.)
- Every Sunday at 12:00 PM (Writing a chapter every Sunday.)
- Every Monday, Wednesday, Friday at 10:30 AM (Doing an exercise every M, W, F.)

