# TODO-4 API
| URL | 메소드 | 설명 |
|--|--|--|
| /api/columns| GET | 전체 칼럼 반환 |
| /api/columns/columnId | PUT | 칼럼 이름 수정 |
| /api/columns/columnId/cards| POST | 새로운 카드 생성 |
| /api/columns/columnId/cards/cardId | PUT | 카드 내용 수정 |
| /api/columns/columnId/cards/cardId | DELETE | 카드삭제 |
| /api/columns/columnId/cards/cardId/goalColumnId/index | PUT | 카드 위치 변경 |



# MockupAPI

GET /api/columns HTTP1.1(전체 칼럼 반환)
```java
```

PUT /api/columns/columnId HTTP1.1(칼럼 이름 수정)
```java
```

POST /api/columns/columnId/cards HTTP1.1(새로운 카드 생성)
```java
```

PUT /api/columns/columnId/cards/cardId HTTP1.1(카드 내용 수정)
```java
```

DELETE /api/columns/columnId/cards/cardId HTTP1.1(카드삭제)
```java
```

PUT /api/columns/columnId/cards/cardId/goalColumnId/index HTTP1.1(카드 위치 변경)
```java
```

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
| LocalDateTime | createdAt | 생성 시각 |
| LocalDateTime | modifiedAt| 수정 시각 |
| List&lt;Card&gt; | cards |카드 리스트 |
| boolean | isDeleted | 테이블 또는 아이템의 상태값 |

## Card
|타입 | 속성 이름 | 설명 |
|--|--|--|
| Long | id | Column_FK |
| Long | previousId | 이전 카드 ID |
| String | note | 카드 내용 |