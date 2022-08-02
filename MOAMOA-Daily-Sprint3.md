# 7월 25일

## 스프린트2 정리

### 완료한 요구사항

- 리뷰(후기) 조회 (페이징 X)
- 태그 조회
- 스터디 필터링
- 스터디 디테일 페이지
- 로그인
- 스터디 개설

### 인프라

- CI/CD (파이썬)
- EC2 배포
- 프론트도 자동 배포 되게 세팅한 상태

## 오늘 진행할 사항

- 스프린트 3-1에 할 스토리 결정하고, 포인트 산출
  ![KakaoTalk_Photo_2022-07-25-15-12-27](https://user-images.githubusercontent.com/57028386/180710130-6e6c6928-2684-434d-8c41-261e7bea839e.jpeg)
- 백엔드: 주말동안 리팩토링 한 거 코드 리뷰 및 간단한 토론
- 프론트 자동 배포 시도

## 기타

- 피피티를 역할분담해서 담당하면 좋을 것 같다. 👉 **1주차 금요일마다 어떻게 할지 정하자.**
- Jenkins

---

# 7월 26일

## 어제 한 일

- 전체
  - 스프린트 3-1 에 할 사용자 스토리 정리 및 스토리 포인트 산출
    ![KakaoTalk_Photo_2022-07-26-08-11-37](https://user-images.githubusercontent.com/57028386/180889901-57580001-b81f-4c98-ac6d-da329557d20e.jpeg)


- 백엔드
  - 코드리뷰
    - [[BE] issue114: 전반적인 리팩토링](https://github.com/woowacourse-teams/2022-moamoa/pull/112)
    - [[BE] issue50: 로그인 기능 리팩터링](https://github.com/woowacourse-teams/2022-moamoa/pull/115)
    - [[BE] issue113: 스터디 필터를 통한 조회 리팩토링](https://github.com/woowacourse-teams/2022-moamoa/pull/121)

- 프론트
  - `스터디룸` 에 대한 회의 진행
    - [Figma](https://www.figma.com/file/RfB7i6n7bkIPkGqENAFJrQ/moamoa?node-id=0%3A1)
  - 코드리뷰
    - [[FE] issue94: 스터디 개설 페이지 구현](https://github.com/woowacourse-teams/2022-moamoa/pull/117)
  - 자동 배포 (Github Actions & Node Express Server의 Bash script 붙여서)

## 오늘 할 일

- 프론트 사용자 스토리 담당자 지정
  - 백엔드랑 API 명세 결정
- [Spring Scheduler](https://github.com/woowacourse-teams/2022-moamoa/discussions/123)
  - 특정 시간과 연관있는 테스트를 어떻게 할까?
  - `@Scheduled` 와 같이 프레임워크가 제공하는 기능은 믿고 가야하지 않을까?

## 기타

- 참여한 스터디 목록 조회
  - `스터디 모집 상태`를 **RECRUITMENT_START, RECRUITMENT_END**
  - `스터디 진행 상태`를 **PREPARE, IN_PROGRESS, DONE** 세 가지의 상태로 가지고 간다.
    - `PREPARING` : 스터디 모집 종료 이후 진행 이전까지의 상태
    - `IN_PROGRESS` : 스터디 진행 상태
    - `DONE` : 스터디 종료 상태
  - 프론트에서 `RECRUITMENT_END`인 경우, 스터디 홈 화면에서 **모집 완료**로 보여 주어야 한다. 
  - **스터디 시작 전 / 활동 중 / 종료**인 경우를 리스트로 각각 나눠서 응답을 주는 것이 좋을지 ? 
    - 지금은 전체로 조회
    - 나중에 페이징 처리가 추가된다면 각 상태별로 API 호출

---

# 7월 27일

## 어제 한 일
- 내가 참여한 스터디 조회 인수 테스트, 컨트롤러 테스트
  - DTO와 service, dao 관련 고민이 있어서 해결 후 오늘 안에 요청
- recruit_status 리팩터링 완료
- 후기작성 기능 구현은 했는데 인수테스트시 jwt 오류 해결 필요
- 후기조회 기능 구현(원하는 개수 만큼 가져오기)
- PR Reivew 수정 -> Merge -> 배포 예정
- sudo를 붙였을때 메모리 문제 원인 파악
- 전반적인 기능 및 UI 버그 해결

## 오늘 할 일
- 스터디 목록 검색시 태그를 추가로 불러온다
- 스터디 생성시 유효성 검사가 안되는 오류 해결
- 토큰 만료 되었을때 자동 로그아웃 기능 구현
- 내 스터디 목록 조회 페이지 UI 구현

## 내일 할일
- [중요] 19:10 ~ 21:30 탑건 메버릭

## 기타
- 모집 마감 D-Day 보여주는건 어떨까? -> 한번 구현 해보자.
- 서버에서 response하는 json의 빈문자열을 null로 변환
- 스프링의 스케쥴링(crontab)이 잘 작동하는지 어떻게 테스트 해야할까

---

# 7월 28일

## 어제 한 일

- BE : 내가 참여한 스터디 조회 기능 완료
- BE : 스터디 참여 기능 구현 완료 (인수테스트)
- BE : 후기 작성하기 기능 구현 완료
- BE : 이슈 해결
- `@Scheduled(cron = "0 0 00 ** ?")` 어떻게 테스트할지 공부(베루스)

- FE : 스터디 개설 페이지 개선
- FE : [스터디 제목 검색 유효성 검사](https://github.com/woowacourse-teams/2022-moamoa/discussions/143)
- FE : [스터디 생성시 입력값에 대한 유효성 검사](https://github.com/woowacourse-teams/2022-moamoa/discussions/142)

- participant(study_member 테이블) 에 owner(스터디장)은 포함 X
  - API 변경 X
  - 기존 요구사항 그대로
  - Front에서 API 응답으로 주는 owner 를 이용해 스터디장을 보여주기

## 오늘 할 일

- 백엔드
  - 코드 리뷰, 충돌 해결 및 `devleop` 브랜치에 Merge

- 프론트
  - 내가 참여한 스터디 목록 페이지 UI 구현

  <img width="726" alt="스크린샷 2022-07-28 11 05 42" src="https://user-images.githubusercontent.com/57028386/181404518-5b78fc7b-8f01-4371-89c0-0123ade00dd8.png">

- 영화감상
  - [중요] 19:10 ~ 21:30 굉장히 기대가 되어버리는 `탑건`

---

# 7월 29일

## 어제 한 일

- 백엔드 코드 리뷰 완료
  - 코드리뷰에서 나온 사항들 반영한 이후 Merge 할 예정 (3명 Approve)
- 프론트
  - 참여한 스터디 조회 목록 UI 완료
  - API 나오면 실제 서버와 연동 (QA)

## 오늘 할 일

- 그린론 : startDate 만 고치면 피드백 다 반영된 것임
- 짱구 : 팀원들 피드백 봐주기, `스터디 목록 검색시 태그도 같이 보여준다`
- 베루스 : 피드백 반영, 스케쥴링 공유
- 디우 : 팀원들 Approve 되면 충돌 해결해서 Merge, HTTPS 학습 or 로깅 학습
- 프론트(병민, 태태) : 스터디 참여 기능 & 스터디 후기 작성 2가지 작업 진행

## 기타

- 백엔드 코드리뷰
  - 리뷰(회의실에서 자신이 짠 코드 말하기) 전에 서로의 코드를 다 보고 오기
    - 의문사항이나 피드백 주고 싶은 내용 코멘트 달기
  - 안건이 있거나 토론하고 싶은 내용이 있는 경우에 한해서 서로 리뷰(회의실에서 자신이 짠 코드 말하면서 안건 이야기) 
- 병민 : 어제 영화 너무 재밌었다.

---

# 8월 1일

## 이번주 해야 할 일 (백엔드)

- HTTPS
- 로깅
- Spring REST Docs

## 이번주 해야 할 일 (프론트)

- 테스트 코드 작성

## 오늘 할 일

- 스토리 포인트 정산 (저번 주)
- 이번 주에 진행할 사용자 스토리 선정 (1 ~ 2개)
  - 역할 분담
- 백엔드 코드리뷰

---

# 8월 2일

## 어제 진행한 사항

- 백엔드 코드 리뷰
- 스케쥴러 관련 교육 by 루스루스 베루스
- 커스텀 커서 (우주선)
- 리뷰 페이지 (기능완성)
  - 리팩토링 필요

## 오늘 할 일
- HTTPS (디우)
- REST Docs (짱구)
- 로깅 (그린론 & 베루스)
  - 자료 찾고 적용
- 리뷰 페이지 코드리뷰 
- 머지하고 나서 QA 해야할 것 해보기
  - 내가 참여한 스터디 후기 작성
  - 스터디 참여 기능
  - 스터디 모집기간이 지난 경우 모집 자동 종료
- Front HTTPS