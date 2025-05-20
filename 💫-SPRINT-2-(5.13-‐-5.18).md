### 📅 5월 13일 (화)

<details>
<summary>📝 회의내용 </summary>

- **할 일**
  - 이슈 타이틀 규칙 설정
  - 브런치 규칙 설정
  - PR 규칙 설정
  - 커밋컨벤션 재확인

- **회의 내용**
  - 이슈 타이틀
    - 작업 관련 한글로 작성
  - 브런치 규칙 설정
    - branch명 규칙 : 할일 / 목적어(kebab-case} / 작업자
  - PR 규칙설정
    - PR타이틀 : 최종 커밋메시지와 동일
    - PR 승인 : 관련 2명 배정(기본 PL + 추가)
        
        
        | PR 생성자 | PR 승낙 1 | PR 승낙 2 |  |
        | --- | --- | --- | --- |
        | 박선영 | 이진현 | 배샛별 | 최승진 |
        | 배샛별 | 이진현 | 박선영 | 최승진 |
        | 이진현 | 박선영 | 최승진 | 배샛별 |
        | 최승진 | 이진현 | 박선영 | 배샛별 |

- **보조 강사님 피드백**
  - 🚨 Prettier 적용 관련 제대로 되지 않는 오류가 발생하여 도움을 받음
  - 기존 코드는 2의 방법으로 세팅되었으나 적용되지 않아 1의 방법으로 변경  

1. CommonJS 방식 
  - `.prettierrc.cjs` 또는 `.prettierrc`
  - Node.js에서 기본적으로 사용하는 방식 (특히 구버전 환경)

```ts
// .prettierrc.cjs 또는 .prettierrc

const config = {
  // 문자열에 single quote 사용(기본값 false)
  singleQuote: true,
  // 코드 마지막에 세미콜론 추가(기본값 true)
  semi: true,
  // 들여쓰기를 탭으로 지정할지 여부(기본값 false)
  useTabs: false,
  // 들여쓰기 너비 2칸(기본값 2)
  tabWidth: 2,
  // 여러 줄의 쉼표로 구분된 구문 구조에서 후행 쉼표를 추가(none: 설정 안함, es5: 객체,배열에 설정, all(기본값): 함수 정의나 호출 등 가능한 모든 곳에 설정)
  trailingComma: 'all',
  // 한줄에 80 글자가 넘어가면 줄바꿈(기본값 80)
  printWidth: 120,
  // 화살표 함수의 매개변수가 하나만 지정될 때 괄호 생략(always: 항상 괄호 명시, avoid: 가능하면 생략)
  arrowParens: 'always',
  // windows에 뜨는 'Delete cr' 에러 해결
  endOfLine: 'auto',
};

module.exports = config;
```
  
2. ES Modules 방식 (`prettier.config.js` 또는 `prettier.config.mjs`)
  - 최신 Node.js 또는 ESM 환경에서 사용하는 방식
```ts
// prettier.config.js 또는 prettier.config.mjs

const config = {
  singleQuote: true,       // 문자열에 single quote 사용
  semi: true,              // 코드 마지막에 세미콜론 추가
  useTabs: false,          // 들여쓰기를 탭으로 지정할지 여부
  tabWidth: 2,             // 들여쓰기 너비 2칸
  trailingComma: "all",    // 가능한 모든 곳에 후행 쉼표 추가
  printWidth: 120,         // 한 줄에 120 글자가 넘어가면 줄바꿈
  arrowParens: "always",   // 화살표 함수 매개변수 괄호 항상 사용
  endOfLine: "auto",       // OS에 따라 줄바꿈 자동 설정
};

export default config;
```
</details>
<details>
<summary>🌳 데일리스크럼</summary>  

| 팀원 | 어제 한 일 | 오늘 할 일 | 도움이 필요한 부분 |
|------|------------|-------------|--------------------|
| 🐥 선영 | 프로젝트 세팅 | - 음악 재생 리스트 목록 완성 (테마별 5개)<br>- 음악 재생 기능 개발 ✨<br>&nbsp;&nbsp;&nbsp;&nbsp;- 페이지 로딩 시 음악 랜덤 재생<br>&nbsp;&nbsp;&nbsp;&nbsp;- 일시정지 버튼 구현 | 없음 |
| 😺 샛별 | 없음 | - 감정 점수 누적, EA 관련 저장(true)<br>- 저장 기능 개발 ✨ | 없음 |
| 🐰 진현 | 없음 | - main.html 시나리오 추가 작성<br>- 분기 구조 기능 개발 ✨ | 없음 |
| 🦁 승진 | 없음 | - 감정 공유 기능 개발 ✨<br>- 장소별 배경 AI 제작<br>&nbsp;&nbsp;&nbsp;&nbsp;(등굣길, 복도, 급식실, 매점 등) | 없음 |


