
# Application Tables

## Activity
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| CreatorId         | FK    | ✔️        |        | ApplicationUser.Id |         |
| IsActive          |       | ✔️        |        | bool               | true    |
| PrivacyId         | FK    | ✔️        |        | ActivityPrivacy.Id | 1       |
| Name              |       | ✔️        | ✔️      | nvarchar           |         |
| Description       |       |          |        | nvarchar           |         |
| ValueUnit         |       |  ️        |        | nvarchar           |         |
| Schedule (cron)   |       |          |        | nvarchar           |         |
| CreatedDate       |       |  ️        |        | datetime           | UTC-now |
| LastModifiedDate  |       |          |        | datetime           | UTC-now |
| LastCompletedDate |       |          |        | datetime           |         |


## ActivityInstance         
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| ActivityId        | FK    | ✔️        |        | Activity.Id        |         |
| CreatorId         | FK    | ✔️        |        | ApplicationUser.Id |         |
| StatusId          | FK    | ✔️        |        | ActivityStatus.Id  | 1       |
| Value             |       |  ️        |        | nvarchar           |         |
| Notes             |       |          |        | nvarchar           |         |
| CreatedDate       |       |          |        | datetime           | UTC-now |
| LastModifiedDate  |       |          |        | datetime           | UTC-now |
                            
                            
## ActivityNotification        
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| ActivityId        | PK/FK | ✔️        | ✔️      | Activity.Id        |         |
| NotificationTypeId| PK/FK | ✔️        |        | NotificationType.Id|         |
| IsEnabled         |       | ✔️        |        | boolean            | true    |
| Recipient         |       | ✔️        |        | nvarchar           |         |

  
## ApplicationUser             
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| Username          |       | ✔️        | ✔️      | nvarchar           |         |
| IsActive          |       | ✔️        |        | boolean            | true    |
| Email             |       | ✔️        | ✔️      | nvarchar           |         |
| CreatedDate       |       |          |        | datetime           | UTC-now |


----                                            
# Look Up Tables            
                            
## ActivityPrivacy          
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| Name              |       | ✔️        | ✔️      | nvarchar           |         |
| Description       |       |          |        | nvarchar           |         |
                            
### Values                  
| Id | Name         | Description                                              |
|----|--------------|----------------------------------------------------------|
|  1 | Private      | Can be viewed only by owner                              |
|  2 | Public       | Can be viewed by anybody                                 |
                                                                               
                            
## ActivityStatus           
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| Name              |       | ✔️        | ✔️      | nvarchar           |         |
| Description       |       |          |        | nvarchar           |         |

### Values          
| Id | Name         | Description                                              |
|----|--------------|----------------------------------------------------------|
|  1 | Skipped      | Activity Instance was skipped (not completed)            |
|  2 | Partial      | Activity Instance was partially completed                |
|  3 | Completed    | Activity Instance was completed                          |
                            
                            
## NotificationType           
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| Name              |       | ✔️        | ✔️      | nvarchar           |         |
| Description       |       |          |        | nvarchar           |         |

### Values          
| Id | Name         | Description                                              |
|----|--------------|----------------------------------------------------------|
|  1 | Email        | Send notification to an email address                    |
|  2 | Sms          | Send notification to a Sms device                        |
|  3 | Browser      | Send notification via Broser Notification                |


