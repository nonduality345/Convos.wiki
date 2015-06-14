# Object Structure

There are two major types of objects that are returned by the API. One is a Convo object and the other is a Message Object. Details for each object are below.

## Convo Object

Convo objects hold all of the relevant information for a specific Convo.

Field Name | Field Type | Description | Notes 
-----------|------------|-------------|--------
Creator | long | The Id of the user who created this Convo | This Id references the user_id of the user
DateCreated | DateTime | The date this Convo was created |
DateOfLastMessage | DateTime? | The date at which the last message in the convo was added | This field is nullable and is a helper field for clients to identify which Convos have new messages in them
DateUpdated | DateTime | The date this Convo was updated
Id | long | The Id of this Convo
NumMessages | int | The number of messages that are in this Convo
Participant | long | The other user who is participating in this Convo | This Id references the user_id of the user
Subject | string | The subject of the Convo

Sample Object:

```json
{
    "Creator": 1,
    "DateCreated": "2015-06-14T22:51:20.703",
    "DateOfLastMessage": "2015-06-14T22:51:20.703",
    "DateUpdated": "2015-06-14T22:51:20.703",
    "Id": 46,
    "NumMessages": 5,
    "Participant": 2,
    "Subject": "Sample Subject"
}
```

## Message Object