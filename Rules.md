# 작업 환경
- 프론트 : VS Code
- 백 : IntelliJ
# 기술 스택
- 프론트 : HTML, CSS, JavaScript
- 백 : JAVA, Spring, JPA
# Commit Rules
## 브랜치 구성
- 추가 브랜치 없이 `main`에서만 작업
## 양식
```
type: 커밋 내용 [(#이슈 번호)] // 제목

body
```

## type
- feat : 새로운 기능
- fix : 버그 수정
- docs : 문서 수정
- style : 포맷팅, 세미콜론 누락 등 코드 변경이 없는 경우
- refactor : production 코드 리팩토링
- test : 테스트 추가, 테스트 리팩토링 등 production 코드 변경 x
- chore : updating build tasks, 패키지 매니저 configs 등 production 코드 변경 x

## body
- 커밋이 추가적인 설명이나 내용이 필요한 경우에만 작성한다.