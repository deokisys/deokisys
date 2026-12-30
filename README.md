![header](https://capsule-render.vercel.app/api?type=slice&color=30A9DE&height=60&section=header)

<div align="center">

# 👨‍💻 서준배 | Frontend Developer

**실시간 데이터 시각화와 복잡한 사용자 인터페이스 개발에 강점을 가진 프론트엔드 개발자입니다.**

<a href="https://deokisys.github.io/"><img alt="Tech blog" src="https://img.shields.io/badge/Tech%20Blog-black?style=flat-square&logo=github"/></a>
<a href="https://sixth-soul-f5d.notion.site/56776952969849c0a91e3262471224f5"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-blue?style=flat-square"/></a>

![Profile views](https://komarev.com/ghpvc/?username=deokisys&color=blue)

</div>

## 📚 Technology Stack

**Frontend**

<img alt="React" src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
<img alt="Redux Toolkit" src="https://img.shields.io/badge/Redux%20Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white"/>
<img alt="Vue.js" src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white"/>

**Visualization & Real-time**

<img alt="Three.js" src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white"/>
<img alt="Canvas API" src="https://img.shields.io/badge/Canvas%20API-E34F26?style=flat-square&logo=html5&logoColor=white"/>
<img alt="MQTT" src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white"/>
<img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-4B5563?style=flat-square"/>
<img alt="ROS2" src="https://img.shields.io/badge/ROS2-22314E?style=flat-square&logo=ros&logoColor=white"/>

**Backend**

<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img alt="Java" src="https://img.shields.io/badge/Java-007396?style=flat-square"/>
<img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img alt="Express" src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
<img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>

**Infrastructure**

<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img alt="Nginx" src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/>
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
<img alt="Ncloud" src="https://img.shields.io/badge/Ncloud-03C75A?style=flat-square&logo=naver&logoColor=white"/>

## 💼 Work Experience

### NAVER LABS | SW 개발 인턴 (2025.12 - 2026.06)

**실내 자율주행 로봇(AMR) 실시간 측위 모니터링 대시보드**

- **3D 렌더링:** 데이터 갱신마다 three.js 객체를 재생성해 연산 비용이 큼 → Geometry와 Buffer를 재사용하고 데이터만 갱신
- **UI 반응성:** INP 저하와 Reflow 발생 → Chrome DevTools로 원인을 분석해 불필요한 DOM 업데이트와 리렌더링 제거
- **데이터 처리 구조:** FastAPI와 MQTT를 활용해 API와 실시간 로봇 데이터 처리의 역할을 분리

`React` `three.js` `FastAPI` `MQTT` `Docker`

### ZIO Robot (지오로봇) | 프론트엔드 개발자 (2025.02 - 2025.12)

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

## 🚀 Projects

### [Foundark (각스더)](https://github.com/deokisys/foundark-Front) | [데모](https://deokisys.github.io/foundark-Front/)

로스트아크 유저를 위한 웹 도구 모음 (파메 계산기, 엘라어 생성기, 초월 도구)

- 카드 합성, 특수 타일 등 복잡한 게임 규칙을 Redux Toolkit reducer로 분리하고 테스트 작성
- 개인 서버 배포를 GitHub Actions와 GitHub Pages로 이전

`React` `Redux Toolkit` `StyleX` `Webpack`

> GitHub Pages에서는 정적 웹 도구만 제공하며, 기존 서버 API 의존 기능은 제외됩니다.

### [W4 Makeup](https://github.com/deokisys/w4makeupFE) | [데모](https://deokisys.github.io/w4makeupFE/)

얼굴 특징점 인식 결과에 따라 가상 메이크업을 적용하는 웹 시뮬레이터

- BlazeFace와 face-api.js의 얼굴 랜드마크 인식 결과를 비교하고, 특징점을 활용한 Canvas 기반 볼·입술 메이크업 구현
- 기존 Vanilla JavaScript 환경을 React로 전환하고, 색상 선택 UI를 개선
- GitHub Actions와 GitHub Pages로 빌드 및 배포 자동화

`React` `face-api.js` `TensorFlow.js` `Canvas API` `Webpack`

## 📕 Certificates (취득 이력)

|Certificate|Organization|
|:---:|:---:|
|SQLD|한국데이터산업진흥원|
|삼성 S/W 역량테스트 B형(Pro)|삼성|
|프로그래머스 코딩전문역량인증 PCCP Lv3 695점|프로그래머스(그렙)|
|HSAT(hyundai software aptitude test) Level3|현대엔지비(소프티어)|
|Opic Level IM1|ACTFL|

## 🏆 Awards

|Prize|Date|
|:---:|:---:|
|2017 경기대학교 교내 캡스톤설계 2등|2017.6|
|2017년 한국소프트웨어종합학술대회 학부생/주니어 논문경진대회 학부생부문 우수상(한국정보과학회)|2018.02|
|삼성 SW 청년 소프트웨어 아카데미 1학기 최우수 프로젝트|2022.12|

## 🧩 Training & Activities

|Organization|Activity|Date|
|:---:|:---:|:---:|
|네이버 부스트캠프|풀스택 개발자|2019|
|네이버 부스트캠프 Tech AI|AI 엔지니어|2021|
|삼성 SW 청년 소프트웨어 아카데미|1학기,2학기 수료|2022|

## 🏫 Education

경기대학교 — 컴퓨터 과학과 (2012.03 - 2018.02)

![footer](https://capsule-render.vercel.app/api?type=slice&color=EFDC05&height=40&section=footer)
