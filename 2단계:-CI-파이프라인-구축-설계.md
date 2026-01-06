## 2단계 CI 파이프라인 구축

> 본 문서는 서비스의 CI 파이프라인 도입 배경부터  
> 도구 선택, 브랜치 전략, 파이프라인 구조 및 설정 명세까지를 정리한 문서이다.

---

### 1. CI 도입 배경 및 목적

- 기존 개발/통합 과정의 문제점
  - 본 서비스는 초기 MVP를 빠르게 출시하여 사용자 반응을 확인하는 것을 목표로, 빅뱅(Big Bang) 배포 방식을 선택하였다.
  - 기능 개발 이후 수동으로 빌드 및 테스트를 진행하고, 일정 시점에 한 번에 배포하는 방식으로 운영하였다.
  - 기능 수가 증가하고 개발 주기가 짧아지면서, 코드 통합 시점에 오류가 한꺼번에 발생하거나 빌드 및 테스트 누락으로 인한 불안정성이 증가하였다.
  - 특히 여러 기능이 동시에 병합될 경우, 문제를 사전에 발견하지 못하고 배포 직전에 확인하게 되어 수정 비용이 커지는 한계가 있었다.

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

| 구분 | Jenkins | GitHub Actions | GitLab CI |
| --- | --- | --- | --- |
| 초기 설정 | CI 서버 구축 및 플러그인 설정 필요 | 별도 설치 없이 즉시 사용 가능 | GitLab 환경 필요 |
| 설정 방식 | Jenkinsfile (Groovy) | YAML 기반 | YAML 기반 |
| 저장소 연계 | 플러그인 기반 연동 | GitHub와 네이티브 통합 | GitLab과 네이티브 통합 |
| 협업 가시성 | 외부 대시보드 필요 | PR 내 빌드/테스트 결과 확인 | MR 내 결과 확인 |
| 운영/유지보수 | 서버 관리 부담 존재 | GitHub에서 인프라 관리 | GitLab에서 인프라 관리 |
| 프로젝트 적합성 | 대규모/복잡한 파이프라인 | 소·중규모 프로젝트에 적합 | GitLab 사용 시 적합 |

- 최종 선택한 CI 도구와 선택 이유

**1) 환경 관점**
- 본 프로젝트는 GitHub를 기반으로 소스 코드 관리 및 협업이 이루어지고 있어, 별도의 CI 서버 구축 없이 바로 연계 가능한 환경이 필요하였다.
- GitHub Actions는 저장소 내에서 즉시 CI 파이프라인을 구성할 수 있어 MVP 이후 빠른 자동화 도입에 적합하다.

**2) 협업 관점**
- Pull Request 단위로 빌드 및 테스트 결과를 확인할 수 있어 코드 리뷰 과정에서 변경 사항의 안정성을 즉시 검증할 수 있다.
- 이를 통해 검증된 코드만 통합되는 협업 흐름을 구성할 수 있다.

**3) 유지보수 관점**
- CI 인프라를 별도로 운영할 필요가 없고, GitHub에서 실행 환경을 관리하므로 운영 및 유지보수 부담이 낮다.
- YAML 기반 설정으로 파이프라인 구조를 명확히 관리할 수 있으며, 향후 CD 파이프라인 확장에도 용이하다.

---

### 3. 브랜치 전략 및 CI 트리거

- 브랜치 구조

| 브랜치 | 역할 |
| --- | --- |
| `main` | 실제 배포 가능한 안정 버전 유지 |
| `dev` | 기능 개발 및 통합 테스트를 위한 개발 브랜치 |
| `feature/*` | 개별 기능 단위 개발 브랜치 (임시 사용) |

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

---

### 4. CI 파이프라인 구조

- 파이프라인 전체 흐름

