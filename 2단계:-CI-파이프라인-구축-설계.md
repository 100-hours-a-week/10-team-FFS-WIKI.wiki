# 2단계

### 1. CI 도입 배경 및 목적

현재 저희는 빅뱅 배포를 통해 서비스를 출시하였습니다. 그 뒤, 사용자가 다수 유입되면서, 버그 수정과 새로운 기능 개발이 활발하게 진행되었습니다. 이에 따라 **코드 수정이 잦아지고, 여러 개발자의 작업이 동시다발적으로 병합**되는 상황이 반복되었습니다.

초기에는 테스트 코드가 작성되어 있었지만, 개발자 개인이 직접 실행해야 했기 때문에 병합 전 충분한 검증이 이루어지지 못했습니다. 코드 수정이 많아지면서 테스트 코드도 함께 증가했고, 매번 모든 테스트를 수동으로 실행하고 확인하는 것은 현실적으로 어려웠습니다. 그 결과, **병합 후에야 에러가 발견되거나, 다른 개발자의 코드와 충돌**하여
예상치 못한 문제가 발생하는 일이 잦아졌습니다.

이러한 문제의 근본 원인은 **코드 변경에 대한 검증 시스템이 없다는 것이였습니다.** 이를 해결하기 위해 CI를 도입하여, 코드 병합 시마다 **자동으로 빌드와 테스트를 수행**하는 시스템을 구축하고자 합니다. 이를 통해 병합 전에 문제를 조기에 발견하고, 안정적인 코드만 메인 브랜치에 통합되도록 하여 개발 안정성을 확보하고자 합니다.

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
| 도입 및 초기 설정 | GitHub 저장소에 워크플로우 파일만 추가하면 바로 사용 가능 | GitLab 저장소에 .gitlab-ci.yml 추가로 즉시 사용 가능 | 서버 설치 및 초기 설정 필요 |
| 운영 방식 | SaaS 기반 
(GitHub가 Runner 관리) | SaaS 기반 
(GitLab이 Runner 관리) | Self-hosted 중심 
(사용자가 직접 운영) |
| 파이프라인 구성 방식 | YAML 기반, Job/Step 구조가 단순 | YAML 기반, Stage 개념이 명확 | UI + 스크립트 기반, 자유도 높음 |
| Git 저장소 결합도 | GitHub와 완전 통합 | GitLab과 완전 통합 | 저장소와 분리된 외부 CI |
| 실행 성능 / 병렬 처리 | 병렬 실행 및 캐시 지원 | 병렬 실행 및 캐시 지원 | 구성에 따라 자유롭게 설정 |
| 비용 구조 | public: 무제한
private: 2,000분까지 무료 (월) | public: 무제한
private: 400분까지 무료 (월) | 도구 자체 무료, 
인프라 비용 발생 |
- 최종 선택한 CI 도구와 선택 이유
    - 코드 관리를 GitHub 저장소 기반으로 진행하고 있어, 저장소 이벤트와 CI가 자연스럽게 연동된다.
    - 별도의 CI 서버 구축 없이 워크플로우 파일 추가만으로 CI 파이프라인을 빠르게 구성할 수 있다.
    - Pull Request 단위로 빌드 및 테스트 결과를 확인할 수 있어, 코드 리뷰 과정에서 변경 사항의 안정성을 즉시 검증할 수 있다.
    - 공개 저장소의 경우 CI 실행 시간이 무제한으로 제공되며, 별도의 인프라 비용이 발생하지 않아 비용 부담이 적다.
    - 초기 프로젝트 단계에서 빠른 개발과 반복적인 검증에 집중하기에 적합한 구조이다.

---

### 3. 브랜치 전략 및 CI 트리거

