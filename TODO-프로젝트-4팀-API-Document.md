# TODO-4 API
| URL | 메소드 | 설명 | 응답 코드 |
|--|--|--|--|
| /api/columns| GET | 전체 칼럼 반환 | 200 |
| /api/columns/columnId | PUT | 칼럼 이름 수정 | 204 |
| /api/columns/columnId/cards| POST | 새로운 카드 생성 | 201 |
| /api/columns/columnId/cards/cardId | PUT | 카드 내용 수정 | 204 |
| /api/columns/columnId/cards/cardId | DELETE | 카드삭제 | 204 |
| /api/columns/columnId/cards/cardId/goalColumnId/index | PUT | 카드 위치 변경 | 204 |

# MockupAPI
- URL

3.34.20.204:8080

GET /api/columns HTTP1.1(전체 칼럼 반환)
```bash
{
    "message": "전체 목록 생성",
    "data": [
        {
            "id": 1,
            "previousId": null,
            "title": "column1",
            "cards": [
                {
                    "id": 1,
                    "previousId": null,
                    "note": "content1"
                },
                {
                    "id": 2,
                    "previousId": 1,
                    "note": "content1"
                }
            ]
        },
        {
            "id": 2,
            "previousId": 1,
            "title": "column2",
            "cards": [
                {
                    "id": 3,
                    "previousId": 2,
                    "note": "content1"
                }
            ]
        }
    ]
}
```

다른 API들은 응답코드만 반환

# Data Information

## User
|타입 | 속성 이름 | 설명 |
|--|--|--|
| Long | id | User PK |
| String | userId | User ID |
| String | password | 패스워드 |
| List&lt;Column&gt; | columns | 컬럼 리스트 |

## Column
|타입 | 속성 이름 | 설명 |
|--|--|--|
| Long | id | User FK |
| Long | priviousId | 이전 컬럼 ID |
| String | title| 컬럼 이름 |
| List&lt;Card&gt; | cards |카드 리스트 |

## Card
|타입 | 속성 이름 | 설명 |
|--|--|--|
| Long | id | Column_FK |
| Long | previousId | 이전 카드 ID |
| String | note | 카드 내용 |