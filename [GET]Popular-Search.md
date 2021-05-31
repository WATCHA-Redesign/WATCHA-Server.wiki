## Popular Search
### [Get]~/api/searchage/popular
- Request-Header

     `Content-Type` : `application/json`

- Response-body  
     `image` : String,  
     `name`: String

- SUCCESS

    ```json
        {
            "success": true,
            "message": "검색뷰 인기 검색 콘텐츠 조회 성공",
            "data": {
                "searchPopular": [
                    {
                        "image": "https:~",
                        "name": "피터팬"
                    },
                    {
                        "image": "https:~",
                        "name": "빌리앨리어트"
                    },
                    {
                        "image": "https:~",
                        "name": "블루"
                    },
                    {
                        "image": "https:~",
                        "name": "한자들어간영화"
                    },
                    {
                        "image": "https:~",
                        "name": "소울"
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