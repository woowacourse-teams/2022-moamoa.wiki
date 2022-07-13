## Commit Convention

### Git Commit Convention
- [angular commit convention](https://www.conventionalcommits.org/en/v1.0.0-beta.4/)을 따른다
- [type]: [commit message]
  - ex) feat: login기능 구현
  - type종류: `['build', 'chore', 'ci', 'docs', 'feat', 'fix', 'perf', 'refactor', 'revert', 'style', 'test']`

### PR Squash Merge Commit Convention
-`feat[FE]: 로그인 기능을 추가했다 (#pr-number)`

## Branch Name Convention
- `<type>/<issue-number>-<summary>`
  - feat/6-new-calandar

## Title Convention
### PR Title
- [<FE|BE|설정|문서>] issue<issue-number>: <issue에 적었던 작업 예정 내용>
  - [FE] issue42: 로그인 기능 추가

### Issue Title
- [<FE|BE|설정|문서>] <작업 예정 내용>
  - [FE] 로그인 기능 추가
