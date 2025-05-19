# 🦖 Gitmoji & Commit Message Guide

Emoji | Type | Description | Example Commit Message
-- | -- | -- | --
🎉 | init | 초기 프로젝트 설정 | 🎉init: Initialize project
✨ | feat | 새로운 기능 추가 / 기존 기능의 주요 변경 | ✨feat: Add music recommendation feature
🔥 | remove | 코드나 파일 삭제 | 🔥remove: Delete unused image files
🐛 | bug | 버그 수정 | 🐛bug: Fix duplicate results in recommendation
✏️ | typo | 오타 수정 (코드 또는 문서) | ✏️typo: Fix comment typo
📝 | docs | 문서 수정 (README 등) | 📝docs: Update README with project info
💄 | style | CSS, UI 관련 수정 (기능 변경 없이 스타일만 변경) | 💄style: Change button color
♻️ | refactor | 코드 리팩토링 (동작 변화 없음) | ♻️refactor: Improve conditional structure
🧪 | test | 테스트 코드 추가, 수정, 삭제 | 🧪test: Add unit tests for recommendation
🍱 | assets | 이미지, 아이콘 등 에셋 파일 추가 | 🍱assets: Add character images
🐳 | chore | 기타 설정 작업 (패키지 설정, 환경 설정 등) | 🐳chore: Update tsconfig paths
👔 | logic | 비즈니스 로직 수정 | 👔 logic :
🔀 | merge | 브랜치 병합 | 🔀merge: Merge develop branch
💬 | comment | 코드에 주석 추가 또는 변경 | 💬comment: Add comment for fetch function
🚚 | rename | 파일명, 폴더명 변경 | ✏️rename: Rename components to ui-components
🚀 | deploy | 배포 |  

<br><br>
# 🏠 Git Branch Guide
branch명 규칙 : 할일 / 목적어(kebab-case} / 작업자
  - 기능관련 단어의 경우 위의 커밋컨벤션과 동일함

```bash
feature/main-page/bsb
refactor/main-page/bsb
```
<br><br>
# ✔️ PR Guide
```
## PR 유형

- [] 새로운 기능 추가
- [] 버그 수정
- [] CSS 등 사용자 UI 디자인 변경
- [] 코드에 영향을 주지 않는 변경사항(오타 수정, 탭 사이즈 변경, 변수명 변경)
- [] 코드 리팩토링
- [] 주석 추가 및 수정
- [] 문서 수정
- [] 테스트 추가, 테스트 리팩토링
- [] 빌드 부분 혹은 패키지 매니저 수정
- [] 배포 관련
- [] 접근성 개선
- [] 파일 혹은 폴더명 수정
- [] 파일 혹은 폴더 삭제

## PR 체크리스트

<!-- PR이 다음 요구 사항을 충족하는지 확인하세요. -->

- [] 커밋 메시지 컨벤션에 맞게 작성했습니다.
- [] 변경 사항에 대한 테스트를 했습니다.(버그 수정/기능에 대한 테스트).

### PR 상세

## 이슈

<!-- 이슈 키워드와 함께 #을 입력한 후 이슈 번호를 선택해주세요. -->
<!-- 예시 : resolves #1 -->

resolves #
```

