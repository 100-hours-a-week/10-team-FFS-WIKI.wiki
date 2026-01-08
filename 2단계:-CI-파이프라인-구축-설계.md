## CI 파이프라인 구축

> 본 문서는 서비스의 CI 파이프라인 도입 배경부터  
> 도구 선택, 브랜치 전략, 파이프라인 구조 및 설정 명세까지를 정리한 문서이다.

---

### 1. CI 도입 배경 및 목적

- 기존 개발/통합 과정의 문제점
  - 현재 서비스는 초기 MVP를 빠르게 출시하여 사용자 반응을 확인하는 것을 목표로, 빅뱅(Big Bang) 배포 방식을 선택하였다.
  - 기능 개발 이후 수동으로 빌드 및 테스트를 진행하고, 일정 시점에 한 번에 배포하는 방식으로 운영한다.
  - 기능 수가 증가하고 개발 주기가 짧아지면서, 코드 통합 시점에 오류가 한꺼번에 발생하거나 빌드 및 테스트 누락으로 인한 불안정성이 증가한다.
  - 특히 여러 기능이 동시에 병합될 경우, 문제를 사전에 발견하지 못하고 배포 직전에 확인하게 되어 수정 비용이 커지는 한계가 있다.

- CI 도입이 필요한 이유
  - 초기에는 빠른 개발과 단순한 배포가 중요했으나, 서비스가 확장되면서 코드 변경 사항을 보다 신뢰성 있게 통합할 수 있는 자동화된 검증 과정의 필요성이 커졌다.
  - 이에 따라 코드가 저장소에 반영되는 시점마다 자동으로 빌드 및 테스트를 수행하여 문제를 조기에 발견하고, 기능 단위로 안정성을 확보하기 위해 CI 도입을 결정하였다.

- CI를 통해 기대하는 효과

| 항목 | 기대 효과 |
| --- | --- |
| 코드 안정성 | 통합 단계에서 발생하는 오류 사전 차단 |
| 품질 관리 | 일관된 빌드·테스트 환경 제공 |
| 개발 효율 | 반복적인 검증 작업 자동화 |
| 협업 효율 | 변경 사항에 대한 즉각적인 검증 피드백 |
| 확장성 | 향후 CD 도입을 위한 기반 마련 |

---

### 2. CI 도구 선택

- 후보 도구 간단 비교

| 비교 기준 | GitHub Actions | GitLab CI | Jenkins |
| --- | --- | --- | --- |
| 도입 및 초기 설정 | GitHub 저장소에 워크플로우 파일만 추가하면 바로 사용 가능 | GitLab 저장소에 `.gitlab-ci.yml` 추가로 즉시 사용 가능 | 서버 설치 및 초기 설정 필요 |
| 운영 방식 | SaaS 기반<br>(GitHub가 Runner 관리) | SaaS 기반<br>(GitLab이 Runner 관리) | Self-hosted 중심<br>(사용자가 직접 운영) |
| 파이프라인 구성 방식 | YAML 기반, Job/Step 구조가 단순 | YAML 기반, Stage 개념이 명확 | UI + 스크립트 기반, 자유도 높음 |
| Git 저장소 결합도 | GitHub와 완전 통합 | GitLab과 완전 통합 | 저장소와 분리된 외부 CI |
| 실행 성능 / 병렬 처리 | 병렬 실행 및 캐시 지원 | 병렬 실행 및 캐시 지원 | 구성에 따라 자유롭게 설정 |
| 비용 구조 | public: 무제한<br>private: 월 2,000분 무료 | public: 무제한<br>private: 월 400분 무료 | 도구 자체 무료<br>인프라 비용 발생 