| No. | 단계 | 주요 내용 | 설계 목적 |
| --- | --- | --- | --- |
| 1 | CI 트리거 감지 | dev push / dev → main PR | 의미 있는 변경 시점에만 자동 검증 |
| 2 | 소스 코드 체크아웃 | 커밋 기준 코드 로드 | 환경 차이로 인한 오류 방지 |
| 3 | 실행 환경 설정 | 런타임·의존성 설치 | 환경 문제와 코드 문제 분리 |
| 4 | 빌드 검증 | 컴파일 및 패키징 | 실행 불가능한 코드 차단 |
| 5 | 테스트 실행 | 자동 테스트 수행 | 회귀 버그 조기 발견 |
| 6 | 결과 판단 | 성공/실패 결정 | 병합 가능 여부 판단 |
| 7 | 산출물 저장 | 아티팩트 업로드 | CD 및 추적 기준 확보 |

> 📌 CI 파이프라인 다이어그램
<img width="121" height="649" alt="image (2)" src="https://github.com/user-attachments/assets/62538366-f921-4b47-a900-79802c7ee49c" />

---

### 5. CI 설정 및 실행 명세

#### Backend CI (GitHub Actions)

```yaml
name: Backend CI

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
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar
          path: build/libs/*.jar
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
      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build
          path: build/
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

#### CI 실패 조건
- 어느 step이든 **exit code가 0이 아닐 경우 실패**
- 주요 실패 포인트
  - MySQL health check 실패
  - Gradle build / test 실패
  - `npm ci` 실패
  - React build 실패
  - 테스트 실패

---

### 6. 현재 단계에서의 한계와 고려 사항

- 본 CI 파이프라인은 MVP 이후 기능 확장이 시작되는 시점에 맞춰  
  **코드 통합 안정성 확보와 개발 속도의 균형**을 목표로 설계되었다.

- 현재 CI 설계의 한계

| 구분 | 내용 | 고려 사항 |
| --- | --- | --- |
| 테스트 범위 | 단위 테스트 중심 | 통합/성능 테스트 제외 |
| 실행 시간 | CI 속도 우선 | 피드백 지연 방지 |
| 배포 자동화 | CD 미포함 | 수동 배포 유지 |

- **단위 테스트 중심 구성**
  - 통합 테스트나 성능 테스트를 포함할 경우 검증 범위는 확장될 수 있다.
  - 그러나 CI 실행 시간이 증가하여 개발 피드백 속도가 저하될 수 있으므로,
  - 현 단계에서는 해당 테스트들을 제외하였다.

- **배포 자동화(CD) 미포함**
  - 현재 CI는 코드 검증 단계에 집중하고 있다.
  - 배포는 수동으로 진행하여 배포 과정에 대한 제어권을 유지하고,
  - CI 안정성을 우선적으로 확보하는 것을 목표로 하였다.

---

### 7. CI 도입 효과 및 향후 개선

#### 도입 효과 요약
- 모든 코드 변경 사항이 동일한 빌드 및 테스트 과정을 거치도록 하여  
  통합 단계에서의 오류를 사전에 방지할 수 있었다.
- 자동화된 검증 환경을 통해 개발자는 기능 개발에 집중할 수 있었으며,  
  PR 단위의 안정성 검증으로 협업 신뢰도가 향상되었다.
- 잦은 배포와 기능 확장 상황에서도 안정적인 코드베이스를 유지할 수 있는  
  기반을 마련하였다.

#### 향후 확장 방향

| 구분 | 개선 방향 | 기대 효과 |
| --- | --- | --- |
| **CD 파이프라인 연계** | CI 통과 산출물 기반 자동 배포 | 배포 안정성 및 속도 개선 |
| **테스트 범위 확장** | 통합 테스트, API 테스트 단계적 추가 | 검증 수준 강화 |
| **모니터링 및 알림 고도화** | 빌드 결과 실시간 알림 및 후속 작업 자동화 | 운영 효율 및 장애 대응 개선 |

- 향후 CI 파이프라인은 배포, 테스트, 모니터링과 유기적으로 연계되어  
  개발·운영 전반의 자동화를 강화하는 방향으로 확장될 수 있다.