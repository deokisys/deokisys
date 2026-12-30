![header](https://capsule-render.vercel.app/api?type=slice&color=30A9DE&height=60&section=header)


<div align=center>
 
 <h2 align="center">👨‍💻 ✨ 서준배의 github ✨ 👨‍💻</h2>
<p align="center">
    <a href="https://deokisys.github.io/">
        <img src="http://img.shields.io/badge/-Tech%20blog-black?style=flat-square&logo=github&link=https://deokisys.github.io/" />
    </a>
    <a href="https://sixth-soul-f5d.notion.site/56776952969849c0a91e3262471224f5">
      <img src="https://img.shields.io/badge/-portfolio-blue"/>
    </a>
</p>
<br> 

![Hits](https://komarev.com/ghpvc/?username=deokisys&color=blue)

<p align="center"><b>실시간 로봇 데이터를 웹에서 보고 다룰 수 있는 화면으로 만듭니다.</b></p>

<h4 align="center">📚 Technology Stack 📚</h4> 
<p align="center">
  <img src="https://img.shields.io/badge/java-007396?style=flat-square&logo=Java&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>&nbsp
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=Node.js&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=SpringBoot&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=Express&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=MySQL&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/Ncloud-03C75A?style=flat-square&logo=Naver&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=React&logoColor=black"/>&nbsp
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=Vue.js&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>&nbsp
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/>&nbsp

 </p>



</div>
<div align="center">
<br>
<h2 align="center">🏫 University 🏫</h2>
<p align="center">
경기대학교 —  &nbsp; <em>컴퓨터 과학과 &nbsp;   2012.03 - 2018.02</em>
</p>   

<br>

<h3 align="center"> 💼 Work Experience 💼</h3>

|Company|Role|Date|
|:---:|:---:|:---:|
|NAVER FE플랫폼|프론트엔드 개발자|2020.1 - 2020.2|
|ZIO Robot|프론트엔드 개발자|2025.2 - 2025.12|
|NAVER LABS|프론트엔드 인턴|2025.12 - 2026.6|

</div>

### NAVER LABS | SW 개발 인턴 (2025.12 - 2026.06)

**실내 자율주행 로봇(AMR) 실시간 측위 모니터링 대시보드**

- **3D 렌더링:** 데이터 갱신마다 three.js 객체를 재생성해 연산 비용이 큼 → Geometry와 Buffer를 재사용하고 데이터만 갱신
- **UI 반응성:** INP 저하와 Reflow 발생 → Chrome DevTools로 원인을 분석해 불필요한 DOM 업데이트와 리렌더링 제거
- **서버 부하:** API와 로봇 데이터 처리가 한 서버에 집중 → FastAPI 서버를 역할별로 분리하고 MQTT 기반으로 처리

`React` `three.js` `FastAPI` `MQTT` `Docker`

### 지오로봇 | 프론트엔드 개발 (2025.02 - 2025.12)

**다수의 AMR을 관리하는 관제 플랫폼 TaskManager**

- **지도 편집:** 좌표를 직접 입력해야 하는 불편 → 지도를 클릭해 설정하는 Canvas 편집기 개발 (도형, 확대/축소, 회전, Undo)
- **화면 구조:** 기존 SSR 시스템 → React 기반 CSR로 전환하고 작업자와 관리자의 사용 흐름에 맞춰 UI 재설계
- **실시간 관제:** MQTT(WebSocket)로 로봇의 위치와 상태 시각화
- **배포:** Docker와 Nginx로 설치 및 배포 과정 단순화

`React` `TypeScript` `Canvas API` `MQTT` `Docker` `Nginx`

### NAVER | FE플랫폼 인턴 (2020.01 - 2020.02)

- face-api.js와 Canvas로 얼굴 특징점을 인식해 입술과 볼에 화장을 입히는 시뮬레이터 개발
- 약어 자동 확장 모듈, 지도 기반 길찾기 UI 개발

`JavaScript` `TensorFlow.js` `Canvas API`

<div align="center">

<br>

<h3 align="center"> 🚀 Project 🚀</h3>

</div>

### [Foundark](https://github.com/deokisys/foundark-Front) | [데모](https://deokisys.github.io/foundark-Front/)

게임 로스트아크 유저를 위한 도구 모음 (파메 계산기, 엘라어 생성기, 초월 도구)

- 카드 합성, 특수 타일 등 복잡한 게임 규칙을 Redux Toolkit reducer로 분리하고 테스트 작성
- 개인 서버 배포를 GitHub Actions와 GitHub Pages로 이전

`React` `Redux Toolkit` `StyleX` `Webpack`

<div align="center">

<br>

<h3 align="center"> 📕 Certificate 📕</h3>

|Certificate|Organization|
|:---:|:---:|
|SQLD|한국데이터산업진흥원|
|삼성 S/W 역량테스트 B형(Pro)|삼성|
|프로그래머스 코딩전문역량인증 PCCP Lv3 695점|프로그래머스(그렙)|
|HSAT(hyundai software aptitude test) Level3|현대엔지비(소프티어)|
|Opic Level IM1|ACTFL|

<br>

<h3 align="center"> 🏆 Prize 🏆</h3>

|Prize|Date|
|:---:|:---:|
|2017 경기대학교 교내 캡스톤설계 2등|2017.6|
|2017년 한국소프트웨어종합학술대회 학부생/주니어 논문경진대회 학부생부문 우수상(한국정보과학회)|2018.02|
|삼성 SW 청년 소프트웨어 아카데미 1학기 최우수 프로젝트|2022.12|

<br>
 
<h3 align="center"> 🧩 Activity 🧩</h3>

|Organization|Activity|Date|
|:---:|:---:|:---:|
|네이버 부스트캠프|풀스택 개발자|2019|
|네이버 부스트캠프 Tech AI|AI 엔지니어|2021|
|삼성 SW 청년 소프트웨어 아카데미|1학기,2학기 수료|2022|

 <br>
 
</div>








![footer](https://capsule-render.vercel.app/api?type=slice&color=EFDC05&height=40&section=footer)
