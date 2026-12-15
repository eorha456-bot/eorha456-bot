# 👋 안녕하세요, 현장의 문제를 웹으로 풀어내는 개발자 LGB입니다

> **제조업 현장에서 약 3년간 근무하며 겪은 불편함을, 직접 기획하고 검증한 웹 서비스로 해결하고 있습니다.**

<p>
  <a href="https://factoryflow-web.onrender.com">
    <img src="https://img.shields.io/badge/FactoryFlow_MES-Live_Demo-2563EB?style=for-the-badge&logo=render&logoColor=white" alt="FactoryFlow Live" />
  </a>
  <a href="https://makerlink.onrender.com">
    <img src="https://img.shields.io/badge/MakerLink_B2B-Live_Demo-059669?style=for-the-badge&logo=render&logoColor=white" alt="MakerLink Live" />
  </a>
  <a href="https://cammarket.up.railway.app">
    <img src="https://img.shields.io/badge/Campus_ReMarket-Live_Demo-7C3AED?style=for-the-badge&logo=railway&logoColor=white" alt="Campus ReMarket Live" />
  </a>
  <a href="mailto:eorha456@gmail.com">
    <img src="https://img.shields.io/badge/Email-eorha456@gmail.com-DC2626?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

## 💻 About Me

```java
@Developer(domain = "Manufacturing -> Web")
public class LGB {

    private final String experience = "제조업 현장 실무 약 3년 (종이 작업지시서 · 수기 엑셀 프로세스 이해)";
    private final String focus      = "Java · Spring Boot 웹 백엔드 · DB 설계 · ERP / MES / B2B";
    private final String workflow   = "요구사항 정의 -> AI 협업 빠른 구현 -> 직접 테스트 및 실배포 검증";

    public String goal() {
        return "현장에서 실제로 실수를 줄이고 편하게 쓸 수 있는 웹 서비스를 만듭니다.";
    }
}
```

- **제조업 실무 경험 (약 3년)**: 종이 작업지시서와 수기 엑셀로 재고·생산을 관리할 때 생기는 오차와 소통 지연을 현장에서 직접 겪었습니다.
- **문제 해결 중심의 개발**: 단순히 화면을 만드는 것보다 *"현장에서 실제로 실수를 줄이고 편하게 쓸 수 있는가"*를 먼저 고민합니다.
- **AI 도구와의 실용적 협업**: 요구사항을 명확히 정의하고, AI 개발 도구와 협업해 빠르게 구현한 뒤 직접 테스트하고 실제 웹 서비스로 배포·검증하며 성장하고 있습니다.
- **관심 분야**: Java · Spring Boot 기반 웹 백엔드, 데이터베이스 설계, 제조업 현장과 IT를 연결하는 ERP · MES · B2B 시스템

---

## 💡 현장 경험을 이렇게 기능으로 옮겼습니다

| 제조 현장에서 겪었던 불편함 | 직접 담아낸 해결 방법 |
| :--- | :--- |
| 상자를 생산하고 원단 차감을 깜빡해 장부와 실제 재고가 어긋남 | **생산 수량만 입력하면 원재료 자동 차감 + 완제품 자동 증가** |
| 자재가 부족한데도 입력이 되어 재고가 마이너스로 꼬임 | **소모량 실시간 미리보기 + 자재 부족 시 저장 원천 차단** |
| 설비 고장·원단 부족으로 멈춘 작업에 실수로 실적이 입력됨 | **원터치 '일시정지' 사유 기록 + 정지 중 실적 입력 차단** |
| 장갑을 낀 현장 작업자가 작은 버튼을 누르기 불편함 | **큰 버튼·고대비 '현장 터치 모드' + 실수 방지 확인 창** |
| 작업자가 실수로 품목 정보나 재고 수량을 잘못 건드릴 위험 | **관리자 / 현장 작업자 로그인 권한 분리** |
| 필요한 자재·부품의 규격과 납기를 맞출 공급사를 찾기 번거로움 | **규격·수량·납기 중심의 B2B 제조 자재 매칭 피드 (MakerLink)** |

---

## 🚀 Projects

### 1. FactoryFlow — 골판지 상자 제조 현장용 Mini MES &nbsp;![Personal](https://img.shields.io/badge/개인_프로젝트-2563EB?style=flat-square)
**기획 · 설계 · 구현 · 테스트 · 클라우드 실배포**

수기 장부와 엑셀로 관리하던 소규모 골판지 상자 공장의 **품목 · 거래처 · 자재소요량(BOM) · 작업지시 · 생산실적 · 재고 입출고**를 하나로 통합한 웹 시스템입니다.

<p>
  <a href="https://factoryflow-web.onrender.com">
    <img src="https://img.shields.io/badge/Live_Demo-2563EB?style=flat-square&logo=render&logoColor=white" />
  </a>
  <a href="https://github.com/eorha456-bot/factoryflow-mes">
    <img src="https://img.shields.io/badge/GitHub_Repo-475569?style=flat-square&logo=github&logoColor=white" />
  </a>
