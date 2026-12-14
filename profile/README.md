<div align="center">

<br>

<img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/logo.webp" width="420" alt="PMart 로고">

# PMart

**우리 동네 MFC 재고로 주문받아, 라이더가 바로 가져다주는 퀵 이커머스 서비스**

주문 버튼을 누르는 순간부터 문 앞에 도착하기까지 —<br>그 사이의 **앱 · 웹 · 서버 · 물류 현장 시뮬레이터**를 6명이 6주 동안 직접 만들었습니다.

<a href="#-팀"><img src="https://img.shields.io/badge/%ED%8C%80%EC%9B%90_%C2%B7_%EB%8B%B4%EB%8B%B9-7C5CFF?style=for-the-badge&logo=github&logoColor=white" alt="팀원 · 담당"></a> <a href="https://github.com/code-and-pick/pmart-backend"><img src="https://img.shields.io/badge/%EB%B0%B1%EC%97%94%EB%93%9C-2B3150?style=for-the-badge&logo=springboot&logoColor=white" alt="백엔드"></a> <a href="https://github.com/code-and-pick/pmart-clients"><img src="https://img.shields.io/badge/%EC%95%B1%C2%B7%EC%9B%B9-2B3150?style=for-the-badge&logo=flutter&logoColor=white" alt="앱·웹"></a> <a href="#-가상-현장-시뮬레이터"><img src="https://img.shields.io/badge/%EC%8B%9C%EB%AE%AC%EB%A0%88%EC%9D%B4%ED%84%B0-2B3150?style=for-the-badge&logo=threedotjs&logoColor=white" alt="시뮬레이터"></a>

<sub>개발 기간 2026.10.23 ~ 2026.12.04</sub>

<br>

<img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/org-hero.webp" width="820" alt="MFC 3D 가상 현장과 고객 앱">

<!-- 시연 영상이 올라가면 아래 줄의 주석을 풀고 주소를 넣는다 -->
<!-- <br>▶ <a href="https://youtu.be/영상주소"><b>시연 영상 보기</b></a> -->

</div>

<br>

## 🧩 프로젝트 구조

<div align="center">

<img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/architecture.png" width="820" alt="아키텍처 — 앱·웹 → API Gateway → 업무 서비스 44개 · Kafka(Outbox → Debezium CDC) → 데이터·관측 · 외부 연동">

</div>

## ✨ 주요 기능

<table>
<tr>
<td width="33%" valign="top">

### 📱 고객 앱
동네 MFC 상품을 골라 **결제**하고, 배달 중인 **라이더 위치를 지도로** 봅니다.<br><sub>소셜 로그인 · 검색 · 쿠폰 · 리뷰 · AI 상담</sub>

</td>
<td width="33%" valign="top">

### 🛵 라이더 앱
배정된 배달을 수락하고, MFC 에서 **QR 을 찍어 상품을 받아** 집 앞까지 갑니다.<br><sub>길 안내 · 완료 사진 · 정산</sub>

</td>
<td width="33%" valign="top">

### 📦 MFC 앱 (PDA)
센터 작업자가 **바코드를 찍으며** 상품을 담고 · 포장하고 · 라이더에게 넘깁니다.<br><sub>입고 · 선반 채우기 · 재고 실사</sub>

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🏭 DC 백오피스
큰 창고(DC)에서 **어느 MFC 로 무엇을 보낼지** 관리하고 출고를 지켜봅니다.<br><sub>출고 관제 · 재고 · 실사</sub>

</td>
<td width="33%" valign="top">

### 🖥️ 운영 백오피스
본사 · MFC · DC · 라이더 · 인사 웹 다섯 개를 **한 번 로그인으로** 오갑니다.<br><sub>주문 · 고객 · 상품 · 승인 · 문의</sub>

</td>
<td width="33%" valign="top">

### 🧪 가상 현장
센터와 라이더를 **3D · 지도로 가상 운영**해, 실제 서버가 현장처럼 도는지 확인합니다.<br><sub>MFC 3D · DC 3D · 라이더 지도</sub>

</td>
</tr>
</table>

## 🔄 주문 하나가 집 앞까지

<div align="center">

**결제** &nbsp;➜&nbsp; **MFC 피킹·포장** &nbsp;➜&nbsp; **라이더 QR 픽업** &nbsp;➜&nbsp; **실시간 위치** &nbsp;➜&nbsp; **배달 완료**

<br>

<img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/order-flow.webp" width="820" alt="고객 주문, MFC PDA 피킹, 라이더 픽업, 고객 앱 실시간 위치">

</div>

## 🚚 DC → MFC 재고 이동

<div align="center">

동네 MFC 재고가 떨어지면 큰 창고(DC)가 **상품을 담아 트럭으로 보내고**, MFC 가 받아 선반에 넣으면 **재고에 바로 반영**됩니다.

<br>

<img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/transfer.webp" width="760" alt="DC Wave 피킹·상차부터 MFC 입고·재고 반영까지">

</div>

## 🖥️ 백오피스 5종 — 한 번 로그인으로

<div align="center">

통합 · MFC · DC · 라이더 · 인사 백오피스를 **로그인 한 번으로** 메뉴에서 바로 오갑니다.

<br>

<img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/backoffice-sso.webp" width="760" alt="백오피스 5종 SSO 전환">

</div>

## 🧪 가상 현장 시뮬레이터

