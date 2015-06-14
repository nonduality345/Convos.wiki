# API Interface

## Required Headers
- All calls to the API require the X-Authorization header. This header, for the purposes of this small example, requires only that the user_id value of the user making the call. In a real world application, this header would contain an authorization token that the Convo resource server would use to identify the resource owner (user). For simplicity, I am storing the user's id in this header:

    **X-Authorization**: 9999

## Endpoints
### /api/Convo

- #### GET

    When performing the GET method on this endpoint, the application returns a list of all Convos where the user is either the creator or the participant. By default, the endpoint, as is, will return the first page of 10 Convos for the user. Paging is facilitated using the paging methodology described [here](https://github.com/nonduality345/Convos/wiki/Paging-Methodology).

    - ##### Request 

        - ###### Headers

            - **X-Authorization**: {userId} _Required_

        - ###### Body

            - _None_

    - ##### Response

        - ###### Headers

            - **X-Result-Code**: {resultCode}

            This header holds the custom result code of the operation. The code is unique to the domain of the application and is described here.

            - **X-Message**

            In the case of 4xx responses from the API, this header will hold a message describing the client based error that occurred.

            - **Cache-Control**

            - **X-Last-Modified**

            This header holds the last Convo that was created before the date and time specified in the _before_ query string parameter. If there is no _before_ query string parameter, a default date and time of _9999-12-31T23:59:59_ is considered. This value is important for cache invalidation. If a new Convo is created sooner than the last Convo before the date and time specified in the _before_ query string parameter, but still occurs before the _before_ date and time, the contents of the response would change. Therefore, the cache should be invalidated as such.

            - **X-Response-Count**

            This header will hold the number of Convos that were returned in the current request.

            - **X-Total-Count**

            This header will hold the total number of Convos in the user's inbox (subject to the _before_ query string parameter constraint).

            - **X-URI-Next-Page**
            - **X-URI-Previous-Page**
- **POST** - 

/api/Convo/{convoId}

/api/Convo/{convoId}/Message

/api/Convo/{convoId}/Message/{messageId}