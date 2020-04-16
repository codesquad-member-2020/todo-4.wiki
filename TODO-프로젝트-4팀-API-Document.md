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
