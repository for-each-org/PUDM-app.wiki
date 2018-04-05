### Users
| Email (PK)      | Name           | Check-In  | Bag |
| ------------- |:-------------:|:-----:|-----:|
| String      | String | Bool | Bool |

___

### Device
| Device ID | Device Token  | Group  |
|:-------------:|:-------------:|:-----:|
| Int     | Int | String  | Int |

___

### Group 
| ID (PK)      | Color | 
|:-------------:|:-------------:| 
|Int|String|

___

### Notifications
| ID (PK)      | Time to Notify | Notification (Content) | Group  |
|:-------------:|:-------------:|:-----:|:-----:|
| Int     | UnixTime | String  | Int |

___

