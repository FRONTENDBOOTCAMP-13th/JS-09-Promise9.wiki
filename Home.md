# 멋쟁이 사자처럼 JS 프로젝트 9팀 ✨ Promise9 💝

🔗 [ 💝 두근두근 플레이리스트 💝 바로가기](https://dokidoki-playlists.netlify.app/)

📢 Mac 사용자의 경우, Chrome이 아닌 Safari 웹 브라우저를 이용해 주시기 바랍니다.

---

# 👥 TEAM MEMBERS

| <img src="https://raw.githubusercontent.com/FRONTENDBOOTCAMP-13th/JS-09-Promise9/develop/public/assets/img/member/park.gif" width="170"/> | <img src="https://raw.githubusercontent.com/FRONTENDBOOTCAMP-13th/JS-09-Promise9/develop/public/assets/img/member/bae.gif" width="170"/> | <img src="https://raw.githubusercontent.com/FRONTENDBOOTCAMP-13th/JS-09-Promise9/develop/public/assets/img/member/lee.gif" width="170"/> | <img src="https://raw.githubusercontent.com/FRONTENDBOOTCAMP-13th/JS-09-Promise9/develop/public/assets/img/member/choi.gif" width="170"/> |
| :--: | :--: | :--: | :--: |
| **박선영** | **배샛별** | **이진현** | **최승진** |
| PM / Scrum Master | QA / 문서관리 | PL | QA / 디자인 |
| [![GitHub](https://img.shields.io/badge/GITHUB-000000?style=flat-square&logo=github&logoColor=white)](https://github.com/seonyoungg) | [![GitHub](https://img.shields.io/badge/GITHUB-000000?style=flat-square&logo=github&logoColor=white)](https://github.com/Stella97415) | [![GitHub](https://img.shields.io/badge/GITHUB-000000?style=flat-square&logo=github&logoColor=white)](https://github.com/imnotpossib1e) | [![GitHub](https://img.shields.io/badge/GITHUB-000000?style=flat-square&logo=github&logoColor=white)](https://github.com/apppiel) |



---

# 📅 PROJECT DURATION
**2025.05.09 ~ 2025.05.23** 

---

# 📋 PROJECT OVERVIEW

### 🎵 프로젝트 이름
**두근두근 플레이리스트**

### 🎯 프로젝트 목적
사용자의 감정을 세심하게 분석해 그에 딱 맞는 음악을 추천함으로써, 감정적인 위로와 공감을 선사하는 앱 기반 감정 분석 게임을 개발합니다.
미연시 스타일의 선택지 시스템을 도입하여, 사용자가 스토리에 몰입하며 즐길 수 있는 재미 요소를 더했으며,
숨겨진 이스터에그 엔딩으로 탐색하는 재미까지 더했습니다.

### ⚡ 주요 기능

#### 1. 감정 선택값 저장
- 사용자가 대화 중 클릭한 버튼의 `data-emotion` 값을 감정 데이터로 인식
- 사전 정의된 `emotionScores` 객체에 감정별 점수로 누적 저장

#### 2. 감정 점수 기반 음악 추천
- 저장된 감정 점수 중 가장 높은 값을 기준으로 추천
- 해당 감정에 맞는 플레이리스트 배열 중 무작위로 1곡 추천

#### 3. 결과 화면 재생 여부 선택
- 결과 화면 진입 시 `alert` 창으로 음악 재생 여부 선택 가능

#### 4. 음악 재생 제어 기능
- 프로그레스바 클릭 또는 드래그로 재생 위치 이동
- 유동적인 음악 감상 가능

#### 5. 로컬스토리지 기반 이어하기 기능
- 사용자 이름 및 게임 데이터를 로컬스토리지에 저장
- 브라우저 종료 후 재접속 시 이어서 진행 가능

#### 6. 감정 분석 및 대화 분기 시스템
- 사용자 선택에 따라 대화 흐름이 분기되는 브랜칭 시스템 구현
- ‘이전/다음’ 버튼을 통해 자유로운 대화 흐름 이동 가능

#### 7. 감정 기반 캐릭터 및 배경 변화
- 감정 변화에 따라 캐릭터 이미지 변경
- 상황에 맞춰 배경 전환으로 몰입감 있는 경험 제공

#### 8. 추천 결과 공유 기능
- 추천 결과를 이미지로 저장하거나 링크로 공유 가능
- 다른 사람들과 쉽게 결과 공유 가능


### 🌟 기대 효과
- **몰입도 높은 사용자 경험**: 감정 기반 인터랙션과 분기형 스토리 구성  
- **지속 가능한 개인화 사용**: 맞춤형 음악 추천 및 이어하기 기능 제공  
- **자연스러운 확산 효과**: 결과 공유를 통한 소통과 홍보 유도


---

# 🛠️ TECHNOLOGY STACK

| 구분             | 기술 / 도구                                                                                                                                |
|----------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| **프론트엔드 기술** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) |
| **개발 도구**      | ![Visual Studio Code](https://img.shields.io/badge/Visual_Studio_Code-0078D4?style=for-the-badge&logo=visual%20studio%20code&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)                          |
| **이미지 생성**     | ![NovelAI](https://img.shields.io/badge/NovelAI-black?style=for-the-badge&logoColor=white) ![Google AI Studio](https://img.shields.io/badge/Google%20AI%20Studio-4285F4?style=for-the-badge&logo=google&logoColor=white) |
| **버전 관리 및 협업** | ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)                                                                    |
| **커뮤니케이션 도구** | ![Figma](https://img.shields.io/badge/figma-f01f7a.svg?style=for-the-badge&logo=figma&logoColor=white) ![Discord](https://img.shields.io/badge/Discord-7289DA?style=for-the-badge&logo=discord&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)                                                                 |
| **배포**           | ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)                                                                                                                                    |



---

# 📖 PROJECT RESOURCES
- [노션 프로젝트 페이지](https://www.notion.so/Promise9-1ed73873401a8001b699fa886d2dda88)
- [피그마 디자인](https://embed.figma.com/design/yw1kFJ3jGXqfYX513tzum7/playlist?node-id=0-1&t=fFRDrQ3K2yU8cYEk-1&embed-host=notion&footer=false&theme=system)