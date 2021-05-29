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
                "mainPedia": [
                    {
                        "image": "https://watcha.s3.ap-northeast-2.amazonaws.com/img_search_line2/card_search_big_android1.jpg",
                        "name": "당신이 좋아할 컨텐츠"
                    },
                    {
                        "image": "https://watcha.s3.ap-northeast-2.amazonaws.com/img_search_line2/card_search_big_android1.jpg",
                        "name": "시도해보는 새로운"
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