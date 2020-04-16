## GET /api/columns (전체 칼럼과 히스토리 반환)

### RESPONSE
- 성공 응답코드 200

```java

```

## POST /api/columns/{columnId}/cards (새로운 카드 생성)

- NULL 값일 경우 해당 항목 NULL 반환

### REQUEST
```java
{
	"card" :
		{
			"note" : "테스트입니다",
			"title" : "제목",
			"author" : "iOS"
		},
	"history" :
		{
			"contents" : "히스토리 내용"
		}
}
```

### RESPONSE

- 성공 응답코드 201

```java
{
	"id" : 1,
	"logCreatedTime" : "2020-04-16T17:24:45.58"
}
```

## PUT /api/columns/{columnId}/cards/{cardId} (카드 수정)

- NULL 값이면 수정 안함

### REQUEST
```java
{
	"Id" : 1,
	"title" : "제목",
	"note" : "테스트입니다"
}
```

### RESPONSE
- 성공 응답코드 204
```java
{
	"logCreatedTime" : "2020-04-16T17:24:45.58"
}
```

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
- 성공 응답코드 204
```java
{
	"logCreatedTime" : "2020-04-16T17:24:45.58"
}
```

## DELETE /api/columns/{columnId}/cards/{cardId} (카드 삭제)
### REQUEST
```java
{
	"Id" : 1
}

```

### RESPONSE
- 성공 응답코드 204
```java
{
	"logCreatedTime" : "2020-04-16T17:24:45.58"
}
```

## GET /api/histories (전체 히스토리 반환)

### RESPONSE
```java

```
