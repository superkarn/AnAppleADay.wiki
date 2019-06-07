
# Application Tables

## Activity
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| CreatorId         | FK    | ✔️        | ✔️ (A)  | ApplicationUser.Id |         |
| Name              |       | ✔️        | ✔️ (A)  | string             |         |
| IsActive          |       | ✔️        |        | bool               | true    |
| PrivacyId         | FK    | ✔️        |        | ActivityPrivacy.Id | 1       |
| Description       |       |          |        | string             |         |
| ValueUnit         |       |          |        | string             |         |
| Schedule (cron)   |       |          |        | string             |         |
| CreatedDate       |       |          |        | datetime           | UTC-now |
| LastModifiedDate  |       |          |        | datetime           | UTC-now |
| LastCompletedDate |       |          |        | datetime           |         |


## ActivityInstance         
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| ActivityId        | FK    | ✔️        |        | Activity.Id        |         |
| CreatorId         | FK    | ✔️        |        | ApplicationUser.Id |         |
| StatusId          | FK    | ✔️        |        | ActivityStatus.Id  | 1       |
| Value             |       |          |        | string             |         |
| Notes             |       |          |        | string             |         |
| CreatedDate       |       |          |        | datetime           | UTC-now |
| LastModifiedDate  |       |          |        | datetime           | UTC-now |
                            
                            
## ActivityNotification        
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| ActivityId        | PK/FK | ✔️        | ✔️      | Activity.Id        |         |
| NotificationTypeId| PK/FK | ✔️        |        | NotificationType.Id|         |
| IsEnabled         |       | ✔️        |        | boolean            | true    |
| Recipient         |       | ✔️        |        | string             |         |

  
## ApplicationUser             
| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| Username          |       | ✔️        | ✔️      | string             |         |
| IsActive          |       | ✔️        |        | boolean            | true    |
| Email             |       | ✔️        | ✔️      | string             |         |
| CreatedDate       |       |          |        | datetime           | UTC-now |


----                                            
# Look Up Tables
Note that Look Up tables' primary keys `Id` are not identity (auto-increment).  In order to add new look up values, the new `Id` must be manually specified.  They also all have the following schema:

| Property          | Key   | Required | Unique | Values             | Default |
|-------------------|-------|----------|--------|--------------------|---------|
| Id                | PK    | ✔️        | ✔️      | int                |         |
| Name              |       | ✔️        | ✔️      | string             |         |
| Description       |       |          |        | string             |         |

## ActivityPrivacy           
| Id | Name         | Description                                              |
|----|--------------|----------------------------------------------------------|
|  1 | Private      | Can be viewed only by owner                              |
|  2 | Public       | Can be viewed by anybody                                 |


## ActivityInstanceStatus
| Id | Name         | Description                                              |
|----|--------------|----------------------------------------------------------|
|  1 | Skipped      | Activity Instance was skipped (not completed)            |
|  2 | Partial      | Activity Instance was partially completed                |
|  3 | Completed    | Activity Instance was completed                          |

 
## NotificationType  
| Id | Name         | Description                                              |
|----|--------------|----------------------------------------------------------|
|  1 | Email        | Send notification to an email address                    |
|  2 | Sms          | Send notification to a Sms device                        |
|  3 | Browser      | Send notification via Broser Notification                |


