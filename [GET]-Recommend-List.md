## Recommend List
### [Get]~/api/mainpage/recommend
- Request-Header

     `Content-Type` : `application/json`

- Response-body  
     `image` : String,  
     `title`: String,   

- SUCCESS

    ```json
        {
            "success": true,
            "message": "메인뷰 추천 목록 조회 성공",
            "data": {
                "mainRecommend": [
                    {
                        "image": "",
                        "title": "싱스트리트"
                    },
                    {
                        "image": "",
                        "title": "하하네"
                    },
                    {
                        "image": "",
                        "title": "드림걸즈"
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