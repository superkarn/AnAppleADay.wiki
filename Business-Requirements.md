## Application Navigation
![ApplicationMap](https://github.com/superkarn/ratana-assets/blob/master/projects/AnAppleADay/wiki/Business-Requirements/ApplicationMap.png)

## [Activities](https://github.com/superkarn/AnAppleADay/wiki/Terminology#activity)
An Activity has the following properties (this table might not match the technical models).

| Property       | Required | Values             | Description      |
|----------------|----------|--------------------|------------------|
| Name           | ✔️        | Text               |                  |
| Schedule       | ✔️        | Schedule           |                  |
| Notification   | ✔️        | [Email]            | Default: On      |
| Description    |          | Text               |                  |
| Privacy        | ✔️        | [Private, Public]  | Default: Private |
| State          | ✔️        | [Active, Inactive] | Default: Active  |

### Create Activities
To create a new Activity, the user must specify a name and a Schedule.  By default all new Activities are set to Private.  The user can change this option to Public.  Optionally the user can add some description to the Activity.

### Deactivate Activities
The user can deactivate his/her active Activities.  Doing so will put the Activity into an [inactive state](https://github.com/superkarn/AnAppleADay/wiki/Terminology#inactive-activity)/read-only mode.  Notifications will be disabled.  All the data will remain intact.

### Delete Activities
The user can delete his/her Activities.  Doing so will delete all related data, including notifications.  If the user wants to keep the data, he/she should use the Deactivate option instead.

### Edit Activities
The user can choose to edit his/her existing Activities.  The following properties are editable: name, description, private/public, Schedule.

### List Activities
The user can view the list of their own Activities or the list of other users' public Activities.

### Reactivate Activities
The user can reactivate his/her inactive Activities.  Doing so will put the Activity back into an [active state](https://github.com/superkarn/AnAppleADay/wiki/Terminology#active-activity).


## [Notifications](https://github.com/superkarn/AnAppleADay/wiki/Terminology#notification)
### Setting Notifications
The user can set a Notification when creating or editing an Activity.  To start off, only Email notification is available.  This is simply on/off option for now.  When email notification is on, an email is sent to the user based on the specified Schedule.


## [Schedules](https://github.com/superkarn/AnAppleADay/wiki/Terminology#schedule)

### Setting Schedules
The user can set a Schedule when creating or editing an Activity.  To start off, the Schedule can comprise of simple options: daily and specific day of of the week, plus time of day.