- 브랜치 구조
    - 본 프로젝트는 초기 MVP 이후 기능 확장이 진행되는 단계로, 단순하면서도 안정적인 브랜치 전략을 채택하였다. 핵심 브랜치는 `main`과 `dev`로 구성한다.
        
        
        | 브랜치 | 역할 |
        | --- | --- |
        | main | 실제 운영 환경에 배포되는 안정 버전 브랜치
        항상 배포 가능한 상태를 유지하며, 직접 커밋 없이 PR을 통해서만 병합됨 |
        | dev | 기능 개발 결과를 통합하는 개발 브랜치
        feature, fix, refactor 브랜치가 병합되며 통합 테스트 및 검증 용도로 사용됨 |
        | hotfix/* | 운영 환경에서 발생한 긴급 장애 대응 브랜치
        main 브랜치에서 분기하여 수정 후 main과 dev에 모두 병합됨 |
        | feature/* | 새로운 기능을 개발하기 위한 기능 단위 브랜치
        개발 완료 후 dev 브랜치로 병합되며, 작업 완료 시 삭제됨 |
        | fix/* | 개발 과정에서 발견된 버그 수정 브랜치
        기능 변경 없이 오류를 수정하며, 수정 완료 후 dev 브랜치로 병합됨 |
        | refactor/* | 기능 변경 없이 코드 구조 개선 및 성능 최적화를 위한 브랜치
        가독성, 유지보수성 향상을 목적으로 하며 dev 브랜치로 병합됨 |
        | chore/* | 빌드 설정, 의존성 관리, 환경 설정 등 운영 및 개발 환경 정비용 브랜치
        서비스 로직과 직접적인 기능 변경은 포함하지 않음 |
        | test/* | 단위 테스트 및 테스트 코드 보강을 위한 브랜치
        테스트 커버리지 향상 및 검증 강화를 목적으로 하며 dev 브랜치로 병합됨 |
    - 개발이 완료된 코드는 `dev` 브랜치로 병합되며, 충분히 검증된 코드만을 선별해 `main` 브랜치에 반영함으로써 배포 안정성을 확보한다.
- CI 실행 조건
    - CI 파이프라인은 코드 변경이 발생하는 주요 시점마다 자동으로 실행되도록 구성하여, 통합 단계에서의 오류를 조기에 발견할 수 있도록 한다.
    - Pull Request (PR) 이벤트 → dev
        - 대상 브랜치: `dev`
        - 출발 브랜치:
            
            `feature/*`, `fix/*`, `refactor/*` 등 모든 작업 브랜치
            
        - 목적:
            - 기능 추가, 버그 수정 등 개발 단계 변경 사항 검증
            - 통합 전 빌드/테스트 오류 차단
        
        ```
        {feature | fix | refactor}/* → dev (PR) → CI 실행 → 통과 시 merge
        ```
        
    - Pull Request (PR) 이벤트 → main
        - 대상 브랜치: `main`
        - 출발 브랜치:
            
            `dev` 또는 긴급 상황 시 `hotfix/*`
            
        - 목적:
            - 운영 환경 반영 전 최종 안정성 검증
            - 배포 기준 코드 품질 보장
        
        ```
        dev → main (PR) → CI 실행 → 통과 시 merge
        ```
        
        ```
        hotfix/* → main (PR) → CI 실행 → 통과 시 merge
        ```
        
- CI 미통과 PR 제한 정책 및 적용 방식
    - 본 프로젝트에서는 브랜치의 역할에 따라 병합 조건의 강도를 다르게 설정하였다.
    - **`dev` 브랜치**
        - CI 통과 필수
        - Pull Request(PR)를 통한 병합 필수
        - **직접 push 제한**
    - **`main` 브랜치**
        - CI 통과 필수
        - Pull Request(PR) 필수
        - **최소 1명 이상의 리뷰 승인 필수**
        - **직접 push 제한**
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

- 파이프라인 전체 흐름 설명
    - 본 프로젝트의 CI 파이프라인은 코드 변경 사항이 저장소에 반영되는 시점부터, 빌드 및 테스트를 거쳐 산출물이 생성되기까지의 과정을 자동화한다.
    
    | No. | 단계 | 주요 내용 | 설계 목적 |
    | --- | --- | --- | --- |
    | 1 | CI 트리거 감지 | 작업 브랜치 → `dev` PR 생성 시 CI 실행
    `dev` or `hotfix` → main PR 생성 시 CI 실행 | 의미 있는 코드 변경 시점에만 자동 검증을 수행하여 불필요한 CI 실행 최소화 |
    | 2 | 소스 코드 체크아웃 | 이벤트가 발생한 커밋 기준 소스 코드 가져오기 | 모든 검증을 동일한 코드 상태에서 수행하여 환경 차이로 인한 오류 방지 |
    | 3 | 실행 환경 및 의존성 설정 | 런타임 및 의존성 설치
    CI 전용 환경 변수 설정 | 환경 설정 문제와 코드 로직 문제를 명확히 분리 |
    | 4 | 정적 분석 | Lint 및 코드 스타일 검사
    잠재적 오류 및 코드 품질 이슈 사전 탐지 | 실행 이전 단계에서 코드 품질 문제를 조기에 발견하여, 런타임 오류 및 유지보수 비용을 감소 |
    | 5 | 빌드 검증 | 컴파일 및 패키징 수행
    의존성 충돌 여부 확인 | 실행 불가능한 코드가 통합되는 것을 사전에 차단 |
    | 6 | 테스트 실행 | 테스트 자동 실행
    회귀 버그 조기 발견 | 기능 정상 동작 여부를 자동으로 검증하고, 테스트 실패 시 병합 제한 |
    | 7 | 결과 판단 | 각 단계 결과 종합
    CI 통과/실패 결정 | 코드 변경 사항의 통합 가능 여부를 명확히 판단 |
    | 8 | 산출물 저장 | 검증된 빌드 결과를 아티팩트로 저장 | 이후 배포(CD) 단계 및 문제 추적을 위한 기준 확보 |
- 추가 설명
    - 정적 분석 단계
        - Checkstyle : Java/Spring 정적 분석 도구로서, 코드 스타일 및 컨벤션을 검사한다
        - ESLint : JS/TS 정적 분석 도구로서, 문법, 스타일, 모범 사례를 검사한다
        - Flake8 : AI 정적 분석 도구로서,  PEP 8 스타일 가이드 준수 및 기본 문법을 검사한다
    - 산출물 저장 단계
        - dev (7일) :
            - 개발 브랜치는 빈번한 코드 변경과 테스트가 이루어지는 환경으로, 단기간의 검증 목적으로만 아티팩트가 필요합니다. 짧은 보관 기간을 설정하여 스토리지 비용을 절감하고, 최신 개발 빌드에만 집중할 수 있도록 합니다.
        - main (90일)
            - 프로덕션 배포 브랜치인 main은 실제 서비스에 배포되는 안정적인 코드를 담고 있어, 장기간 보관이 필요합니다. 배포 후 발생할 수 있는 문제 추적, 이전 버전으로의 롤백, 규정 준수를 위한 감사(audit) 목적으로 충분한 기간 동안 아티팩트를 보관합니다.

---

### 5. CI 설정 및 실행 명세

- CI 설정 파일 구조

```yaml
name: Backend CI

on:
  pull_request:
	  types: [opened, synchronize, reopened]
    branches:
      - dev
      - main

jobs:
  backend-ci:
    runs-on: ubuntu-latest
    
    # 실행 환경 및 의존성 설정 (MySQL)
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: ${{ secrets.DB_PASSWORD }}
          MYSQL_DATABASE: ${{ secrets.DB_NAME }}
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=5
    
    env:
      SPRING_PROFILES_ACTIVE: ci
      DB_URL: ${{ secrets.DB_URL }}
      DB_USERNAME: ${{ secrets.DB_USERNAME }}
      DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
    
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
      
      # 정적 분석 (Lint / Code Style 검사)
      - name: Run Checkstyle
        id: checkstyle
        run: ./gradlew checkstyleMain checkstyleTest
      
      # 빌드 검증
      - name: Build
        id: build
        run: ./gradlew clean build -x test
      
      # 테스트 실행
      - name: Run tests
        id: tests
        run: ./gradlew test --parallel
      
      # 산출물 저장 (Artifact) - main 브랜치로 가는 PR
      - name: Upload build artifact (main)
        if: github.base_ref == 'main'
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar-main-${{ github.event.pull_request.head.sha }}
          path: build/libs/*.jar
          retention-days: 90
      
      # 산출물 저장 (Artifact) - dev 브랜치로 가는 PR
      - name: Upload build artifact (dev)
        if: github.base_ref == 'dev'
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar-dev-${{ github.event.pull_request.head.sha }}
          path: build/libs/*.jar
          retention-days: 7
      
      # Discord 알림 (실패 시에만)
      - name: Send Discord notification on failure
        if: failure()
        uses: tsickert/discord-webhook@v5.3.0
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
          username: "Backend CI Bot"
          avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
          embed-title: "❌ Backend CI 실패"
          embed-description: |
            **PR:** ${{ github.event.pull_request.title }}
            **브랜치:** `${{ github.head_ref }}` → `${{ github.base_ref }}`
            **작성자:** ${{ github.event.pull_request.user.login }}
            
            **실패 단계:**
            • Checkstyle: ${{ steps.checkstyle.outcome }}
            • Build: ${{ steps.build.outcome }}
            • Tests: ${{ steps.tests.outcome }}
            
            [🔗 PR 보기](${{ github.event.pull_request.html_url }})
            [📋 CI 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
          embed-url: ${{ github.event.pull_request.html_url }}
          embed-color: 15158332
          embed-timestamp: ${{ github.event.pull_request.updated_at }}
```

```yaml
name: Frontend CI

on:
  pull_request:
	  types: [opened, synchronize, reopened]
    branches:
      - dev
      - main

jobs:
  frontend-ci:
    runs-on: ubuntu-latest
    
    # 환경 변수 (Secrets 사용)
    env:
      REACT_APP_API_URL: ${{ secrets.REACT_APP_API_URL }}
      REACT_APP_ENV: ci
    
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
        id: install
        run: npm ci
      
      # 정적 분석 (Lint)
      - name: Run ESLint
        id: lint
        run: npm run lint
      
      # 빌드 검증
      - name: Build
        id: build
        run: npm run build
      
      # 테스트 실행 (있는 경우)
      - name: Run tests
        id: tests
        run: npm test -- --watch=false
      
      # 산출물 저장 (Artifact) - main 브랜치로 가는 PR
      - name: Upload build artifact (main)
        if: github.base_ref == 'main'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build-main-${{ github.event.pull_request.head.sha }}
          path: build/
          retention-days: 90
      
      # 산출물 저장 (Artifact) - dev 브랜치로 가는 PR
      - name: Upload build artifact (dev)
        if: github.base_ref == 'dev'
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build-dev-${{ github.event.pull_request.head.sha }}
          path: build/
          retention-days: 7
      
      # Discord 알림 (실패 시에만)
      - name: Send Discord notification on failure
        if: failure()
        uses: tsickert/discord-webhook@v5.3.0
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
          username: "Frontend CI Bot"
          avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
          embed-title: "❌ Frontend CI 실패"
          embed-description: |
            **PR:** ${{ github.event.pull_request.title }}
            **브랜치:** `${{ github.head_ref }}` → `${{ github.base_ref }}`
            **작성자:** ${{ github.event.pull_request.user.login }}
            
            **실패 단계:**
            • Install: ${{ steps.install.outcome }}
            • ESLint: ${{ steps.lint.outcome }}
            • Build: ${{ steps.build.outcome }}
            • Tests: ${{ steps.tests.outcome }}
            
            [PR 보기](${{ github.event.pull_request.html_url }})
            [CI 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
          embed-url: ${{ github.event.pull_request.html_url }}
          embed-color: 15158332
          embed-timestamp: ${{ github.event.pull_request.updated_at }}
```

```yaml
# .github/workflows/ai-ci.yml
name: AI CI

on:
  pull_request:
    types: [opened, synchronize, reopened]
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
      - name: Checkout source code
        uses: actions/checkout@v4
      
      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Cache pip packages
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-
      
      - name: Install dependencies
        id: install
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      
      - name: Lint with flake8
        id: lint
        run: |
          pip install flake8
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
        continue-on-error: true
      
      - name: Run tests
        id: tests
        run: |
          pip install pytest pytest-asyncio httpx
          pytest tests/ -v
      
      # 아티팩트 저장 (main 브랜치로 가는 PR)
      - name: Create deployment package (main)
        if: github.base_ref == 'main'
        run: |
          mkdir -p deploy
          cp -r . deploy/
          cd deploy
          rm -rf .git .github tests __pycache__ .pytest_cache
          tar -czf ../ai-backend.tar.gz .
      
      - name: Upload artifact (main)
        if: github.base_ref == 'main'
        uses: actions/upload-artifact@v4
        with:
          name: ai-backend-main-${{ github.event.pull_request.head.sha }}
          path: ai-backend.tar.gz
          retention-days: 90
      
      # 아티팩트 저장 (dev 브랜치로 가는 PR)
      - name: Create deployment package (dev)
        if: github.base_ref == 'dev'
        run: |
          mkdir -p deploy
          cp -r . deploy/
          cd deploy
          rm -rf .git .github tests __pycache__ .pytest_cache
          tar -czf ../ai-backend.tar.gz .
      
      - name: Upload artifact (dev)
        if: github.base_ref == 'dev'
        uses: actions/upload-artifact@v4
        with:
          name: ai-backend-dev-${{ github.event.pull_request.head.sha }}
          path: ai-backend.tar.gz
          retention-days: 7
      
      - name: Send Discord notification on failure
        if: failure()
        uses: tsickert/discord-webhook@v5.3.0
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
          username: "AI Backend CI Bot"
          avatar-url: "https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png"
          embed-title: "❌ AI Backend CI 실패"
          embed-description: |
            **PR:** ${{ github.event.pull_request.title }}
            **브랜치:** `${{ github.head_ref }}` → `${{ github.base_ref }}`
            **작성자:** ${{ github.event.pull_request.user.login }}
            
            **실패 단계:**
            • Install: ${{ steps.install.outcome }}
            • Lint: ${{ steps.lint.outcome }}
            • Tests: ${{ steps.tests.outcome }}
            
            [PR 보기](${{ github.event.pull_request.html_url }})
            [CI 로그](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
          embed-url: ${{ github.event.pull_request.html_url }}
          embed-color: 15158332
          embed-timestamp: ${{ github.event.pull_request.updated_at }}
```

- 성공 / 실패 기준
    - CI 통과 조건
        - Backend job: MySQL 준비 완료 + Gradle build 성공 + 테스트 성공 + artifact 업로드 성공
        - Frontend job: npm ci 성공 + build 성공 + 테스트 성공 + artifact 업로드 성공
    - CI 실패 조건
        - 어느 step이든 exit code가 0이 아니면 실패
        - 중요한 실패 포인트:
            - MySQL health check 실패
            - Gradle build/test 실패
            - npm ci 실패
            - React build 실패
            - 테스트 실패
            - Python 환경 설정 실패
            - requirements.txt 패키지 설치 실패 (버전 충돌, 패키지 없음)
            - pytest 테스트 실패
            - 테스트 실패
    
- 언제 CI가 활성화되는지
    
    만약 types를 생략하면, 아래의 3가지 타입이 기본으로 지정됩니다. 현재 명시적으로 지정하기 위해 각각의 CI 파일에 작성해두었습니다. 
    
    - **opened**: PR이 처음 생성될 때 트리거되며, 새로운 코드 변경사항에 대한 최초 검증을 수행하기 위해 CI를 실행합니다.
    - **synchronize**: PR에 새로운 커밋이 푸시될 때마다 트리거되며, 코드 수정 후 변경사항을 재검증하기 위해 CI를 실행하는 가장 빈번하게 발생하는 이벤트입니다.
    - **eopened**: 이전에 닫혔던 PR이 다시 열릴 때 트리거되며, 재오픈된 PR의 코드를 다시 검증하기 위해 CI를 실행합니다.

- CI 실패 시 동작
    - CI 즉시 중단
    - PR 병합 차단
    - Discord 알림 (설정함)
    
- feature 브랜치의 CI는 없는 이유
    - 저희가 CI를 도입한 이유는, ‘코드 병합 시 자동으로 코드 검증’을 위한 것이였습니다. 따라서 dev, main 브랜치로 PR이 발생할 때 (병합 요청이 발생할 때)만 검증을 진행하고, feature 브랜치에서는 따로 Ci를 진행하지 않습니다.
    - feature 브랜치는 개발 브랜치로서, 불완전한 코드도 커밋될 수 있는 자유도를 보장해야 합니다. 매번 검증하게 된다면 개발 효율이 오히려 떨어질 것입니다.
    
- github secret 설정하기
    
    ```yaml
    ### Backend에 필요한 Secrets
    | Secret 이름 | 값 예시 | 설명 |
    |-------------|---------|------|
    | `DB_URL` | `jdbc:mysql://localhost:3306/ci_db` | 데이터베이스 연결 URL |
    | `DB_USERNAME` | `root` | 데이터베이스 사용자명 |
    | `DB_PASSWORD` | `root` | 데이터베이스 비밀번호 |
    | `DB_NAME` | `ci_db` | 데이터베이스 이름 |
    | `DISCORD_WEBHOOK_URL` | `https://discord.com/api/webhooks/...` | Discord Webhook URL |
    
    ### Frontend에 필요한 Secrets
    
    | Secret 이름 | 값 예시 | 설명 |
    |-------------|---------|------|
    | `REACT_APP_API_URL` | `https://api-dev.example.com` | API 서버 URL (선택사항) |
    | `DISCORD_WEBHOOK_URL` | `https://discord.com/api/webhooks/...` | Discord Webhook URL (필수) |
    
    ```
    

---

### 6. CI 결과 활용 방안

- CI 결과 알림 연계
    - CI 실행 결과를 즉시 공유하기 위해 GitHub Actions와 Discord Webhook을 연계한 알림 구조를 적용한다.
    - CI 파이프라인에서 빌드 또는 테스트 실패가 발생할 경우에만 Discord 채널로 알림을 전송하여, Pull Request 병합 이전에 문제를 빠르게 인지하고 대응할 수 있도록 한다.

---

### 7. 현재 단계에서의 한계와 고려 사항

- 본 CI 파이프라인은 MVP 이후 기능 확장이 시작되는 시점에 맞춰, 코드 통합 안정성 확보와 개발 속도의 균형을 목표로 설계되었다.
- 현재 CI 설계의 한계
    - 기본적인 단위 테스트 중심으로 구성되어 있다.
        - 통합 테스트나 성능 테스트까지 포함할 경우 검증 범위를 확장할 수 있으나, CI 실행 시간이 증가하여 개발 피드백 속도가 저하될 수 있다는 점을 고려해 현 단계에서는 해당 테스트들을 제외하였다.
    - 코드 검증 단계에만 집중하고 있으며 배포 자동화(CD)는 포함하지 않은 상태이다.
        - 배포는 수동으로 진행되지만, 이를 통해 배포 과정에 대한 제어권을 유지하고 CI의 안정성을 우선적으로 확보하는 것을 목표로 하였다.

---

### 8. CI 도입 효과 및 향후 개선

- 도입 효과 요약
    - CI 파이프라인을 도입하여 모든 코드 변경 사항이 동일한 빌드 및 테스트 과정을 거치도록 하였고, 통합 단계의 오류를 사전에 방지할 수 있었다.
    - 자동화된 검증 환경을 통해 개발자는 기능 개발에 집중할 수 있었으며, PR 단위의 안정성 검증으로 협업 신뢰도가 향상되었다.
    - 이를 통해 잦은 배포와 기능 확장 상황에서도 안정적인 코드베이스를 유지할 수 있는 기반을 마련하였다.
- 향후 확장 방향
    - 향후 서비스 규모 및 개발 인원이 증가할 경우, 현재 CI 파이프라인을 기반으로 다음과 같은 확장을 고려할 수 있다.
    
    | 구분 | 개선 방향 | 기대 효과 |
    | --- | --- | --- |
    | **CD 파이프라인 연계** | CI 통과 산출물을 기준으로 자동 배포 연계 | 배포 안정성 향상 및 배포 속도 개선 |
    | **테스트 범위 확장** | 통합 테스트, API 테스트 단계적 추가 | 검증 수준 강화 및 회귀 오류 감소 |
    | **모니터링 및 알림 고도화** | 빌드 결과에 따른 실시간 알림 및 후속 작업 자동화 | 장애 인지 속도 향상 및 운영 효율 개선 |
    - 향후 CI 파이프라인은 배포, 테스트, 모니터링과 유기적으로 연계되어 개발·운영 전반의 자동화를 강화하는 방향으로 확장될 수 있다.