- 최종 선택한 CI 도구와 선택 이유

  - 코드 관리를 GitHub 저장소 기반으로 진행하고 있어, 저장소 이벤트와 CI가 자연스럽게 연동된다.
  - 별도의 CI 서버 구축 없이 워크플로우 파일 추가만으로 CI 파이프라인을 빠르게 구성할 수 있다.
  - Pull Request 단위로 빌드 및 테스트 결과를 확인할 수 있어, 코드 리뷰 과정에서 변경 사항의 안정성을 즉시 검증할 수 있다.
  - 공개 저장소의 경우 CI 실행 시간이 무제한으로 제공되며, 별도의 인프라 비용이 발생하지 않아 비용 부담이 적다.
  - 초기 프로젝트 단계에서 빠른 개발과 반복적인 검증에 집중하기에 적합한 구조이다.

---

### 3. 브랜치 전략 및 CI 트리거

- 브랜치 구조

| 브랜치 | 역할 |
| --- | --- |
| `main` | 실제 배포 가능한 안정 버전 유지 |
| `dev` | 기능 개발 및 통합 테스트를 위한 개발 브랜치 |

- 개발이 완료된 코드는 `dev` 브랜치로 병합되며, 충분히 검증된 코드만 `main` 브랜치에 반영하여 배포 안정성을 확보한다.

- CI 실행 조건

