## GET /api/columns (전체 칼럼과 히스토리 반환)

### RESPONSE
- 성공 응답코드 200

```java
{
    "columns": [
        {
            "id": 1,
            "title": "TODO",
            "cards": [
                {
                    "id": 1,
                    "author": "iOS",
                    "title": "제목1",
                    "note": "2번 내용"
                }
            ]
        },
        {
            "id": 2,
            "title": "DOING",
            "cards": [
                {
                    "id": 4,
                    "author": "iOS",
                    "title": "제목4",
                    "note": "4번 내용"
                }
            ]
        }
    ],
    "history": [
        {
            "id": 6,
            "userAction": "added",
            "contents": "히스토리 내용6",
            "suffix": "to 다했어",
            "historyCreatedTime": "2020-04-17T12:55:56.167"
        },
        {
            "id": 7,
            "userAction": "added",
            "contents": "카드 생성",
            "suffix": "to 하는 중",
            "historyCreatedTime": "2020-04-17T12:55:56.167"
        },
    ]
}
```

## POST /api/columns/{columnId}/cards (새로운 카드 생성)

- NULL 값일 경우 해당 항목 NULL 반환

### REQUEST
```java
{
	"card" :
		{
			"author" : "iOS",
			"title" : "제목",
			"note" : "테스트입니다"
			
		},
	"history" :
		{
            "userAction": "added",
            "contents": "카드 생성",
            "suffix": "to 하는 중"
		}
}
```

### RESPONSE

- 성공 응답코드 201

```java
{
	"id" : 11,
	"historyCreatedTime" : "2020-04-16T17:24:45.58"
}
```

## PUT /api/columns/{columnId}/cards (카드 수정)

- NULL 값이면 수정 안함

### REQUEST
```java
{
	"card" :
		{
			"id" : 9,
			"title" : "제목",
			"note" : "변경"
			
		},
	"history" :
		{
            "userAction": "updated",
            "contents": "카드 변경",
            "suffix": "to 하는 중"
		}
}
```

### RESPONSE
- 성공 응답코드 200
```java
{
	"historyCreatedTime" : "2020-04-16T17:24:45.58"
}
```

## PUT /api/columns/{columnId}/cards/move (카드 위치 변경)

### REQUEST
```java
{
	"location" : 
		{
			"cardId" :9,
			"columnId" : 2,
			"afterMoveCardIndex" : 0
		},
	"history" :
		{
            "userAction": "moved",
            "contents": "카드 이동",
            "suffix": "from 할 일 to 하는 중"
		}
}
```

### RESPONSE
- 성공 응답코드 200
```java
{
	"historyCreatedTime" : "2020-04-16T17:24:45.58"
}
```

## DELETE /api/columns/{columnId}/cards (카드 삭제)
### REQUEST
```java
{
	"card" :
		{
			"id" : 9
		},
	"history" :
		{
            "userAction": "deleted",
            "contents": "카드 삭제",
            "suffix": "to 하는 중"
		}
}
```

### RESPONSE
- 성공 응답코드 200
```java
{
	"historyCreatedTime" : "2020-04-16T17:24:45.58"
}
```

## GET /api/histories (전체 히스토리 반환)

### RESPONSE
```java
[
    {
        "id": 7,
        "userAction": "added",
        "contents": "카드 생성",
        "suffix": "to 하는 중",
        "historyCreatedTime": "2020-04-17T12:55:59.767"
    },
    {
        "id": 8,
        "userAction": null,
        "contents": "updated ${this.state.contents}",
        "suffix": null,
        "historyCreatedTime": "2020-04-17T12:55:59.768"
    }
]
```
