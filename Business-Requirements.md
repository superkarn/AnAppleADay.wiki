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
| Value Unit     |  ️        | Text               | Used for graphs  |

### Create An Activity
To create a new Activity, the user must specify a name and a Schedule.  By default all new Activities are set to Private.  The user can change this option to Public.  Optionally the user can add some description to the Activity.

### Deactivate An Activity
The user can deactivate his/her active Activities.  Doing so will put the Activity into an [inactive state](https://github.com/superkarn/AnAppleADay/wiki/Terminology#inactive-activity)/read-only mode.  Notifications will be disabled.  All the data will remain intact.

### Delete An Activity
The user can delete his/her Activities.  Doing so will delete all related data, including notifications.  If the user wants to keep the data, he/she should use the Deactivate option instead.

### Edit An Activity
The user can choose to edit his/her existing Activities.  The following properties are editable: name, description, private/public, Schedule, value unit.

### Reactivate An Activity
The user can reactivate his/her inactive Activities.  Doing so will put the Activity back into an [active state](https://github.com/superkarn/AnAppleADay/wiki/Terminology#active-activity).

### View a List of Activities
The user can view the list of their own Activities or the list of other users' public Activities.

### View An Activity's History
The user can view an Activity's history.  The history consists of data points when the User acknowledged an [Activity Instance](https://github.com/superkarn/AnAppleADay/wiki/Terminology#activity-instance) and marked a status.  The history can be displayed visually (e.g. a graph).  A future feature can include trophies/badges such as completed-10-in-a-row to encourage the User to continue the Activity.

### View An Activity Instance
The Activity Instance status can be 

- Fully Completed
- Partially Completed
- Not Completed / Skipped

If the Instance is not Skipped, it should have a timestamp of when it was marked.

Each Activity Instance can have a value associated.  When set, these values can be used to display a progress graph on the History page.


## [Notifications](https://github.com/superkarn/AnAppleADay/wiki/Terminology#notification)
### Setting Notifications
The user can set a Notification when creating or editing an Activity.  To start off, only Email notification is available.  This is simply on/off option for now.  When email notification is on, an email is sent to the user based on the specified Schedule.


## [Schedules](https://github.com/superkarn/AnAppleADay/wiki/Terminology#schedule)

### Setting Schedules
The user can set a Schedule when creating or editing an Activity.  To start off, the Schedule can comprise of simple options: daily and specific day of of the week, plus time of day.