**Push 이벤트**
- feature/* → dev (push) → CI 실행
- `dev` 브랜치에 push 시 CI 실행
- 목적: 개발 단계에서 빌드 및 테스트 오류 조기 검증

**Pull Request 이벤트**
- dev → main (PR) → CI 실행 → 통과 시 merge
- 배포 전 단계에서 최종 안정성 검증
- CI 통과 시에만 병합 가능

- CI 미통과 PR 제한 정책 및 적용 방식
    - 본 프로젝트에서는 브랜치의 역할에 따라 병합 조건의 강도를 다르게 설정하였다.
    - **`dev` 브랜치**
        - CI 통과 필수
        - Pull Request(PR)를 통한 병합 필수
        - 직접 push 제한
    - **`main` 브랜치**
        - CI 통과 필수
        - Pull Request(PR) 필수
        - 최소 1명 이상의 리뷰 승인 필수
        - 직접 push 제한
    - 이를 통해 개발 단계의 통합 안정성과 운영 환경 반영 전 최종 품질 검증을 모두 확보한다.
- 제한 방식
    - 이 정책은 GitHub**의** Branch Protection Rules(브랜치 보호 규칙)을 사용해 적용한다.
    - Branch Protection Rules를 통해 특정 브랜치(`dev`, `main`)에 대해
        - CI 통과 여부
        - Pull Request 병합 강제
        - 리뷰 승인 수
        - 직접 push 제한
            
            등의 병합 조건을 설정한다.

---

### 4. CI 파이프라인 구조

- 파이프라인 전체 흐름

| No. | 단계 | 주요 내용 | 설계 목적 |
| --- | --- | --- | --- |
| 1 | CI 트리거 감지 | 작업 브랜치 → `dev` PR 생성 시 CI 실행<br>`dev` or `hotfix` → `main` PR 생성 시 CI 실행 | 의미 있는 코드 변경 시점에만 자동 검증을 수행하여 불필요한 CI 실행 최소화 |
| 2 | 소스 코드 체크아웃 | 이벤트가 발생한 커밋 기준 소스 코드 가져오기 | 모든 검증을 동일한 코드 상태에서 수행하여 환경 차이로 인한 오류 방지 |
| 3 | 실행 환경 및 의존성 설정 | 런타임 및 의존성 설치<br>CI 전용 환경 변수 설정 | 환경 설정 문제와 코드 로직 문제를 명확히 분리 |
| 4 | 정적 분석 | Lint 및 코드 스타일 검사<br>잠재적 오류 및 코드 품질 이슈 사전 탐지 | 실행 이전 단계에서 코드 품질 문제를 조기에 발견하여, 런타임 오류 및 유지보수 비용을 감소 |
| 5 | 빌드 검증 | 컴파일 및 패키징 수행<br>의존성 충돌 여부 확인 | 실행 불가능한 코드가 통합되는 것을 사전에 차단 |
| 6 | 테스트 실행 | 테스트 자동 실행<br>회귀 버그 조기 발견 | 기능 정상 동작 여부를 자동으로 검증하고, 테스트 실패 시 병합 제한 |
| 7 | 결과 판단 | 각 단계 결과 종합<br>CI 통과/실패 결정 | 코드 변경 사항의 통합 가능 여부를 명확히 판단 |
| 8 | 산출물 저장 | 검증된 빌드 결과를 아티팩트로 저장 | 이후 배포(CD) 단계 및 문제 추적을 위한 기준 확보 |


> 📌 CI 파이프라인 다이어그램
<img width="121" height="649" alt="image (2)" src="https://github.com/user-attachments/assets/62538366-f921-4b47-a900-79802c7ee49c" />

---

### 5. CI 설정 및 실행 명세

#### Backend CI (GitHub Actions)

```yaml

on:
  push:
    branches: [ dev ]
  pull_request:
    branches: [ main ]

jobs:
  backend-ci:
    runs-on: ubuntu-latest

    # 실행 환경 및 의존성 설정 (MySQL)
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: ci_db
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=5

    env:
      SPRING_PROFILES_ACTIVE: ci
      DB_URL: jdbc:mysql://localhost:3306/ci_db
      DB_USERNAME: root
      DB_PASSWORD: root

    steps:
      # CI 트리거 감지 → 자동 실행

      # 소스 코드 체크아웃
      - name: Checkout source code
        uses: actions/checkout@v4

      # 실행 환경 및 의존성 설정
      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
          
      # 성능 개선
      - name: Cache Gradle packages
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-

      - name: Grant execute permission
        run: chmod +x gradlew

      # 빌드 검증
      - name: Build
        run: ./gradlew clean build -x test

      # 테스트 실행
      - name: Run tests
        run: ./gradlew test --parallel

      # 산출물 저장 (Artifact)
			- name: Upload build artifact (main)
			  if: github.ref == 'refs/heads/main'
			  uses: actions/upload-artifact@v4
			  with:
			    name: backend-jar-main
			    path: build/libs/*.jar
			    retention-days: 90  # main은 90일 보관
			
			- name: Upload build artifact (dev)
			  if: github.ref == 'refs/heads/dev'
			  uses: actions/upload-artifact@v4
			  with:
			    name: backend-jar-dev
			    path: build/libs/*.jar
			    retention-days: 7  # dev는 7일 보관

```

#### Frontend CI (GitHub Actions)

```yaml
name: Frontend CI

on:
  push:
    branches: [ dev ]
  pull_request:
    branches: [ main ]

jobs:
  frontend-ci:
    runs-on: ubuntu-latest

    steps:
      # CI 트리거 감지 → 자동 실행

      # 소스 코드 체크아웃
      - name: Checkout source code
        uses: actions/checkout@v4

      # 실행 환경 및 의존성 설정
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      # 빌드 검증
      - name: Build
        run: npm run build

      # 테스트 실행 (있는 경우)
      - name: Run tests
        run: npm test -- --watch=false

		# 산출물 저장 (Artifact)
		- name: Upload build artifact (main)
		  if: github.base_ref == 'main'
		  uses: actions/upload-artifact@v4
		  with:
		    name: frontend-build-main-${{ github.sha }}
		    path: build/
		    retention-days: 90
		
		# 산출물 저장 (Artifact)
		- name: Upload build artifact (dev)
		  if: github.base_ref == 'dev'
		  uses: actions/upload-artifact@v4
		  with:
		    name: frontend-build-dev-${{ github.sha }}
		    path: build/
		    retention-days: 7
```
```yaml
name: AI CI

on:
  pull_request:
    branches:
      - dev
      - main

jobs:
  ai-backend-ci:
    runs-on: ubuntu-latest
    
    env:
      PYTHONUNBUFFERED: 1
      ENVIRONMENT: ci
    
    steps:
      # 1. 소스 코드 체크아웃
      - name: Checkout source code
        uses: actions/checkout@v4
      
      # 2. Python 환경 설정
      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      # 3. 의존성 캐싱
      - name: Cache pip packages
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-
      
      # 4. 의존성 설치
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      
      # 5. 코드 품질 검사
      - name: Lint with flake8
        run: |
          pip install flake8
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
        continue-on-error: true
      
      # 6. 테스트 실행
      - name: Run tests
        run: |
          pip install pytest pytest-asyncio httpx
          pytest tests/ -v
```

- 성공 / 실패 기준

#### CI 통과 조건
- **Backend job**
  - MySQL 준비 완료
  - Gradle build 성공
  - 테스트 성공
  - Artifact 업로드 성공
- **Frontend job**
  - `npm ci` 성공
  - Build 성공
  - 테스트 성공
  - Artifact 업로드 성공
- **AI job**
  - Python 환경 설정 성공
  - 의존성 설치 성공
  - 테스트 성공

#### CI 실패 조건
- 어느 step이든 **exit code가 0이 아닐 경우 실패**
- 주요 실패 포인트
  - MySQL health check 실패
  - Gradle build / test 실패
  - `npm ci` 실패
  - React build 실패
  - 테스트 실패

---

### 6. CI 결과 활용 방안

- **CI 결과 알림 연계**
    - CI 실행 결과를 즉시 공유하기 위해 GitHub Actions와 Discord Webhook을 연계하였다.
    - 빌드 또는 테스트 실패가 발생한 경우에만 Discord 채널로 알림을 전송하여,
      Pull Request 병합 이전에 문제를 신속하게 인지하고 대응할 수 있도록 구성하였다.

---

### 7. 현재 단계에서의 한계와 고려 사항

- 본 CI 파이프라인은 MVP 이후 기능 확장이 시작되는 시점에 맞춰,
  코드 통합 안정성과 개발 속도의 균형을 목표로 설계되었다.

- **현재 CI 설계의 한계**
    - 단위 테스트 중심의 검증 구조로 구성되어 있다.
        - 통합 테스트나 성능 테스트를 포함할 경우 검증 범위는 확장될 수 있으나,
          CI 실행 시간이 증가하여 개발 피드백 속도가 저하될 수 있어
          현 단계에서는 해당 테스트를 제외하였다.
    - 코드 검증 단계에 집중하고 있으며, 배포 자동화(CD)는 포함하지 않았다.
        - 배포는 수동으로 진행하여 배포 과정에 대한 제어권을 유지하고,
          CI 안정성을 우선적으로 확보하는 것을 목표로 하였다.

---

### 8. CI 도입 효과 및 향후 개선

- **도입 효과**
    - 모든 코드 변경 사항이 동일한 빌드 및 테스트 과정을 거치도록 하여,
      통합 단계에서 발생할 수 있는 오류를 사전에 방지할 수 있었다.
    - PR 단위의 자동 검증을 통해 협업 과정에서 코드 안정성에 대한 신뢰도가 향상되었다.
    - 잦은 배포와 기능 확장 상황에서도 안정적인 코드베이스를 유지할 수 있는 기반을 마련하였다.

- **향후 확장 방향**
    - 서비스 규모 및 개발 인원이 증가할 경우, 다음과 같은 확장을 고려할 수 있다.

    | 구분 | 개선 방향 | 기대 효과 |
    | --- | --- | --- |
    | **CD 파이프라인 연계** | CI 통과 산출물을 기준으로 자동 배포 연계 | 배포 안정성 및 배포 속도 향상 |
    | **테스트 범위 확장** | 통합 테스트, API 테스트 단계적 추가 | 검증 수준 강화 및 회귀 오류 감소 |
    | **모니터링·알림 고도화** | 빌드 결과 기반 실시간 알림 및 후속 작업 자동화 | 장애 인지 속도 향상 및 운영 효율 개선 |

    - 향후 CI 파이프라인은 배포, 테스트, 모니터링과 유기적으로 연계되어
      개발·운영 전반의 자동화를 강화하는 방향으로 확장될 수 있다.
