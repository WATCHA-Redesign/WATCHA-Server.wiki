## High Score Recommendation
### [Get]~/api/searchpage/high
- Request-Header

     `Content-Type` : `application/json`

- Response-body  
     `image` : String,  
     `name`: String,  

- SUCCESS

    ```json
        {
            "success": true,
            "message": "검색뷰 높은 평점 추천 콘텐츠 조회 성공",
            "data": {
                "mainPedia": [
                    {
                        "image": "https://watcha.s3.ap-northeast-2.amazonaws.com/img_search_line1/card_search_small_1_ios.jpg",
                        "name": "피터팬"
                    },
                    {
                        "image": "https://watcha.s3.ap-northeast-2.amazonaws.com/img_search_line1/card_search_small_2_ios.jpg",
                        "name": "빌리앨리어트"
                    },
                    {
                        "image": "https://watcha.s3.ap-northeast-2.amazonaws.com/img_search_line1/card_search_small_3_ios.jpg",
                        "name": "블루"
                    },
                    {
                        "image": "https://watcha.s3.ap-northeast-2.amazonaws.com/img_search_line1/card_search_small_4_ios.jpg",
                        "name": "한자들어간영화"
                    },
                    {
                        "image": "https://watcha.s3.ap-northeast-2.amazonaws.com/img_search_line1/card_search_small_5_ios.jpg",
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