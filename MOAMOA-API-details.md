# [모아모아 API 명세서](https://api.dev.moamoa.space/docs/index.html)


## 참여한 스터디 목록 조회

**HTTP request**

```js
GET /api/my/studies HTTP/1.1 `<- 수정 필요`
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 201 Created
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Location: /api/studies/{study-id}
Content-Type: application/json
Content-Length: 47

{
  "studies" : [ 
     {
       "id": 1,
       "title": "Java 스터디",
       "studyStatus" : "IN_PROGRESS",
       "currentMemberCount": 3,
       "maxMemberCount" : 10, 
       "startDate": "2022-07-26",
       "endDate": "2022-08-26",
       "owner": {
         "id" : 2,
         "username" : "jaejae-yoo",
         "imageUrl" : "images/123",
         "profileUrl" : "https://github.com/user/jaejae-yoo"
       },
       "tags": [
          {
           "id": 5,
           "name": "Java",
          }
       ]
       ...
     }
     ...
   ]
}
```

---

## 커뮤니티

### 생성

**HTTP request**

```js
POST /api/studies/{study-id}/community/articles
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX


{
  "title" : "커뮤니티 글 제목",
  "content" : "커뮤니티 글 내용"
}

```

**HTTP response**

```js
HTTP/1.1 201 Created
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Location: /api/studies/{study-id}/community/articles/{article-id}
Content-Type: application/json
Content-Length: 47
Access-Control-Allow-Headers: Location
```

### 단건 조회

**HTTP request**

```js
GET /api/studies/{study-id}/community/articles/{article-id}
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "id" : 1,
  "author" : {
    "id" : 2,
    "username" : "jaejae-yoo",
    "imageUrl" : "images/123",
    "profileUrl" : "https://github.com/user/jaejae-yoo"
  },
  "title" : "커뮤니티 글 제목",
  "content" : "커뮤니티 글 내용",
  "createdDate" : 2022-08-09,
  "lastModifiedDate" : 2022-08-09
}
```

### 목록 조회

**HTTP request**

```js
GET /api/studies/{study-id}/community/articles?page=0&size=5
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "articles" : [{
    "id" : 1,
    "author" : {
      "id" : 2,
      "username" : "jaejae-yoo",
      "imageUrl" : "images/123",
      "profileUrl" : "https://github.com/user/jaejae-yoo"
    },
    "title" : "커뮤니티 글 제목",
    "createdDate" : 2022-08-09,
    "lastModifiedDate" : 2022-08-09,
  }
  ...
  ],
  "currentPage" : 0,
  "lastPage" : 5,
  "totalCount" : 100
}
```

### 수정

**HTTP request**

```js
PUT /api/studies/{study-id}/community/articles/{article-id}
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX

{
  "title" : "커뮤니티 글 제목",
  "content" : "커뮤니티 글 내용"
}
```

**HTTP response**

```js
HTTP/1.1 204 No content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
```

### 삭제

**HTTP request**

```js
DELETE /api/studies/{study-id}/community/articles/{article-id}
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 204 No content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
```

---

## 공지사항

### 생성

**HTTP request**

```js
POST /api/studies/{study-id}/notice/articles
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX


{
  "title" : "공지사항 글 제목",
  "content" : "공지사항 글 내용"
}

```

**HTTP response**

```js
HTTP/1.1 201 Created
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Location: /api/studies/{study-id}/notice/articles/{article-id}
Content-Type: application/json
Content-Length: 47
Access-Control-Allow-Headers: Location
```

### 단건 조회

**HTTP request**

```js
GET /api/studies/{study-id}/notice/articles/{article-id}
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "id" : 1,
  "author" : {
    "id" : 2,
    "username" : "jaejae-yoo",
    "imageUrl" : "images/123",
    "profileUrl" : "https://github.com/user/jaejae-yoo"
  },
  "title" : "공지사항 글 제목",
  "content" : "공지사항 글 내용",
  "createdDate" : 2022-08-09,
  "lastModifiedDate" : 2022-08-09
}
```

### 목록 조회

**HTTP request**

```js
GET /api/studies/{study-id}/notice/articles?page=0&size=5
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "articles" : [{
    "id" : 1,
    "author" : {
      "id" : 2,
      "username" : "jaejae-yoo",
      "imageUrl" : "images/123",
      "profileUrl" : "https://github.com/user/jaejae-yoo"
    },
    "title" : "커뮤니티 글 제목",
    "createdDate" : 2022-08-09,
    "lastModifiedDate" : 2022-08-09,
  }
  ...
  ],
  "currentPage" : 0,
  "lastPage" : 5,
  "totalCount" : 100
}
```

### 수정

**HTTP request**

```js
PUT /api/studies/{study-id}/notice/articles/{article-id}
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX

{
  "title" : "공지사항 글 제목",
  "content" : "공지사항 글 내용"
}
```

**HTTP response**

```js
HTTP/1.1 204 No content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
```

### 삭제

**HTTP request**

```js
DELETE /api/studies/{study-id}/notice/articles/{article-id}
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 204 No content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
```

---

## 링크 모음

### 생성

**HTTP request**

```js
POST /api/studies/{study-id}/reference-room/links
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX


{
  "linkUrl" : "링크 URL",
  "description" : "간단한 설명"
}

```

**HTTP response**

```js
HTTP/1.1 201 Created
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Location: /api/studies/{study-id}/reference-room/links/{link-id}
Content-Type: application/json
Content-Length: 47
Access-Control-Allow-Headers: Location
```

### 목록 조회

**HTTP request**

```js
GET /api/studies/{study-id}/reference-room/links?page=0&size=5
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "links" : [{
    "id" : 1,
    "author" : {
      "id" : 2,
      "username" : "jaejae-yoo",
      "imageUrl" : "images/123",
      "profileUrl" : "https://github.com/user/jaejae-yoo"
    },
    "linkUrl" : "링크 URL",
    "description" : "간단한 설명",
    "createdDate" : 2022-08-09,
    "lastModifiedDate" : 2022-08-09,
  }
  ...
  ],
  "hasNext" : true
}
```

### 수정

**HTTP request**

```js
PUT /api/studies/{study-id}/reference-room/links/{link-id}
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX

{
  "linkUrl" : "링크 URL",
  "description" : "간단한 설명"
}
```

**HTTP response**

```js
HTTP/1.1 204 No content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
```

### 삭제

**HTTP request**

```js
DELETE /api/studies/{study-id}/reference-room/links/{link-id}
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 204 No content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
```
