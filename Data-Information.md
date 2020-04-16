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