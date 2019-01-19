
# Application Tables

## Activity
| Property          | Key   | Required | Values             | Default |
|-------------------|-------|----------|--------------------|---------|
| Id                | PK    | ✔️        | int                |         |
| OwnerId           | FK    | ✔️        | User.Id            |         |
| Name              |       | ✔️        | nvarchar           |         |
| Description       |       |          | nvarchar           |         |
| ValueUnit         |       |  ️        | nvarchar           |         |
| Schedule (cron)   |       | ✔️        | nvarchar           |         |
| PrivacyId         | FK    | ✔️        | ActivityPrivacy.Id | 1       |
| StateId           | FK    | ✔️        | ActivityState.Id   | 1       |
| CreatedDate       |       | ✔️        | datetime           | UTC-now |
| LastModifiedDate  |       |          | datetime           | UTC-now |
| LastCompletedDate |       |          | datetime           |         |


## ActivityInstance         
| Property          | Key   | Required | Values             | Default |
|-------------------|-------|----------|--------------------|---------|
| Id                | PK    | ✔️        | int                |         |
| ActivityId        | FK    | ✔️        | Activity.Id        |         |
| StatusId          | FK    | ✔️        | ActivityStatus.Id  | 1       |
| CreatedDate       |       | ✔️        | datetime           | UTC-now |
| LastModifiedDate  |       |          | datetime           | UTC-now |
| Value             |       |  ️        | nvarchar           |         |
| Notes             |       |          | nvarchar           |         |
                            
                            
## ActivityNotification        
| Property          | Key   | Required | Values             | Default |
|-------------------|-------|----------|--------------------|---------|
| ActivityId        | PK/FK | ✔️        | Activity.Id        |         |
| NotificationTypeId| FK    | ✔️        | NotificationType.Id|         |
| IsEnabled         |       | ✔️        | boolean            |         |
| Recepient         |       | ✔️        | nvarchar           |         |

  
## User             
| Property          | Key   | Required | Values             | Default |
|-------------------|-------|----------|--------------------|---------|
| Id                | PK    | ✔️        | int                |         |
| Username          |       | ✔️        | nvarchar           |         |
| Email             |       | ✔️        | nvarchar           |         |
| CreatedDate       |       | ✔️        | datetime           | UTC-now |
                            
                            
----                        
# Look Up Tables            
                            
## ActivityPrivacy          
| Property          | Key   | Required | Values             | Default |
|-------------------|-------|----------|--------------------|---------|
| Id                | PK    | ✔️        | int                |         |
| Name              |       | ✔️        | nvarchar           |         |
| Description       |       |          | nvarchar           |         |
                            
### Values                  
| Id | Name         | Description                                   |
|----|--------------|-----------------------------------------------|
|  1 | Private      | Can be viewed only by owner                   |
|  2 | Public       | Can be viewed by anybody                      |
                            
                            
## ActivityState            
| Property          | Key   | Required | Values             | Default |
|-------------------|-------|----------|--------------------|---------|
| Id                | PK    | ✔️        | int                |         |
| Name              |       | ✔️        | nvarchar           |         |
| Description       |       |          | nvarchar           |         |
                            
### Values                  
| Id | Name         | Description                                   |
|----|--------------|-----------------------------------------------|
|  1 | Active       | Notifications will be sent on schedule        |
|  2 | Inactive     | Notifications will not be sent                |
                            
                            
## ActivityStatus           
| Property          | Key   | Required | Values             | Default |
|-------------------|-------|----------|--------------------|---------|
| Id                | PK    | ✔️        | int                |         |
| Name              |       | ✔️        | nvarchar           |         |
| Description       |       |          | nvarchar           |         |

### Values          
| Id | Name         | Description                                   |
|----|--------------|-----------------------------------------------|
|  1 | Skipped      | Activity Instance was skipped (not completed) |
|  2 | Partial      | Activity Instance was partially completed     |
|  3 | Completed    | Activity Instance was completed               |
                            
                            
## NotificationType           
| Property          | Key   | Required | Values             | Default |
|-------------------|-------|----------|--------------------|---------|
| Id                | PK    | ✔️        | int                |         |
| Name              |       | ✔️        | nvarchar           |         |
| Description       |       |          | nvarchar           |         |

### Values          
| Id | Name         | Description                                   |
|----|--------------|-----------------------------------------------|
|  1 | Email        | Send notification to an email address         |
|  2 | Sms          | Send notification to a Sms device             |
|  3 | Browser      | Send notification via Broser Notification     |


