# TODO-4 API
| URL | 메소드 | 설명 | 응답 코드 |
|--|--|--|--|
| /api/columns| GET | 전체 칼럼과 히스토리 반환 | 200 |
| /api/columns| POST | 새로운 칼럼 생성 | 201 |
| /api/columns/{columnsId} | PUT | 칼럼 이름 수정 | 204 |
| /api/columns/{columnsId}| DELETE | 칼럼 삭제 | 204 |
| /api/columns/{columnId}/cards| POST | 새로운 카드 생성 | 201 |
| /api/columns/{columnId}/cards/{cardId} | PUT | 카드 수정 | 204 |
| /api/columns/{columnId}/cards/{cardId}/move | PUT | 카드 위치 변경 | 204 |
| /api/columns/{columnId}/cards/{cardId} | DELETE | 카드삭제 | 204 |
| /api/histories| GET | 전체 히스토리 반환 | 200 |

# MockupAPI
- URL

## GET /api/columns HTTP1.1(전체 칼럼과 히스토리 반환)

### RESPONSE
```java

```

## POST /api/columns/{columnId}/cards HTTP1.1 (새로운 카드 생성)

### REQUEST
```java

```

### RESPONSE
```java

```

## PUT /api/columns/{columnId}/cards/{cardId} HTTP1.1 (카드 내용 수정)
### REQUEST
```java

```

### RESPONSE
```java

```

## PUT /api/columns/{columnId}/cards/{cardId}/move HTTP1.1 (카드 위치 변경)
### REQUEST
```java

```

### RESPONSE
```java

```

## DELETE /api/columns/{columnId}/cards/{cardId} HTTP1.1 (카드 삭제)
### REQUEST
```java

```

### RESPONSE
```java

```

## GET /api/histories HTTP1.1 (전체 히스토리 반환)

### RESPONSE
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
| List&lt;Card&gt; | cards |카드 리스트 |

## Card
|타입 | 속성 이름 | 설명 |
|--|--|--|
| Long | id | Column_FK |
| Long | previousId | 이전 카드 ID |
| String | note | 카드 내용 |