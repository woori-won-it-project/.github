<div align="center">

<img src="images/sona-logo.svg" alt="SONA" width="220"/>

### 보험 상품설명서, 출시 전에 소비자의 오해를 먼저 찾습니다

**[www.woorisona.site](https://www.woorisona.site)** · A반 1팀 (5명)

![기간](https://img.shields.io/badge/기간-2026.11.23%20%7E%202026.12.10-555?style=flat-square) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![pgvector](https://img.shields.io/badge/PostgreSQL_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

</div>

## 한눈에 보기

- **문제**: 소비자는 상품설명서를 잘못 이해한 채 가입하고, 그 오해는 분쟁으로 이어집니다.
- **해결**: 실제 분쟁사례로 확인 문항을 만들고, 가상 소비자 81명이 설명서를 읽고 답하게 합니다.
- **결과**: 오해가 생기는 문장과 수정안을 찾고, 수정 전후 정답률을 다시 실험해 비교합니다.

| AI 질문 생성 | 페르소나 실험 (81명) | 테스트 | 설명서 수정 효과 |
| :---: | :---: | :---: | :---: |
| **약 13분 → 3분 10초** | **5분 33초 → 평균 약 2분** | **FE 917건 · BE 556건** | **오답 155 → 102개** |
| GPT 호출 157회 이상 → 98회 | 동시 실행 4 → 8 | 라인 80.23% · 80.97% | 평균 이해도 65.9 → 72.1점 (시연 1회) |

시연 영상: [확인 필요]

## 왜 만들었나

2025년 보험 민원은 **62,937건**입니다. 전체 금융민원의 **49%** 를 차지합니다.
보험사 담당자에게는 출시 전에 "소비자가 이 문장을 어떻게 읽을지" 확인할 방법이 필요했습니다.

<sub>출처: 금융감독원 「2025년 금융민원 및 금융상담 등 동향」 (2026.04)</sub>

## 어떻게 동작하나

<img src="images/p14-five-steps.png" alt="SONA 검수 5단계" width="100%"/>

| 단계 | 하는 일 |
| :-- | :-- |
| 1. 문서 등록 | 담당자가 약관과 상품설명서 PDF를 올립니다. |
| 2. 질문 생성 | 비슷한 금감원 분쟁사례를 찾아 확인 문항을 만듭니다. 담당자가 문항과 정답을 승인합니다. |
| 3. 페르소나 실험 | 가상 소비자가 설명서를 읽고, 일부만 기억한 채 문항에 답합니다. |
| 4. 분석 리포트 | 문항별 정답률과 오답 원인, 오해가 몰린 문장을 보여 줍니다. |
| 5. 수정 제안·재실험 | AI가 문장 수정안을 제안합니다. 수정본을 올리면 같은 조건으로 다시 실험해 전후를 비교합니다. |

<table>
<tr>
<td width="33%"><img src="images/p22-screen.png" alt="문항 승인 화면"/><br/><sub>문항 승인</sub></td>
<td width="33%"><img src="images/p25-screen.png" alt="분석 리포트 화면"/><br/><sub>분석 리포트</sub></td>
<td width="33%"><img src="images/p33-screen.png" alt="수정 전후 비교 화면"/><br/><sub>수정 전후 비교 (화면 속 수치는 예시 실행 결과)</sub></td>
</tr>
</table>

## 팀과 역할

| 이름 | 역할 | 담당 업무 |
| :-- | :-- | :-- |
| 김동하 [@andrewmh342-ops](https://github.com/andrewmh342-ops) | BE · AI | 페르소나 시뮬레이션, 채점 및 위험도 산출, 재실험 및 결과 비교 |
| 김예지 [@yezixx](https://github.com/yezixx) | BE · API | 핵심 API 설계·구현, 비동기·실패 복구 처리, 문항 생성 및 근거 검증 |
| 선예린 [@yelynn-dot](https://github.com/yelynn-dot) | 서비스 기획 · FE | 요구사항·기능 정의, 사용자 흐름 설계, FE 개발·시각화 |
| 엄지인 [@jiineom](https://github.com/jiineom) | 프로젝트 관리 · FE | 일정·WBS 관리, 산출물 관리, FE 개발·시각화 |
| 이승태 [@gffd94](https://github.com/gffd94) | 팀 운영 · Infra · AI | AWS·CI/CD 구축, 분쟁사례 기반 RAG, 검증 문항 생성 |

## 기술 스택과 아키텍처

| 영역 | 기술 |
| :-- | :-- |
| FE | React 19, Vite, React Router, TanStack Query, Tailwind CSS, Vitest |
| BE | Java 21, Spring Boot 3.5, Spring Data JPA, Flyway, RabbitMQ, Redis, Apache PDFBox |
| Infra | AWS (CloudFront, ALB, EC2, RDS PostgreSQL, S3, ECR, SSM Parameter Store), Docker Compose, GitHub Actions, Grafana Cloud |
| AI | OpenAI GPT, text-embedding-3-small, pgvector |

<img src="images/p36-architecture.png" alt="SONA 시스템 아키텍처" width="100%"/>

- **운영**: 앱 서버(EC2)는 ap-northeast-2a에서 1대로 운영합니다.
- **운영**: 데이터베이스는 RDS Multi-AZ(2a primary + 2c standby, 한 구역에 장애가 나면 다른 구역으로 전환)로 운영합니다.
- **설계**: 앱 서버를 2c에 1대 더 두는 확장 구조는 설계만 마쳤습니다.

## 핵심 기술

**1. 금감원 분쟁조정 사례 검색 (RAG)**
RAG(AI가 답하기 전에 관련 자료를 먼저 찾아 근거로 쓰는 방식)로 비슷한 분쟁사례를 찾습니다.
금감원 분쟁조정 사례를 text-embedding-3-small(문장을 숫자 벡터로 바꾸는 모델)로 변환해 pgvector(벡터 검색용 PostgreSQL 확장)에 저장합니다.
검색 점수는 의미가 비슷한 정도 70%와 같은 용어가 나오는 정도 30%를 합쳐 매깁니다.

**2. 공개 조사로 만든 가상 소비자 81명**
NVIDIA Nemotron-Personas-Korea(한국 인구 분포를 따른 합성 인물 데이터)에서 인물을 가져왔습니다.
나이대·가구 형태·금융지식 수준을 조합한 27유형마다 3명씩, 모두 81명입니다.
꼼꼼함·기억력·금융지식에는 보험연구원(2019) 보험 소비자 조사, 한국은행·금융감독원 「2024 전국민 금융이해력 조사」 수치를 반영했습니다.

**3. 분쟁사례 기반 검증 문항 생성과 품질 검증**
설명서 전체 대신 분쟁이 자주 생기는 구간을 코드로 먼저 고릅니다.
고른 구간마다 GPT가 문항을 만들고, 품질 검사와 찍기 검사(설명서를 읽지 않고도 맞힐 수 있는 문항 걸러내기)를 거칩니다.
마지막으로 담당자가 문항과 정답을 승인합니다.

**4. 오래 걸리는 AI 작업을 끊기지 않게**
분석과 실험은 RabbitMQ(작업을 줄 세워 차례로 처리하는 메시지 큐)로 화면 요청과 분리해 처리합니다.
DB Lease(작업마다 누가 언제까지 맡았는지 DB에 기록하는 방식)로 서버가 멈춰도 작업을 다시 이어 갑니다.
Drain(서버를 내리기 전에 진행 중인 실험이 끝나길 기다리는 처리)으로 배포 중에도 실험을 보호합니다.

## 문제 해결 사례

| 문제 | 원인 | 해결 | 결과 |
| :-- | :-- | :-- | :-- |
| AI 질문 생성이 느림 | 약관 전체를 대상으로 질문 생성 | 주요 특약 구간을 13,000자 이내로 선별하고, 질문 생성을 최대 6개씩 동시 처리 | 약 13분 → **3분 10초**, GPT 호출 157회 이상 → **98회** (2026-12-02, 같은 상품요약서로 측정) |
| 81명 실험이 오래 걸림 | 페르소나를 동시에 4명씩만 처리 | 동시 실행 4 → 8, 실험이 겹치면 실험별로 번갈아 처리 | 5분 33초 → **평균 약 2분** |
| 표 안 글자가 빠짐 | 줄 단위로 읽어 표의 열 경계가 사라져, 다른 조건의 금액이 한 줄로 섞임 | PDFBox 좌표 기반 추출 | 상품요약서 3종 129쪽, 글자 누락 **0쪽** |
| 분석 중 타임아웃 | 오래 걸리는 분석을 요청 한 번으로 처리 | RabbitMQ 비동기 처리 + 상태 조회 | 화면을 떠나도 분석이 계속됨 |
| 배포 때 실험이 끊김 | 서버가 진행 중인 실험을 기다리지 않고 종료 | Drain 적용 | 실제 배포 로그 기준 종료 대기 **71초** |

※ 운영 확인 (2026-12-05 ~ 12-08, Grafana): 문서 분석 43건 평균 약 3분·최대 5분, 실험 46건 평균 약 2분·최대 3분, 모두 실패 0건

<img src="images/p54-drain.png" alt="배포 중 실험 보호(Drain)" width="100%"/>

## 품질

| 구분 | 도구 | 결과 |
| :-- | :-- | :-- |
| FE 단위 테스트 | Vitest | 917건 · 라인 80.23% · 분기 71.93% |
| BE 단위 테스트 | JUnit 5 | 556건 · 라인 80.97% · 분기 67.80% |
| 통합 테스트 | - | 228건 |
| 시스템 테스트 | - | 1차 63건 · 2차 10건 개선 |

## 협업

- **AI Convention**: AI 도구가 같은 규칙으로 일하도록 AGENTS.md(작업 규칙)·SPEC.md(설계 결정)·README.md(실행 방법)를 둡니다. 확정 결정은 44건입니다.
- **작업 흐름**: Issue 생성 → 브랜치 작업 → PR(변경사항·테스트 결과 공유) → dev 병합.
- **회의**: 기획 회의 8회, 주간 회의 4회, 스크럼 3회, 임시 회의 3회.

## 성과, 한계, 향후 계획

<img src="images/p78-results.png" alt="SONA 성과" width="100%"/>

**성과**
- **사전 검수 체계 구축**: 실제 금융분쟁사례를 바탕으로 잠재적 오해 요소를 찾습니다.
- **개선 효과 정량화**: 가상 고객 실험으로 설명서 수정 전후를 비교합니다.
- **AI 페르소나 시뮬레이션 구현**: LLM으로 고객별 정보 인지·기억·응답 과정을 구현했습니다.
- **대규모 작업의 비동기 처리**: 메시지 큐로 오래 걸리는 AI 작업을 분리하고 실패를 복구합니다.
- **배포·운영 자동화**: CI/CD, 실시간 모니터링, 자동 롤백을 갖췄습니다.

**기대효과**

| 대상 | 효과 |
| :-- | :-- |
| 보험사 검수자 | 오해 조항과 원인을 파악해 검수 효율이 높아집니다. |
| 보험 고객 | 놓치기 쉬운 제한 사항을 확인해 상품 이해도가 높아집니다. |
| 금융소비자 보호 | 설명 부족에 따른 오해를 줄여 민원·분쟁을 예방합니다. |

**한계**
1. 공개 사례 중심의 제한된 데이터
2. LLM 응답의 변동성
3. 신규 분쟁 유형 탐지의 한계
4. 실제 분쟁 감소 효과 미검증

**향후 계획**
- **민원·분쟁 데이터 확장**: 금융회사 내부 민원·분쟁 데이터로 카드·대출 등 상품별 오해 패턴을 반영합니다.
- **실제 소비자와 비교**: 같은 설명서·질문으로 실제 응답과 비교해 정답률과 오해 패턴을 확인합니다.
- **실무 적용 후 검증**: 기존 검수 절차에 적용한 뒤 검수 시간과 민원 감소를 측정합니다.

## 링크

| 자료 | 주소 |
| :-- | :-- |
| 서비스 | [www.woorisona.site](https://www.woorisona.site) |
| 시연 영상 | [확인 필요] |
| Frontend | [sona-front](https://github.com/woori-won-it-project/sona-front) |
| Server | [sona-server](https://github.com/woori-won-it-project/sona-server) |