</p>

> [!NOTE]
> **체험 계정 (로그인 화면 원클릭 입력 지원)**  
> - **관리자**: `admin` / `admin1234` *(전체 기능)* · **작업자**: `worker` / `worker1234` *(현장 실적 · 입출고)*  
> - *Render 무료 서버 절전 해제로 최초 접속 시 30~50초 소요될 수 있습니다.*

**주요 구현 및 검증 내용**
- **생산·재고 자동 연동**: 생산실적(양품·불량) 등록 시 원재료 자동 차감, 완제품 증가, 수불 이력 기록을 한 번에 처리하며 자재 부족 시 자동 취소
- **실시간 관제 대시보드**: 일시정지 작업·안전재고 미만 경고 배너, 최근 7일 생산량·불량률 추이 차트, 엑셀(CSV) 한글 깨짐 없는 다운로드
- **권한 분리 & 안정성 검증**: 관리자/작업자 로그인 권한 분리, **64개 자동 검사 통과** 및 GitHub Actions 기반 코드 수정 시 자동 검증 파이프라인 구축
- **영구 무료 실배포**: Render + TiDB Cloud 환경에 프론트엔드·백엔드·DB를 직접 연결해 상시 체험 가능

`Java` `Spring Boot` `MySQL` `React` `Vite` `Docker` `GitHub Actions`

---

### 2. MakerLink — 제조 자재·부품 B2B 매칭 플랫폼 &nbsp;![Personal](https://img.shields.io/badge/개인_프로젝트-059669?style=flat-square)
**기획 · 설계 · 구현 · 클라우드 실배포**

제조업체와 자재·부품 공급사를 **규격 · 수량 · 납기 일정** 기준으로 빠르게 연결하는 B2B 제조 매칭 웹 서비스입니다.

<p>
  <a href="https://makerlink.onrender.com">
    <img src="https://img.shields.io/badge/Live_Demo-059669?style=flat-square&logo=render&logoColor=white" />
  </a>
  <a href="https://github.com/eorha456-bot/makerlink">
    <img src="https://img.shields.io/badge/GitHub_Repo-475569?style=flat-square&logo=github&logoColor=white" />
  </a>
</p>

**주요 구현 및 특징**
- **스펙 중심 매칭 구조**: 번거로운 전화·팩스 문의 대신 품목 규격, 필요 수량, 희망 납기를 구조화해 한눈에 비교·탐색
- **제조 현장 맞춤형 UX**: 실무자가 필요한 자재와 거래처를 빠르게 찾고 연결할 수 있도록 직관적인 피드·UI 구성
- **클라우드 실배포**: Render 환경에 직접 배포해 별도 설치 없이 웹에서 상시 체험 가능 *(최초 접속 시 절전 해제 30~50초 소요)*

`React` `Vite` `Java` `Spring Boot` `MySQL`

---

### 3. Campus ReMarket — 대학생 중고거래 플랫폼 확장 &nbsp;![Team](https://img.shields.io/badge/팀_프로젝트_·_조장-7C3AED?style=flat-square)
**4인 팀 리딩 · 기능 설계 및 구현 · 클라우드 실배포**

대학생을 위한 중고거래 플랫폼에 거래 신뢰도와 편의 기능을 확장하고 실제 웹 서비스로 배포한 팀 프로젝트입니다.

<p>
  <a href="https://cammarket.up.railway.app">
    <img src="https://img.shields.io/badge/Live_Demo-7C3AED?style=flat-square&logo=railway&logoColor=white" />
  </a>
  <a href="https://github.com/eorha456-bot/Campus-Remarket">
    <img src="https://img.shields.io/badge/GitHub_Repo-475569?style=flat-square&logo=github&logoColor=white" />
  </a>
</p>

**담당 영역**
- **팀 리딩 및 서비스 통합**: 4인 팀 조장으로서 기획 조율, 역할 분배, 프론트엔드·백엔드·DB 통합 및 Railway 클라우드 실배포 진행
- **거래 신뢰도 기능**: 사용자 매너 지표 기능의 구조 및 점수 산정 로직 설계
- **AI 편의 기능**: 사용자 리뷰 데이터를 기반으로 핵심 내용을 정리하는 AI 요약 기능 구현
- **협업 관리**: GitHub를 활용한 브랜치·버전 관리 및 팀 단위 이슈 조율

`Java` `Spring Boot` `React` `MySQL` `Railway` `Git` `GitHub`

---

## 🛠 Tech Stack

**주로 사용하는 기술** *(실제 프로젝트 구현 · 배포)*  
![Core](https://skillicons.dev/icons?i=java,spring,mysql,react,vite,docker,git,github&perline=8)

**함께 학습 · 경험한 기술 및 도구**  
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
