## Wathing List
### [Get]~/api/mainpage/watching
- Request-Header

     `Content-Type` : `application/json`

- Response-body  
     `image` : String,  
     `title`: String,  
     `progress`: Int  

- SUCCESS

    ```json
        {
            "success": true,
            "message": "메인뷰 시청중 목록 조회 성공",
            "data": {
                "mainWatching": [
                    {
                        "image": "",
                        "title": "캐롤",
                        "progress": 20
                    },
                    {
                        "image": "",
                        "title": "검정고무신",
                        "progress": 50
                    },
                    {
                        "image": "",
                        "title": "시카고",
                        "progress": 80
                    }
                ]
            }
        }
    ```

- SERVER ERROR


    ```json
        {
            "status": 500,
            "message": "Server Error"
        }
    ```