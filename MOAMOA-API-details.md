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
      "recruitmentStatus": "RECRUITMENT_START", // RECRUITMENT_START, RECRUITMENT_END
      "tags": [
        {
          "id": 2,
          "name": "4기"
        }
      ]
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
      "recruitmentStatus": "RECRUITMENT_START", // RECRUITMENT_START, RECRUITMENT_END
      "tags": [
        {
          "id": 2,
          "name": "4기"
        }
      ]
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
GET /api/studies/search?title=java&page=0&size=10&generation=2&area=3&subject=1 HTTP/1.1 // 4기, BE, Java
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
      "recruitmentStatus": "RECRUITMENT_START", // RECRUITMENT_START, RECRUITMENT_END
      "tags": [
        {
          "id": 2,
          "name": "4기"
        }
      ]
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
GET /api/tags?name=ja&category=1 HTTP/1.1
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
  "tags": [
    {
      "id": 1,
      "name": "JS",
      "description": "자바스크립트",
      "category" : {
        "id": 3,
        "name": "subject"
      }
    },
    {
      "id": 2,
      "name": "Java",
      "description": "자바",
      "category" : {
        "id": 3,
        "name": "subject"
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
    "id": 1,
    "title": "Java 스터디",
    "excerpt": "자바를 공부하는 스터디입니다",
    "thumbnail": "image url",
    "recruitStatus": "OPEN",
    "description": "스터디 상세 설명입니다",
    "currentMemberCount": 3, // 현재 스터디 인원수
    "maxMemberCount": 10, // 수용 가능한 인원수
    "createdDate" : "2022-07-12",
    "enrollmentEndDate": "2022-07-12",
    "startDate": "2022-07-12",
    "endDate": "2022-07-12",
    "owner": {
      "id" : 2,
      "username" : "jaejae-yoo",
      "imageUrl" : "images/123",
      "profileUrl" : "https://github.com/user/jaejae-yoo"
     },
    "members": [
      {
        "id": 20, 
        "username": "tco0427",
        "imageUrl": "https://image,
        "profileUrl": "github.com"
      }
    ],
    "tags": [
      {
        "id": 1,
        "name": "spring",
      },
      {
        "id": 2,
        "name": "java",
      }
    ]
}
```

---

## 스터디 후기

### 후기 작성
**HTTP request**

```js
POST /api/studies/{study-id}/reviews HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX

{
  "content": "작성할 후기 내용입니다."
}
```

**HTTP response**

```js
HTTP/1.1 201 Created
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Location: /api/studies/{study-id}/reviews/{review-id}
Content-Type: application/json
Content-Length: 47
```

### 전체 조회
**HTTP request**

```js
GET /api/studies/{study-id}/reviews HTTP/1.1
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
        "id": 20, //github_id 
        "username": "tco0427",
        "imageUrl": "https://34.435.136.13:8081/images/profile/132",
        "profileUrl": "https://github.com/user/1324"
      },
      "createdDate": "2022-07-04",
      "lastModifiedDate": "",
      "content": "짱구론이 운영하는 java스터디 너무 유익했습니다. 감사합니다~~"
    },
  ],
  "totalCount": 20,
}
```

### 일정 개수만 조회
**HTTP request**

```js
GET /api/studies/{study-id}/reviews?size=6 HTTP/1.1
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
        "id": 20, //github_id 
        "username": "tco0427",
        "imageUrl": "https://34.435.136.13:8081/images/profile/132",
        "profileUrl": "https://github.com/user/1324"
      },
      "createdDate": "2022-07-04",
      "lastModifiedDate": "",
      "content": "짱구론이 운영하는 java스터디 너무 유익했습니다. 감사합니다~~"
    },
    ...6개
  ],
  "totalCount": 20, // 이거는 전체 review의 개수입니다
}
```

## 로그인
**HTTP request**
```
POST /api/login/token?code=Athorization-code HTTP/1.1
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
  token : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
}
```

---

## 스터디 생성

**HTTP request**

```js
POST /api/studies HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX

{
  "title": "Java 스터디",
  "excerpt": "자바를 공부하는 스터디입니다",
  "thumbnail": "image url",
  "description": "스터디 상세 설명입니다",
  "maxMemberCount": 10, // 수용 가능한 인원수 // nullable
  "enrollmentEndDate": "2022-07-12", // nullable
  "startDate": "2022-07-12",
  "endDate": "2022-07-12",  // nullable
  "tagIds": [1, 2, 3] // []
}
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
```

---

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

## 스터디 참여

**HTTP request**

```js
POST /api/studies/{study-id} HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 200 Ok
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
```

---

## 스터디에서 나의 Role을 확인

**HTTP request**

```js
GET /api/members/me/role?study-id={studyId} HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 200 Ok
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
{
  role: 'MEMBER' // 'MEMBER' or 'OWNER' or 'NON_MEMBER'
}
```

---

## 로그인한 사용자 정보 조회

**HTTP request**

```js
GET /api/members/me HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 35
Host: localhost:8080
Authorization: Bearer XXXXXXXX
```

**HTTP response**

```js
HTTP/1.1 200 Ok
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Content-Length: 47
{
  "id": 20, 
  "username": "tco0427",
  "imageUrl": "https://image",
  "profileUrl": "github.com"
}
```