# GitHub 프로젝트 매뉴얼 (TEAM 10)

## 목차
- [Why?](#why)
- [기본 운영 원칙](#기본-운영-원칙)
- [섹션별 설명](#섹션별-설명)
  - [칸반 보드](#칸반-보드)
  - [로드맵](#로드맵)
  - [문서화 영역](#문서화-영역)
- [Epic 이슈 운영](#epic-이슈-운영)
- [서브 이슈 운영](#서브-이슈-운영)
- [필수 필드 & 라벨 규칙](#필수-필드--라벨-규칙)
- [완료 처리 규칙](#완료-처리-규칙)

---

## Why?

- GitHub Projects 사용 방식을 팀 합의를 통해 통일하여  
  **작업자 / 진행 상황 / 우선순위**를 한눈에 파악하기 위함입니다.
- 각자가 임의로 작업을 생성·진행하는 것이 아니라,  
  **Epic → Sub-issue → Sprint** 흐름에 따라  
  지금 필요한 일을 명확하게 선택하고 완료를 표시하기 위함입니다.

---

## 기본 운영 원칙

- 모든 기능 개발은 **Epic 이슈를 기준으로 진행**합니다.
- Epic 없는 단일 작업은 허용하지 않습니다.
- Milestone은 사용하지 않습니다.
- Sprint는 **2주 단위**로 운영하며,  
  **Project Field `Sprint`로만 관리**합니다.
- GitHub Project가 **작업 관리의 단일 기준(Single Source of Truth)** 입니다.

---

## 섹션별 설명

### 칸반 보드

<img width="1432" height="579" alt="스크린샷 2026-01-07 오후 8 23 22" src="https://github.com/user-attachments/assets/2bfbd953-948b-48ae-ae2c-2c999b2f2f17" />

- Epic 및 Sub-issue의 **현재 진행 상태(Status)** 를 관리하는 영역입니다.
- 보드는 기본적으로 `Status` 필드를 기준으로 구성됩니다.

#### Status 구성
- `Sprint-Backlog-Todo`
  - 아직 시작하지 않은 작업
- `Sprint-Backlog-In-Progress`
  - 현재 작업 중인 이슈
- `Sprint-Backlog-Done`
  - 작업이 완료된 이슈



---

### 로드맵

<img width="1047" height="573" alt="스크린샷 2026-01-07 오후 8 24 24" src="https://github.com/user-attachments/assets/58eb232a-9ea6-44c3-a60a-9e4aeeac020b" />

- Epic 이슈의 진행 상황을 **시간 흐름 관점**에서 확인하는 화면입니다.
- Epic 단위로만 관리하며, Sub-issue는 표시 대상이 아닙니다.
- 스프린트별 목표 확인 및 회고 자료로 활용합니다.

---

## Epic 이슈 운영

> Epic은 “하나의 명확한 목표”를 의미합니다.

### Epic 생성 규칙
- 하나의 Epic은 **하나의 사용자 가치 또는 기능 목표**를 가집니다.
- Epic은 반드시 하나 이상의 Sub-issue를 포함해야 합니다.

### Epic 생성 절차

- 당장 설계 주차까지는 안쓰셔도 되지만 구현 단계부터는 사용하시면 좋을 것 같습니다.

1. `Sprint-Backlog-Epic` 영역에서 **+ Add item** 클릭  
<img width="360" height="568" alt="스크린샷 2026-01-07 오후 8 27 28" src="https://github.com/user-attachments/assets/83797ef2-f0b6-43ad-bf83-10542e66c5a4" />

2. 제목 작성 후 **Create new issue** 클릭  

<img width="441" height="193" alt="스크린샷 2026-01-07 오후 8 30 25" src="https://github.com/user-attachments/assets/e5dca1df-5de2-440b-9537-c5594e0ebf56" />

3. Epic 템플릿 선택  

<img width="902" height="488" alt="스크린샷 2026-01-07 오후 8 35 15" src="https://github.com/user-attachments/assets/7620d53d-43fe-4ef4-808f-5c1cc340daba" />


4. 아래 항목을 반드시 작성합니다.
   - 목표 설명
   - Assignee
   - Labels
   - Projects에 들어있는 모든 필드

---

## 서브 이슈 운영

> Sub-issue는 “실제로 수행하는 최소 작업 단위”입니다.

### 서브 이슈 작성 기준
- 더 이상 쪼갤 수 없는 작업 단위여야 합니다.
- 하나의 Sub-issue는 **하나의 담당자**를 가집니다.
- 반드시 하나의 Epic에 속해야 합니다.

### 서브 이슈 생성 절차

1. Epic 이슈 상세 페이지에서 **Create sub-issue** 클릭  

2. Blank Issue 선택  

3. 아래 항목을 반드시 지정합니다.
   - 목표 설명
   - Assignee
   - Labels
   - Projects에 들어있는 모든 필드
4. `Sprint-Backlog-Todo`로 이동하여 작업을 시작합니다.  

<img width="706" height="308" alt="스크린샷 2026-01-07 오후 8 38 09" src="https://github.com/user-attachments/assets/e2ff90f9-52bc-4bb8-84f7-84240677bf47" />

---

## 필수 필드 & 라벨 규칙

### Project Field (필수)

| 필드 | 설명 |
|---|---|
| Status | 작업 진행 상태 |
| Sprint | 2주 단위 스프린트 |
| Part | 담당 파트 (Backend / Frontend / AI / Cloud / All) |
| Priority | 작업 우선순위 |
| Sub-issues progress | Epic 진행률 확인 |

> 위 필드는 **모든 Epic / Sub-issue에 반드시 설정**합니다.

---

### Label 사용 규칙 (보조 정보)

#### help:*
- `help:blocked` : 작업 진행이 막힌 경우
- `help:question` : 질문이 필요한 경우
- `help:review` : 리뷰 요청 시

#### part:*
- `part:backend`
- `part:frontend`
- `part:ai`
- `part:cloud`
- `part:all`

> **주의**  
> Part는 Project Field가 기준이며,  
> Label은 검색·커뮤니케이션 보조 용도로만 사용합니다.

---

## 완료 처리 규칙

> 이슈 완료 처리는 반드시 **두 단계**로 진행합니다.

1. 작업이 완료되면 **Issue Close**를 수행합니다.
2. Project에서 Status를 `Sprint-Backlog-Done`으로 이동합니다.

같은 작업을 두 번 하는 느낌이라 비효율적으로 느끼실 수 있겠지만, 이슈 트래킹 및 관리를 위해 이렇게 사용합니다. 이슈 완료 처리를 눌러야 Epic 에서 진척도가 올라갑니다.

## 데일리 스크럼 자동 업데이트 사용 가이드
이 자동화는 데일리-스크럼 라벨이 붙은 이슈에서만 동작합니다.

EX)

[오늘 할 일]
- 추천 API 스키마 확정
- 벡터 DB 필터링 조건 정리

[예상되는 이슈]
- 스키마 변경이 잦아질 가능성
- 일정 지연 우려

[작일 회고]
- 전처리 파이프라인 분리로 구조가 명확해짐

### WillDo 및 TBD 부분 
ex)
/willdo 무엇을 | 목표/목적 | 언제까지

