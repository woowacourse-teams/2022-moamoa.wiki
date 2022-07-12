## Github Actions

- Job은 병렬로
- Job 안에 step이 있고, step은 순서대로 실행

## Github Actions으로 하고 있는 것은??

- PR을 Merge하기 전에 프로젝트를 build
- "./gradlew test" 수행
- Github Actions를 Slack과 연동하여 알림