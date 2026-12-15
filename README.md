# 안녕하세요, 현장의 문제를 웹으로 풀어내는 개발자 LGB입니다.

> **제조업 현장에서 약 3년간 근무하며 겪은 불편함을, 직접 기획하고 검증한 웹 서비스로 해결하고 있습니다.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-FactoryFlow_MES-2563EB?style=for-the-badge&logo=render&logoColor=white)](https://factoryflow-web.onrender.com)
[![GitHub](https://img.shields.io/badge/FactoryFlow_Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/eorha456-bot/factoryflow-mes)
[![Email](https://img.shields.io/badge/Email-eorha456@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:eorha456@gmail.com)

---

## 👋 About Me

- **제조업 실무 경험 (약 3년)**: 종이 작업지시서와 수기 엑셀로 재고·생산을 관리할 때 생기는 오차와 소통 지연을 현장에서 직접 겪었습니다.
- **문제 해결 중심의 개발**: 단순히 화면을 만드는 것보다 *"현장에서 실제로 실수를 줄이고 편하게 쓸 수 있는가"*를 먼저 고민합니다.
- **AI 도구와의 실용적 협업**: 요구사항을 명확히 정의하고, AI 개발 도구와 협업해 빠르게 구현한 뒤 직접 테스트하고 실제 웹 서비스로 배포·검증하며 성장하고 있습니다.
- **관심 분야**: Java · Spring Boot 기반 웹 백엔드, 데이터베이스 설계, 제조업 현장과 IT를 연결하는 ERP · MES 시스템

---

## 💡 현장 경험을 이렇게 기능으로 옮겼습니다

| 제조 현장에서 겪었던 불편함 | FactoryFlow에 직접 담아낸 해결 방법 |
|---|---|
| 상자를 생산하고 원단 차감을 깜빡해 장부와 실제 재고가 어긋남 | **생산 수량만 입력하면 원재료 자동 차감 + 완제품 자동 증가** |
| 자재가 부족한데도 입력이 되어 재고가 마이너스로 꼬임 | **소모량 실시간 미리보기 + 자재 부족 시 저장 원천 차단** |
| 설비 고장·원단 부족으로 멈춘 작업에 실수로 실적이 입력됨 | **원터치 '일시정지' 사유 기록 + 정지 중 실적 입력 차단** |
| 장갑을 낀 현장 작업자가 작은 버튼을 누르기 불편함 | **큰 버튼·고대비 '현장 터치 모드' + 실수 방지 확인 창** |
| 작업자가 실수로 품목 정보나 재고 수량을 잘못 건드릴 위험 | **관리자 / 현장 작업자 로그인 권한 분리** |

---

## 🚀 Projects

### 1. FactoryFlow — 골판지 상자 제조 현장용 Mini MES
**개인 프로젝트 (기획 · 설계 · 구현 · 테스트 · 클라우드 실배포)**

수기 장부와 엑셀로 관리하던 소규모 골판지 상자 공장의 **품목 · 거래처 · 자재소요량(BOM) · 작업지시 · 생산실적 · 재고 입출고**를 하나로 통합한 웹 시스템입니다.

- 🔗 **실시간 체험**: [https://factoryflow-web.onrender.com](https://factoryflow-web.onrender.com) *(무료 서버 절전 해제로 최초 접속 시 30~50초 소요될 수 있습니다)*
- 📂 **저장소**: [factoryflow-mes](https://github.com/eorha456-bot/factoryflow-mes)
- 🔑 **체험 계정**: 관리자(`admin` / `admin1234`, 전체 기능) · 작업자(`worker` / `worker1234`, 현장 실적·입출고) — *로그인 화면 원클릭 입력 지원*

**주요 구현 및 검증 내용**
- **생산·재고 자동 연동**: 생산실적(양품·불량)을 등록하면 필요한 원재료 차감, 완제품 증가, 수불 이력 기록이 한 번에 처리되고 자재 부족 시 자동 취소
- **실시간 관제 대시보드**: 일시정지 작업·안전재고 미만 경고 배너, 최근 7일 생산량·불량률 추이 차트, 엑셀(CSV) 한글 깨짐 없는 다운로드
- **권한 분리 & 안정성 검증**: 관리자/작업자 로그인 분리, 64개 자동 검사 통과 및 코드 수정 시 자동 검증 설정 완료
- **영구 무료 실배포**: 무료 클라우드(Render + TiDB Cloud)에 프론트엔드·백엔드·DB를 직접 연결해 상시 체험 가능

`Java` `Spring Boot` `MySQL` `React` `Vite` `Docker` `GitHub Actions`

---

### 2. Campus Marketplace
**대학생 중고거래 플랫폼 확장 | 팀 프로젝트**

대학생을 위한 중고거래 플랫폼에 신뢰도와 편의 기능을 확장한 팀 프로젝트입니다.

**담당 영역**
- 사용자 매너 지표 기능의 구조 및 로직 설계
- 사용자 리뷰 기반 AI 요약 기능 구현
- 팀 프로젝트 협업 및 GitHub를 활용한 버전 관리

`Java` `Spring Boot` `MySQL` `Git` `GitHub`

---

## 🛠 Tech Stack

### 주로 사용하는 기술 (실제 프로젝트 구현·배포)
![Core](https://skillicons.dev/icons?i=java,spring,mysql,react,vite,docker,git,github&perline=8)

### 함께 학습·경험한 기술 및 도구
![Sub](https://skillicons.dev/icons?i=html,css,js,python,nodejs,flutter,sqlite,idea,vscode&perline=9)

---

## 🎯 Direction

- 현장의 흐름을 이해하고, 실제 사람이 편하게 쓸 수 있는 웹 서비스를 만듭니다.
- 기능을 구현하는 데서 멈추지 않고, **왜 이렇게 동작하는지 원리를 이해하며 직접 검증**합니다.
- 제조업 실무 경험과 IT 기술을 연결해 실질적인 가치를 만드는 개발자로 성장하고 있습니다.

---

<p align="center">
  <sub>Understanding the field. Building practical software.</sub>
</p>
