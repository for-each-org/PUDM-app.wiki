# Notifications
## ListElement
### Intended Behavior
Display a single notification.
### Schema
Object received in `props`:
```
{
  notification: {
    content [String],
    time [Unix time],
    group [int],
    id [int],
  },
  groups: [Array],
  onClick [Function]
}
```
## Previous Notification List
### Intended Behavior
List previously received notifications for the application user. 
### Schema
Assume the notification received is an object with the following schema:
```
notifications: [
    {
      id: <Int>, 
      time: <UNIX Time>,
      content: <String>,
      group: <Int>
    },
    ...
 ]
```
# Notification Form Elements
## Dropdown
### Intended Behavior
Display dropdown menu of groups to send a notification to.
### Schema

Object received in props:
```
{
  group_list : [
    //group_names [String]
  ],
  selectGroup [Function]
}
```
## Textfield
### Intended Behavior
Display a text field to enter notification content.
### Schema
Object received in props:
```
{
  content [String],
  updateContent [Function]
}
```
## Timepicker
### Intended Behavior
Display a time picker to schedule notifications.
### Schema
Object received in props:
```
{
  time [24 hr format],
  onChange [Function]
}
```
## Button
### Intended Behavior
A generic button for the form.
### Schema
Object received in props:
```
{
  display-name [String],
  onClick [Function]
}
```
# Other
## Check-in List
### Intended Behavior
Display list of PUDM users who are signed up for an event. This will be used by administrators to check people in for the event. 
### Schema
The data received from the server will be of the form:
```
checkInList: [ {name: <String>, email: <String>, bag: <Bool>, checkIn: Boolean } ]
```