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

## MockupAPI URL
- URL

## Data Information
[Data Information](https://github.com/codesquad-member-2020/todo-4/wiki/Data-Information)

# MockupAPI 

## GET /api/columns (전체 칼럼과 히스토리 반환)

### RESPONSE
```java

```

## POST /api/columns/{columnId}/cards (새로운 카드 생성)

NULL 값일 경우 해당 항목 NULL 반환

### REQUEST
```java
{
	"card" : 
		{
			"author" : "iOS",
			"title" : "제목",
			"note" : "테스트입니다",
		},
	"history" : "히스토리 내용"
}
```

### RESPONSE
```java
{
	"id" : 1,
	"logCreatedTime" : "2020-04-16T17:24:45.58"
}
```

## PUT /api/columns/{columnId}/cards/{cardId} (카드 내용 수정)

NULL 값이면 수정 안함

### REQUEST
```java
{
	"Id" : 1,
	"title" : "제목",
	"note" : "테스트입니다"
}
```

### RESPONSE
상태값만 반환

## PUT /api/columns/{columnId}/cards/{cardId}/move (카드 위치 변경)

### REQUEST
```java
{
	"id" : 1 (카드 Id)
	"columnsIndex" : 3,
	"afterMoveCardIndex" : 0
}
```

### RESPONSE
상태값만 반환

## DELETE /api/columns/{columnId}/cards/{cardId} (카드 삭제)
### REQUEST
```java
{
	"Id" : 1
}

```

### RESPONSE
상태값만 반환

## GET /api/histories (전체 히스토리 반환)

### RESPONSE
```java

```
