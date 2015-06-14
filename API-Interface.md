API Interface

Required Headers
- All calls to the API require the X-Authorization header. This header, for the purposes of this small example, requires only that the user_id value of the user making the call. In a real world application, this header would contain an authorization token that the Convo resource server would use to identify the resource owner (user). For simplicity, I am storing the user's id in this header.
-- X-Authorization: 9999

/api/Convo
- GET - 
- POST

/api/Convo/{convoId}

/api/Convo/{convoId}/Message

/api/Convo/{convoId}/Message/{messageId}