<div align="center">

<img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/sims-trio.webp" width="820" alt="MFC 3D, DC 3D, 라이더 지도 시뮬레이터">

[MFC 3D](https://github.com/code-and-pick/pmart-mfc-simulation) &nbsp;·&nbsp; [DC 3D](https://github.com/code-and-pick/pmart-cdc-simulation) &nbsp;·&nbsp; [라이더 지도](https://github.com/code-and-pick/pmart-rider-simulation)

</div>

## 🧰 기술 스택

<div align="center">

<img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/stack.png" width="820" alt="기술 스택 — 서버 · 앱 · 웹 · 시뮬레이터">

</div>

### 📁 폴더

| 저장소 | 내용 |
|---|---|
| [pmart-backend](https://github.com/code-and-pick/pmart-backend) | 백엔드 서비스, 공통 라이브러리, API·이벤트 계약, 설계 문서, 배포 스크립트 |
| [pmart-clients](https://github.com/code-and-pick/pmart-clients) | Flutter 앱(고객·라이더·MFC)과 React 백오피스 웹 5종 |
| [pmart-config](https://github.com/code-and-pick/pmart-config) | 서비스 설정(Spring Cloud Config) |
| [pmart-mfc-simulation](https://github.com/code-and-pick/pmart-mfc-simulation) | MFC 현장 시뮬레이터 |
| [pmart-cdc-simulation](https://github.com/code-and-pick/pmart-cdc-simulation) | 중앙 물류센터(CDC) 시뮬레이터 |
| [pmart-rider-simulation](https://github.com/code-and-pick/pmart-rider-simulation) | 라이더 배달 시뮬레이터 |

## 🚀 시작하기

**필요한 것** — JDK 21 · Docker · Flutter 3.47 이상 · Node.js 22.12 이상

**1️⃣ 서버 띄우기**

```bash
git clone https://github.com/code-and-pick/pmart-backend.git && cd pmart-backend
git clone https://github.com/code-and-pick/pmart-config.git deploy/lan/.config-repo   # 설정 받기
docker compose -f deploy/local/docker-compose.yml up -d                              # DB · Kafka · Redis
./gradlew :platform-services:config-server:bootRun --args='--spring.profiles.active=local'
./gradlew :services:order-service:bootRun --args='--spring.profiles.active=local'   # 띄울 서비스마다
```

**2️⃣ 앱 · 웹 띄우기** — 서버 없이 가짜 데이터로도 돌아갑니다

```bash
git clone https://github.com/code-and-pick/pmart-clients.git && cd pmart-clients
cd apps/customer_app && flutter run --dart-define=PMART_ENV=mock   # 고객 앱
npm install && npm run dev -w web/backoffice                        # 백오피스 웹
```

<sub>더 자세한 방법은 저장소마다 README 에 있습니다.</sub>

## 🤝 함께 일하는 방식

- 🌿 작업은 **브랜치를 만들어 PR 로** 합칩니다. main 에 바로 올리지 않습니다.
- 📜 서버 API 를 바꿀 때는 **규격 문서부터** 고치고 코드를 맞춥니다.
- ✍️ 커밋 메시지는 `feat(order-service): …` · `fix(…)` · `docs(…)` 처럼 씁니다.
- 📮 다른 팀 서비스에 필요한 게 생기면 **요청서**로 남깁니다.
<!-- 문의 채널이 정해지면 여기에 한 줄: - 문의: (채널 링크) -->

## 👥 팀

<!-- [사진 자리 5] 팀 사진(선택) — profile/images/team.png 를 올린 뒤 아래 줄의 주석을 푼다 -->
<!-- <p align="center"><img src="https://raw.githubusercontent.com/code-and-pick/.github/main/profile/images/team.png" width="820" alt="팀 사진"></p> -->

### 비즈니스 로직

| 이름 | 담당 |
|---|---|
| 배희지 | Commerce |
| 오화실 | SCM |
| 윤서영 | Delivery, TMS, MFC·DC 규모 |
| 이유현 | MFC |
| 이종근 | WMS |
| 전소영 | OMS |

### 개발

<table>
<tr><th width="80">이름</th><th>담당</th></tr>
<tr><td align="center">배희지</td><td>플랫폼(로그인·인증, 인사, 승인, API 게이트웨이, 공통 라이브러리, LAN 배포)과 커머스·주문·결제·검색 서비스, 고객 앱, RAG</td></tr>
<tr><td align="center">오화실</td><td>AI 상담(RAG): 운영자·고객 상담 서비스, 지식 색인과 평가</td></tr>
<tr><td align="center">윤서영</td><td>라스트마일 배송(배송 지역·배차·배송·추적·라이더) 서비스, 라이더 앱·라이더 백오피스 웹, CDC(중앙 물류센터) 서비스, MFC 시뮬레이터</td></tr>
<tr><td align="center">이유현</td><td>MFC 서비스(재고·피킹/포장·입고·작업 배정·위치·품질), MFC 앱, MFC 백오피스 웹</td></tr>
<tr><td align="center">이종근</td><td>백오피스 서버(backoffice-bff)·상담/사건 서비스, 통합·인사 백오피스 웹, 웹 공통 코드, Vault</td></tr>
<tr><td align="center">전소영</td><td>AI 상담(RAG): 운영자·고객 상담 서비스, 지식 색인과 평가</td></tr>
</table>