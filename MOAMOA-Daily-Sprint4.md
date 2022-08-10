# 8월 8일

## 4차 스프린트 목표

레벨 4로 넘어가기 전에 이번 Sprint4 를 끝내는 시점에 실제 사용자들이 서비스 가능한 서비스를 만든다.
그렇게 해서 최종 데모데이 때 최종 서비스를 공개함과 동시에 우리 크루들이 레벨4 동안 했던 스터디 목록도 함께 보여줄 수 있도록 한다.

## 스프린트 4 해야 할 일 정리

<img width="848" alt="스크린샷 2022-08-08 13 30 08" src="https://user-images.githubusercontent.com/57028386/183339527-1d405152-6562-43f9-8949-1b320b3ca275.png">

우리가 지금 구현하면 사용자에게 가장 큰 가치를 제공할 것으로 생각되는 기능들
- 버그 수정 (QA)
- 상세 페이지 수정 기능
- 공지사항
- 자료실

## 사용자 스토리

![KakaoTalk_Photo_2022-08-08-14-12-31](https://user-images.githubusercontent.com/57028386/183343987-a4079e1a-cefb-40e5-b686-15615bedf1d5.jpeg)

---

# 8월 9일 (집중호우로 게더에서 모임)

## 어제 각자 한 일

- 디우 : 레벨3 글쓰기, 기존 OAuth 리마인드, RefreshToken 발급 완료
- 그린론
  - 주말 PR 피드백 반영(테스트 코드 최적화)
  - 내가 참여한 스터디 오류 PR 올리기 
- 베루스 : 주말 테스트 코드 정리 완료 (리뷰 필요)
- 짱구 : '링크 모음' 인수테스트 작성
- 태태, 병민
  - main.js 최적화 (16MB -> 538KB -> 400KB)
  - 에러 수정 (폰트 변경, 모집인원 무한대 처리, 더보기, 스터디 생성시 etc 수정)
    - etc(기타) 태그 추가 필요

## 오늘 할 일

- 디우 : AccessToken 만료시 RefreshToken 을 이용한 처리 구현
- 그린론, 베루스 : 공지사항 & 커뮤니티 구현, 오늘은 '커뮤니티' 먼저 구현 시작
- 짱구 : 링크 모음 CRUD 구현 진행
- 태태, 병민
  - 병민은 웹팩 이용해서 최적화 (빌드 최적화)
  - Refresh Token 구현
- Refresh Token 동작과정
  - accessToken이 만료되었다는 응답이 왔을 때 refreshToken과 함께 accessToken을 발급 요청한다
  - 새로운 accessToken을 발급받으면 accessToken을 클라이언트에 저장하고, 기존에 요청했던 리소스를 다시 fetch
  - refreshToken도 만료되었다는 응답이 오면 저장되어 있는 accessToken을 제거하고 로그아웃

---

# 8월 10일

## 어제 한 일 공유
- Refresh Token 마감인줄 알았는데, 좀 더 작업할게 있네...ㅠ
  - 실제로 테스트한 번 해보고 싶음
- 린론 베루스 : 커뮤니티 & 공지사항 생성 부분 진행하다가 검증 못한 부분 있음
- 짱구 : 스터디원을 위한 링크모음 C, U, D 구현 완료 (Soft DELETE로 삭제 구현하였음)
- 태태 : Refresh Token 로직 구현
  - [Refresh Token 쿠키](https://brorica.tistory.com/entry/localhost%EC%97%90%EC%84%9C-httpOnly-cookie-%EC%83%9D%EC%84%B1)
- 병민 : 최적화 진행 (빌드 속도 5배)

## 오늘 할 일 공유

- 짱구 : 스터디원을 위한 링크모음 R 구현
- 린론 베루스 : C 부분 완성, 나머지 RUD 구현 진행
- 디우 : Refresh Token 마무리 하기, 시간 되면 Flyway 적용하기
- 병민 : 공지사항 UI 구현 시작
- 태태 : Refresh Token 마무리 및 배포 확인, 짱구와 API 수정 얘기 할 예정