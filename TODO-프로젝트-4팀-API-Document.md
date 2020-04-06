# TODO-4 API
| URL | 메소드 | 설명 |
|--|--|--|
| /api/tables | GET | 전체 테이블 반환 |
| /api/tables | UPDATE | 테이블 이름 수정 |
| /api/tables/oldTableName/oldIndex/newTableName/newIndex | POST | 아이템 위치 변경 |
| /api/tables/item | POST | 새로운 아이템 생성 |
| /api/tables/item | UPDATE | 아이템 내용 수정 |
| /api/tables/item | DELETE | 아이템 삭제 |

# MockupAPI
GET /api/tables HTTP1.1
```java
```

UPDATE/api/tables HTTP1.1
```java
```
POST /api/tables/oleTableName/oldIndex/newTableName/newIndex HTTP1.1
```java
```

POST /api/tables/item HTTP1.1
```java
```

UPDATE /api/tables/item HTTP1.1
```java
```

DELETE /api/tables/item HTTP1.1
```java
```

# Data Information

## User
|타입 | 속성 이름 | 설명 |
|--|--|--|
| Long | id | User PK |
| String | userId | User ID |
| String | password | 패스워드 |
| List&lt; Table&gt; | tables | 테이블 리스트 |

## BaseTodo
|타입 | 속성 이름 | 설명 |
|--|--|--|
| String | text | 테이블 또는 아이템이 가질 값 |
| LocalDateTime | createdAt | 생성 시각 |
| LocalDateTime | modifiedAt| 수정 시각 |
| boolean | isDeleted | 테이블 또는 아이템의 상태값 |

## Table(BaseTodo 상속)
|타입 | 속성 이름 | 설명 |
|--|--|--|
| Long | id | Table_FK |
| List&lt; Item&gt; | items | 아이템 리스트 |

## Item(BaseTodo 상속)
|타입 | 속성 이름 | 설명 |
|--|--|--|
| Long | id | Table_FK |