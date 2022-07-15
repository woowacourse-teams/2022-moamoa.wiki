## 스터디 목록 조회

**HTTP request**

```js
GET /api/studies?page=0&size=10 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "studies": [
    {
      "id": 1,
      "title": "JAVA 스터디",
      "excerpt": "자바를 공부하는 스터디입니다 :D",
      "thumbnail": "image url",
      "status": "open", // open, close
    }, 
    ...
  ],
  "hasNext": true
}
```

---

## 스터디 제목 검색

**HTTP request**

```js
GET /api/studies/search?title=java&page=0&size=10 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "studies": [
    {
      "id": 1,
      "title": "JAVA 스터디",
      "excerpt": "자바를 공부하는 스터디입니다 :D",
      "thumbnail": "image url",
      "status": "open", // open, close
    }, 
    ...
  ],
  "hasNext": true
}
```

---

## 스터디 제목 검색 (필터링)

**HTTP request**

```js
GET /api/studies/search?title=java&page=0&size=10&generation=4&tag=java HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "studies": [
    {
      "id": 1,
      "title": "JAVA 스터디",
      "excerpt": "자바를 공부하는 스터디입니다 :D",
      "thumbnail": "image url",
      "status": "open", // open, close
    }, 
    ...
  ],
  "hasNext": true
}
```

---

## 필터 목록 조회 & 검색

**HTTP request**

```js
GET /api/filters?name=ja&category=1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "filters": [
    {
      "id": 1,
      "name": "java",
      "category" : {
        "id": 1,
        "name": "tag"
      }
    },
    {
      "id": 2,
      "name": "javascript",
      "category" : {
        "id": 1,
        "name": "tag"
      }
    },
    ...
  ]
}
```

---

## 스터디 세부 페이지

**HTTP request**

```js
GET /api/studies/{study-id} HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
```

**HTTP response**

```js
HTTP/1.1 200 OK
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47

{
  "study": {
    "id": 1,
    "title": "Java 스터디",
    "excerpt": "자바를 공부하는 스터디입니다",
    "thumbnail": "image url",
    "status": "open",
    "description": "스터디 상세 설명입니다",
    "current_member_count": 3, // 현재 스터디 인원수
    "max_member_count": 10, // 수용 가능한 인원수
    "deadline": "2022-07-12",
    "start_date": "2022-07-12",
    "end_date": "2022-07-12",
    "owner": "jaejae-yoo",
    "members": [
      {
        "id": 1,
        "github_id": 20, 
        "username": "tco0427",
        "profile_image": "https://34.435.136.13:8081/images/profile/132",
        "profile_url": "https://github.com/user/1324"
      }
    ],
    "tags": [
      {
        "id": 1,
        "tagName": "spring",
      },
      {
        "id": 2,
        "tagName": "java",
      }
    ]
  }
}
```

---

## 스터디 후기

**HTTP request**

```js
GET /api/studies/{study-id}/review HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
```

**HTTP response**

```js
{
  "reviews": [
    {
      "id": 1,
      "member": {
        "id": 1,
        "github_id": 20, 
        "username": "tco0427",
        "profile_image": "https://34.435.136.13:8081/images/profile/132",
        "profile_url": "https://github.com/user/1324"
      },
      "created_at": "2022-07-04",
      "updated_at": "",
      "content": "짱구론이 운영하는 java스터디 너무 유익했습니다. 감사합니다~~"
    },
  ]
}
```