</details>
<br>

### 📅 5월 14일 (수)

<details>
<summary>🌳 데일리스크럼</summary>

| 팀원 | 어제 한 일 | 오늘 할 일 | 도움이 필요한 부분 |
|------|-------------|-------------|----------------------|
| 🐥 <br> 선영 | - 결과화면 UI 완성 및 재생 제어 | - 음악 재생리스트 배열화 및 랜덤 재생 필요<br>&nbsp;&nbsp;&nbsp;&nbsp;→ 각 리스트에 따른 `iframe src` 속성 필요<br>- 감정 합산 값을 기반으로 한 음악 재생 함수 개발 | - 음악이 끝나면 다시 재생되지 않음<br>&nbsp;&nbsp;&nbsp;&nbsp;→ 다시 재생할지 결정 필요<br>&nbsp;&nbsp;&nbsp;&nbsp;→ alert 띄우고 음악요소 접근 제한 여부 결정 |
| 😺 <br> 샛별 | - 감정 저장 기능 | - 이스터 에그 이벤트 추가 | - 이스터 에그 이벤트 추가<br>- 파일 경로 확인 필요 |
| 🐰 <br> 진현 | - 대사 객체 구조 생성 | - 대사 화면 출력 및 조건 분기 개발 | - 전체적으로 도움이 필요함 |
| 🦁 <br> 승진 | - 피그마 배경 추가 (미완)<br>- 카카오톡 API 추가 (미완) | - 피그마 배경 마무리<br>- 카카오톡 API 키 처리 및 파일 생성 | 없음 |


</details>
<br>

### 📅 5월 15일 (목)

<details>
<summary>📝 회의내용 </summary>

- 회의내용

</details>
<details>
<summary>🌳 데일리스크럼</summary>

| 이름 | 어제 한 일 | 오늘 할 일 | 도움이 필요한 부분 |
|------|-------------|-------------|----------------------|
| 🐥<br>선영 | - 결과페이지 배열리스트 완성<br>  - 플레이리스트 설정 및 목록 마무리<br>  - 결과페이지 랜덤함수 완성 (하나의 값만 기준으로 감정객체 반환) | - style.css 배경 1차 설정<br> - 함수 수정 필요 (중복되는 값 고려하여 emotion 배열로 저장 후 전체 리스트 반환)<br> - 음악 플레이어 기능 수정 | - 음악 종료 후 처리 방향 결정 필요 (재생, 알림창, 링크 이동 중 선택)<br> - 아이폰에서 재생버튼 두 번 눌러야 하는 현상 확인 및 해결 필요 |
| 😺<br>샛별 | - 감정 저장 기능<br> - 저장한 누적값 내보내기 기능 | - 이스터에그 구현 | - 다른 파일들과 어떤 식으로 연결해야 할지 |
| 🐰<br>진현 | - 선택지 조건 분기 기능 및 대사 추가 | - 감정 점수에 따른 조건 분기 기능 추가<br> - 이스터에그 점수에 따른 조건 분기 기능 추가<br> - 엔딩으로 가는 else문 추가 (456라인 부근) | - 캐릭터 성별에 따라 감정 이미지가 바뀌는 로직이 제대로 동작하는지 확인 필요 |
| 🦁<br>승진 | - 카카오 공유하기 API 연동<br> - 결과 캡쳐(다운로드) 완료<br> - 피그마 수정 (미완, 금일 내 처리 예정) | - main.html 삭제 후 재작업<br> - 폰트 및 UI 설정<br> - input 값 입력 시 넘어가는 로직 구현<br> - localStorage 활용<br> - 사용자 선택화면에서 성별 저장 및 이동 처리 | - 없음 |


</details>
<br>

### 📅 5월 16일 (금)

<details>
<summary>📝 회의내용 </summary>

- 회의내용

</details>
<details>
<summary>🌳 데일리스크럼</summary>

- 회의내용

</details>
<br>

### 📅 5월 18일 (일)

<details>
<summary>📝 회의내용 </summary>

- 회의내용

</details>
<details>
<summary>🌳 데일리스크럼</summary>

- 회의내용

</details>
<br>
