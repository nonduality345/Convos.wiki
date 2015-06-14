# API Interface

## Required Headers
- All calls to the API require the X-Authorization header. This header, for the purposes of this small example, requires only that the user_id value of the user making the call. In a real world application, this header would contain an authorization token that the Convo resource server would use to identify the resource owner (user). For simplicity, I am storing the user's id in this header:

    **X-Authorization**: 9999

## Endpoints
### /api/Convo

- **GET** - When performing the GET method on this endpoint, the application returns a list of all Convos where the user is either the creator or the participant. By default, the endpoint, as is, will return the first page of 10 Convos for the user. Paging can be facilitated with query string variables:

    - **/api/Convo?index=1&count=20&before=**
- **POST** - 

/api/Convo/{convoId}

/api/Convo/{convoId}/Message

/api/Convo/{convoId}/Message/{messageId}