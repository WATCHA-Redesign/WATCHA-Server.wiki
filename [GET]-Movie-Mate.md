## Movie Mate
### [Get]~/api/searchpage/mate
- Request-Header

     `Content-Type` : `application/json`

- Response-body  
     `name` : String,  
     `role`: Boolean  

- SUCCESS

    ```json
        {
            "success": true,
            "message": "영화 메이트 조회 성공",
            "data": {
                "searchMate": [
                    {
                        "name": "봉준호",
                        "role": "false"
                    },
                    {
                        "name": "윤여정",
                        "role": "true"
                    },
                    {
                        "name": "팀버튼",
                        "role": "false"
                    },
                    {
                        "name": "박찬욱",
                        "role": "false"
                    },
                    {
                        "name": "서현경",
                        "role": "true"
                    },
                    {
                        "name": "로버트패틴슨",
                        "role": "true"
                    },
                    {
                        "name": "크리스토퍼놀란",
                        "role": "false"
                    },
                    {
                        "name": "김초희",
                        "role": "true"
                    },
                    {
                        "name": "이병헌",
                        "role": "true"
                    },
                    {
                        "name": "김민영",
                        "role": "true"
                    },
                    {
                        "name": "앤해서웨이",
                        "role": "true"
                    },
                    {
                        "name": "엠마왓슨",
                        "role": "true"
                    },                    
                    {
                        "name": "변요한",
                        "role": "true"
                    }, 
                    {
                        "name": "김은숙",
                        "role": "false"
                    }, 
                    {
                        "name": "김순옥",
                        "role": "false"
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