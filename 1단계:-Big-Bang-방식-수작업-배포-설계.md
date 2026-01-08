# Big Bang 방식 수작업 배포 설계서
## AI 패션 스타일링 & 스마트 옷장 관리 서비스

---

# 1. 왜 Big Bang 수작업 배포를 선택했는가?

## 1.1 Big Bang 배포의 정의

**Big Bang 배포**는 모든 시스템 컴포넌트를 동시에 중단하고, 새로운 버전으로 일괄 교체한 후 전체 시스템을 재시작하는 배포 방식입니다.

```
[기존 서비스 운영 중]
         ↓
[전체 서비스 중단] (점검 공지)
[새 버전 배포 작업]
  - React 교체
  - FastAPI 재시작
  - Spring Boot 재시작
  - DB 마이그레이션
         ↓
[서비스 재개]
```

**수작업 배포**는 자동화 도구 없이 SSH로 서버에 접속하여 모든 배포 과정을 사람이 직접 수행하는 방식입니다.

## 1.2 선택 이유

**1. 초기 개발 속도 우선**
- CI/CD 파이프라인 구축 시간: 2~3주 소요
- 현재는 제품 기능 개발이 최우선 과제

**2. 제한된 인프라 예산**
- CI/CD 서버 운영 비용 추가

**3. 낮은 배포 빈도**
- 현재 계획: 주 1~2회 배포
- 주말 야간(22:00~23:00) 배포로 사용자 영향 최소화

**4. 단순한 아키텍처**
- 배포 대상: React 1개 + FastAPI 1개 + Spring Boot 1개
- 복잡한 서비스 의존성 없음

**5. 기술적 단순성**
- CI/CD 파이프라인 구축 불필요
- 배포 자동화 스크립트 작성 시간 절약
- 학습 곡선 낮음

# 2. 빅뱅 배포로 인한 문제점 (정량적 분석)

**1. 서비스 중단 (Downtime)**
**현황:**
- 배포당 다운타임: 35분
- 배포 빈도: 주 1~2회 (월 평균 6회)
- **월 누적 다운타임**: 210분 (3.5시간)

**가용률 계산:**
월 총 시간 = 30일 × 24시간 × 60분 = 43,200분
가용률 = (43,200 - 210) / 43,200 × 100 = 99.51%

**목표 대비 분석:**
- 목표 가용률: 99.9% (월 43.2분 다운타임)
- 실제 가용률: 99.51% (월 210분 다운타임)
- **Gap: -0.39% (약 167분 초과)**

**비즈니스 영향:**
- 산업 표준(99.9%) 미달
- 배포 시간대(22:00~22:35) 완전 서비스 중단
- 사용자 이탈 및 신뢰도 저하 우려

**2. 인적 오류 (Human Error)**
- **주요 오류**:
  - 환경 변수 누락
  - 서비스 재시작 누락
  - DB 마이그레이션 순서 오류
- **실제 사례**: .env 파일 누락으로 다운타임 35분 → 45분 증가

**3. 롤백 복잡도**

| 변경 유형 | 롤백 시간 | 성공률 | 데이터 손실 위험 |
|----------|----------|--------|----------------|
| 코드만 변경 | 8분 | 95% | 없음 |
| DB 컬럼 추가 | 15분 | 85% | 낮음 |
| DB 컬럼 삭제/변경 | 30분+ | 60% | 높음 |

**실제 사례**: users.phone 컬럼 삭제 후 데이터 손실, 복구에 40분 소요

**4. 확장성 부재**
- **배포 가능 인원**: 2명 (담당자 부재 시 긴급 배포 불가)
- **배포 빈도 한계**: 주 2회 (일 1회 필요 시 대응 불가)
- **야간 배포 강제**: 초과근무 월 8시간/인

---

# 3. 시스템 구성

## 3.1 인프라 아키텍처
<img width="951" height="711" alt="image" src="https://github.com/user-attachments/assets/68907b70-11ed-45d7-9374-ea97466674b3" />


**AWS 인프라 구성**

**EC2 인스턴스 사양 (DAU 50명 기준)**
**기본 스펙**
```
인스턴스: t3.medium
vCPU: 2개
메모리: 4GB
월 비용: $40
리전: ap-northeast-2 (Seoul)
```

**메모리 배분**

| 컴포넌트 | 할당 메모리 | 비율 |
|----------|------------|------|
| Nginx | 100MB | 2.5% |
| React | 0MB (정적 파일) | 0% |
| Spring Boot | 1,800MB | 45% |
| MySQL | 1,500MB | 37.5% |
| System | 300MB | 7.5% |
| **여유** | **300MB** | **7.5%** |
| **총 사용** | **3,700MB / 4,000MB** | **92.5%** |


**GCP AI 서버 인스턴스 사양**
**기본 스펙**

```
인스턴스: n1-standard-4 + NVIDIA T4
vCPU: 4개
메모리: 15GB
GPU: NVIDIA T4 (16GB VRAM)
월 비용: ~$380
리전: asia-northeast3 (Seoul)
```

**선택 이유**

| 이유 | 설명 |
|------|------|
| **1. VRAM 16GB 충분** | 8B 모델(FP16) = 16GB → T4로 딱 맞음 |
| **2. 추론만 수행** | 학습 아님 → T4로 충분한 성능 |
| **3. 동시 요청 10개** | CPU 4코어 + RAM 15GB로 처리 가능 |
| **4. 비용 효율** | RTX 4090 대비 안정적이고 저렴 |

**어떤 인스턴스를 선택할 지 고르는 방법**

**AWS T3 인스턴스**
<img width="526" height="234" alt="image" src="https://github.com/user-attachments/assets/adcc5ac7-340a-4f99-9472-8a7f3fdaf704" />


**v1. CPU 기준으로 생각**
- vCPU : 1초에 1CPU 만큼 일할 수 있다 → 초당 필요한 CPU 계산
- 예시) 20% → 0.4vCPU 사용 가능

**2. Memory 생각**
- RAM = ( B + M * C ) * k
- (앱 기본 메모리 + 사용자 1명 당 메모리 * 동시 요청 수(사용자 수) ) * 여유 버퍼 (1.3~1.5)


**DAU 50 기준으로 계산해보기**

**DAU → RPS 계산하기**
- 50명이 2번 접속, 20회씩 요청
- 총 2000번 요청
- 하루 초 단위인 86400로 나누면
- 0.023RPS

**DAU → C 계산하기 (중요)**
- 50명 중 피크 시간대에 40%가 들어오고 그 중 50%가 동시에 접속한다면?
- 50 * 0.4 * 0.5
- 10명


**목표 DAU 50**

**vCPU**
- 요청당 CPU 사용시간 : DB를 사용하는 API라면, 최대 50ms
- 현재 1초당 필요한 CPU : 0.02 RPS * 0.05s = 0.001
- 가용 가능한 vCPU : 2 * 20% = 0.4 미만이므로, 충분하다

**Memory**

B :
- OS
  - 500MB
- Nginx :
  - 워커 프로세스 1개 당 약 5~10MB * 8개 = 40MB
  - 약 50M
- SpringBoot :
  - Heap : 1GB (중요)
  - Stack : 200 * 1MB = 200 MB (스레드 풀 설정에 따라 다름)
  - 나머지 300MB
  - 약 1.5GB
- MySQL
  - buffer_pool_size : 1G ( 서버의 30% 정도로 설정하자)
  - 나머지 200MB
  - 약 1.2G

M : 10MB

C : 10

( B + M * C ) * k
( 2.7GB + 10MB * 10 ) * 1.3 = 3.9GB

목표 DAU 달성!

**예상 가능한 동시 접속자 수 : 100명**
- springboot의 heap 메모리를 약 1GB로 설정하였기 때문에, 요청 하나당 10MB의 메모리를 잡는다고 가정하면 약 100명의 사용자를 받을 수 있습니다
- 더 정확한 측정을 위해 부하테스트가 필요합니다

**동시 접속자 수가 200이 넘어간다면?**
- tomcat의 쓰레드 풀 설정을 기본 200에서 바꾸어주어야 한다! (이때 스택 메모리 증가하므로 해당 메모리도 생각해볼 것)

**MySQL buffer size는 어떻게 할까?***
- 전용 서버에서는 서버 용량의 약 70% 설정
- 공유 서버에서는 서버 용량의 약 30% 설정 (불확실)
https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_buffer_pool_size

**결론**
- 메모리 기준으로 생각하자
- springboot의 heap 메모리를 어떻게 설정할 것인가 → 동시 접속자 수 결정

## 웹 서버 비교

### 웹 서버별 기능 비교 표

| 구분 | Apache | Nginx | LiteSpeed | Caddy | H2O |
| --- | --- | --- | --- | --- | --- |
| **처리 방식** | 프로세스 / 스레드 기반 | 이벤트 기반 비동기 | 이벤트 기반 비동기 | 이벤트 기반 비동기 | 이벤트 기반 비동기 |
| **설정 난이도** | 쉬움 | 어려움 | 쉬움 | 매우 쉬움 | 어려움 |
| **정적 컨텐츠 제공 성능** | 낮음 | 매우 높음 | 높음 | 보통 | 높음 |
| **프록시 및 트래픽 제어 기능** | 가능하지만 제한적 | 가능 | 가능 | 가능 | 가능 |
| **운영 비용** | 무료 | 무료 | 유료 | 무료 | 무료 |
| **보안 및 인증서 관리** | 수동 설정 | 수동 설정 | 수동 / 자동 | 자동 | 수동 / 자동 |

---

### 비교 기준

1. 처리 방식  
2. 설정 난이도  
3. 정적 컨텐츠 제공 성능  
4. 프록시 및 트래픽 제어 기능  
5. 운영 비용  
6. 보안 및 인증서 관리  

---

### 1. 처리 방식

- Apache
  - 요청 1개당 프로세스 또는 스레드 1개를 사용
  - 동시 요청 증가 시 메모리 사용량이 급격히 증가

- Nginx / LiteSpeed / Caddy / H2O
  - 이벤트 기반 비동기 처리 방식
  - 적은 리소스로 다수의 동시 요청 처리 가능

---

### 2. 설정 난이도

- Apache
  - 설정 문법이 직관적
  - 초보자 친화적

- Nginx
  - 강력한 기능 제공
  - 설정 문법이 딱딱하며 실수 시 즉시 오류 발생

- LiteSpeed
  - Apache 설정과의 높은 호환성
  - 기존 Apache 사용자에게 진입 장벽이 낮음

- Caddy
  - 설정 난이도가 가장 낮음
  - 사람이 읽기 쉬운 간결한 문법 제공

- H2O
  - YAML 기반 설정
  - 직관성이 낮고 레퍼런스가 상대적으로 부족함

---

### 3. 정적 컨텐츠 제공 성능

- Apache
  - 정적 파일 서빙 가능
  - 이벤트 기반 서버 대비 성능은 낮음

- Nginx
  - 정적 파일 서버로 매우 강력
  - HTML, CSS, JS, 이미지 서빙 성능 우수
  - 캐싱 효율이 뛰어남
  - React / Vue / Next 빌드 결과물 서빙에 최적

-  LiteSpeed
  - 정적 파일 서빙 성능 우수
  - LSCache를 통한 서버 레벨 캐시 제공

- Caddy
  - 정적 파일 서버 기능 제공
  - SPA 빌드 결과물 서빙 가능
  - 성능은 준수하나 Nginx 대비 다소 낮음

- H2O
  - HTTP/2 멀티플렉싱 기반
  - 다수의 정적 리소스 요청 처리에 강점
  - JS, CSS, 이미지 서빙 성능 우수

---

### 4. 프록시 및 트래픽 제어 기능

- Apache
  - Reverse Proxy 기능 제공
  - 주력 용도는 아님

- Nginx
  - Reverse Proxy 역할 수행 가능
  - Load Balancer 기능 제공
  - 캐싱 효율이 뛰어남

- LiteSpeed
  - Reverse Proxy 가능
  - 캐시 기능과 결합하여 사용 가능

- Caddy
  - Reverse Proxy 기능 기본 제공
  - 설정이 단순함

- H2O
  - Reverse Proxy 기능 제공
  - 정적 파일 서버와 프록시 조합 가능

---

### 5. 운영 비용

- LiteSpeed
  - 유료 라이선스 기반
  - 오픈 소스 아님
  - 트래픽 또는 CPU 코어 수 기준 비용 발생

- Apache / Nginx / Caddy / H2O
  - 오픈 소스
  - 무료 사용 가능

---

### 6. 보안 및 인증서 관리

- Apache
  - 인증서 수동 설정 필요
  - Certbot 등 외부 도구 사용

- Nginx
  - 인증서 수동 설정 필요
  - Let’s Encrypt 연동 가능하나 별도 설정 필요

- LiteSpeed
  - 관리 UI 또는 설정을 통한 인증서 적용
  - 일부 자동화 가능

- Caddy
  - Let’s Encrypt 자동 연동
  - 인증서 발급, 적용, 갱신까지 자동 처리
  - HTTPS 설정이 거의 불필요

- H2O
  - TLS 성능 우수
  - HTTPS 처리 속도가 빠름
  - 암호화/복호화 오버헤드 최소화

---

### 웹 서버 선정 결론

- 본 서비스는 **비용 효율성**, **트래픽 제어 기능**, **개발 생산성**을 우선 기준으로 웹 서버를 선정하였다.
- 상용 라이선스 비용이 발생하는 LiteSpeed는 제외하였다.
- Apache는 동시 요청 증가 시 메모리 사용량 증가로 인한 인프라 비용 부담을 고려해 제외하였다.
- Caddy와 H2O는 이벤트 기반 구조로 성능은 우수하나, 운영 사례 및 장애 대응 레퍼런스 측면에서 제약이 있다고 판단하였다.
- 이에 따라 이벤트 기반 구조를 통해 높은 메모리 효율을 제공하고,
- Reverse Proxy 및 트래픽 제어 기능이 풍부하며,
- 기존 사용 경험을 통해 설정 및 운영 방식에 대한 이해가 충분하고,
- 실무에서 널리 사용되어 안정성과 확장성이 검증된 **Nginx**를 최종 웹 서버로 선택하였다.

# 4. 배포 절차

## 4.1 배포 프로세스 흐름

**전체 타임라인**:

| 시간 | 단계 | 소요 시간 | 누적 시간 |
|------|------|----------|----------|
| 22:00 | 점검 모드 전환 | 2분 | 2분 |
| 22:02 | React 배포 | 5분 | 7분 |
| 22:07 | FastAPI 배포 | 8분 | 15분 |
| 22:15 | Spring Boot 배포 | 12분 | 27분 |
| 22:27 | 배포 검증 | 3분 | 30분 |
| 22:30 | 서비스 재개 | 1분 | 31분 |
| 22:31 | 배포 완료 | - | - |

**총 다운타임**: 31분 (22:00 ~ 22:31)

---

## 4.2 배포 스크립트 구성

**디렉토리 구조:**
```
deploy/
├── master.sh              # 메인 배포 스크립트
├── deploy_react.sh        # React 배포
├── deploy_fastapi.sh      # FastAPI 배포
├── deploy_spring.sh       # Spring Boot 배포
├── verify_deployment.sh   # 배포 검증
└── rollback.sh           # 긴급 롤백
```

**환경 설정:**
```bash
# 모든 스크립트에서 공통으로 사용하는 변수
VERSION="v1.2.0"
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"
```

---

## 4.3 배포 실행

### 4.3.1 메인 배포 스크립트 (master.sh)
```bash
#!/bin/bash
set -e

VERSION="v1.2.0"
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

# 점검 모드 전환
ssh -i $SSH_KEY $SERVER \
    'sudo ln -sf /etc/nginx/sites-available/maintenance /etc/nginx/sites-enabled/default && \
     sudo systemctl reload nginx'

# React 배포
./deploy_react.sh $VERSION

# FastAPI 배포
./deploy_fastapi.sh $VERSION

# Spring Boot 배포
./deploy_spring.sh $VERSION

# 배포 검증
./verify_deployment.sh

# 서비스 재개
ssh -i $SSH_KEY $SERVER \
    'sudo ln -sf /etc/nginx/sites-available/production /etc/nginx/sites-enabled/default && \
     sudo systemctl reload nginx'
```

**실행 방법:**
```bash
# 스크립트에 실행 권한 부여 (최초 1회)
chmod +x *.sh

# 배포 실행
./master.sh
```

---

### 4.3.2 React 배포 (deploy_react.sh)
```bash
#!/bin/bash
set -e

VERSION=$1
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

cd ~/klosetlab-frontend

# 코드 업데이트
git fetch --all
git checkout $VERSION

# 의존성 설치 및 빌드
npm ci
npm run build

# 빌드 결과 확인
[ -f "dist/index.html" ] || exit 1

# 서버에 배포
rsync -avz --delete \
    -e "ssh -i $SSH_KEY" \
    ./dist/ \
    $SERVER:/var/www/html/
```

**주요 단계:**
1. Git에서 배포 버전 체크아웃
2. `npm ci`로 의존성 설치
3. `npm run build`로 프로덕션 빌드
4. `rsync`로 서버에 파일 전송

**소요 시간**: 약 5분

---

### 4.3.3 FastAPI 배포 (deploy_fastapi.sh)
```bash
#!/bin/bash
set -e

VERSION=$1
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

ssh -i $SSH_KEY $SERVER << EOF
    set -e
    cd /opt/klosetlab-api
    
    # 코드 업데이트
    sudo git fetch --all
    sudo git checkout $VERSION
    
    # 의존성 설치
    source venv/bin/activate
    pip install -r requirements.txt --break-system-packages
    
    # 서비스 재시작
    sudo systemctl restart klosetlab-api.service
    sleep 5
    
    # 헬스체크
    curl -f http://localhost:8000/health
EOF
```

**주요 단계:**
1. 서버에 SSH 접속
2. Git에서 배포 버전 체크아웃
3. Python 의존성 설치
4. Alembic으로 DB 마이그레이션 실행
5. systemd로 서비스 재시작
6. 헬스체크로 정상 동작 확인

**소요 시간**: 약 8분

---

### 4.3.4 Spring Boot 배포 (deploy_spring.sh)
```bash
#!/bin/bash
set -e

VERSION=$1
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

cd ~/klosetlab-backend-spring

# 로컬 빌드
git fetch --all
git checkout $VERSION
./gradlew clean bootJar

# JAR 파일 확인
JAR_FILE="build/libs/klosetlab-app-${VERSION}.jar"
[ -f "$JAR_FILE" ] || exit 1

# 서버에 전송
scp -i $SSH_KEY $JAR_FILE $SERVER:/tmp/app.jar

# 서버에서 배포
ssh -i $SSH_KEY $SERVER << EOF
    set -e
    
    # JAR 교체
    sudo mv /tmp/app.jar /opt/klosetlab-app/klosetlab-app.jar
    
    # 서비스 재시작
    sudo systemctl restart klosetlab-app.service
    sleep 10
    
    # 헬스체크
    curl -f http://localhost:8080/actuator/health
EOF
```

**주요 단계:**
1. 로컬에서 Gradle로 JAR 빌드
2. SCP로 JAR 파일을 서버에 전송
3. 서버에서 기존 JAR 교체
4. systemd로 서비스 재시작
5. Flyway가 자동으로 DB 마이그레이션 실행
6. 헬스체크로 정상 동작 확인

**소요 시간**: 약 12분

**참고**: Flyway는 Spring Boot 시작 시 자동 실행됩니다 (application.yml 설정).

---

### 4.3.5 배포 검증 (verify_deployment.sh)
```bash
#!/bin/bash
set -e

SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

ssh -i $SSH_KEY $SERVER << 'EOF'
    # FastAPI 헬스체크
    curl -sf http://localhost:8000/health > /dev/null
    
    # Spring Boot 헬스체크
    curl -sf http://localhost:8080/actuator/health > /dev/null
    
    # React 정적 파일
    curl -sf http://localhost > /dev/null
    
    # DB 연결
    curl -sf http://localhost:8000/health/db > /dev/null
EOF
```

**검증 항목:**
- FastAPI 서비스 정상 동작
- Spring Boot 서비스 정상 동작
- React 정적 파일 서빙
- 데이터베이스 연결 상태

**소요 시간**: 약 3분

---

## 4.4 롤백 절차

### 4.4.1 롤백 스크립트 (rollback.sh)
```bash
#!/bin/bash
set -e

PREVIOUS_VERSION=$1
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

if [ -z "$PREVIOUS_VERSION" ]; then
    echo "사용법: ./rollback.sh <이전_버전>"
    echo "예시: ./rollback.sh v1.1.0"
    exit 1
fi

# 점검 모드 전환
ssh -i $SSH_KEY $SERVER \
    'sudo ln -sf /etc/nginx/sites-available/maintenance /etc/nginx/sites-enabled/default && \
     sudo systemctl reload nginx'

# 각 서비스 롤백 (역순)
./deploy_spring.sh $PREVIOUS_VERSION
./deploy_fastapi.sh $PREVIOUS_VERSION
./deploy_react.sh $PREVIOUS_VERSION

# 검증
./verify_deployment.sh

# 서비스 재개
ssh -i $SSH_KEY $SERVER \
    'sudo ln -sf /etc/nginx/sites-available/production /etc/nginx/sites-enabled/default && \
     sudo systemctl reload nginx'
```

**사용 방법:**
```bash
# v1.1.0으로 롤백
./rollback.sh v1.1.0
```

### 점검 모드 페이지 핵심 정리

- 점검 모드 페이지는 서비스 중단 시 사용자에게 상태를 안내하기 위한 화면이다.

- 운영 환경에서는 애플리케이션이 아닌 인프라(Nginx) 레벨에서 제공한다.

- 이를 통해 서버가 중단되거나 재시작되는 상황에서도 안정적으로 점검 안내가 가능하다.

- 단일 운영 환경에서는 배포 중에는 점검 페이지를 제공하여 사용자 혼란을 최소화한다.

**주의사항:**
- 코드만 롤백됨 (DB는 수동 처리 필요)
- 배포 스크립트를 재사용하여 이전 버전 배포
- 소요 시간: 약 15~20분

---

### 4.4.2 DB 롤백 (수동)

**DB 마이그레이션 롤백이 필요한 경우:**
```bash
# 서버 접속
ssh -i ~/.ssh/klosetlab-prod-key.pem ubuntu@13.125.xxx.xxx

# FastAPI (Alembic)
cd /opt/klosetlab-api
source venv/bin/activate
alembic downgrade -1  # 한 단계 이전으로

# Spring Boot (Flyway)
# Flyway는 수동 롤백이 어려움, 백업 복원 필요
mysql -u root klosetlab_db < /backups/backup_20260105_220000.sql
```

**DB 롤백 시 주의사항:**
- 배포 후 생성된 데이터 손실 가능
- 백업 복원 시 신규 데이터 영구 삭제
- 가능하면 DB 롤백 없이 Forward-Only 방식 권장

---

## 4.5 배포 체크리스트

**배포 전 확인사항:**

- [ ] Git 태그 생성 완료 (예: v1.2.0)
- [ ] 모든 테스트 통과 확인
- [ ] 배포 공지 발송 (Slack)
- [ ] DB 백업 완료
- [ ] 배포 스크립트 실행 권한 확인
- [ ] SSH 키 접근 가능 확인

**배포 중 확인사항:**

- [ ] 점검 페이지 정상 표시
- [ ] React 빌드 성공
- [ ] FastAPI 서비스 시작 확인
- [ ] Spring Boot 서비스 시작 확인
- [ ] DB 마이그레이션 성공
- [ ] 헬스체크 통과

**배포 후 확인사항:**

- [ ] 브라우저에서 메인 페이지 접속
- [ ] 로그인 기능 테스트
- [ ] 주요 기능 동작 확인
- [ ] 에러 로그 확인
- [ ] 배포 완료 공지 (Slack)

---

## 4.6 배포 스크립트 특징

**장점:**
- **단순성**: 각 스크립트 30줄 이내
- **독립성**: 각 단계를 개별적으로 실행 가능
- **안전성**: `set -e`로 에러 시 자동 중단
- **재사용성**: 롤백 시에도 동일 스크립트 사용

**한계:**
- 여전히 수작업 실행 필요
- DB 롤백은 수동 처리
- 복잡한 에러 복구는 수동
- 배포 히스토리 추적 없음

**개선 필요 사항:**
- 환경 변수 자동 검증
- DB 백업 자동화
- 더 상세한 헬스체크
- 배포 로그 기록

# 부록

## A. 주요 명령어 모음

**서비스 관리**:
```bash
# FastAPI
sudo systemctl start/stop/restart/status klosetlab-api.service
sudo journalctl -u klosetlab-api.service -f

# Spring Boot
sudo systemctl start/stop/restart/status klosetlab-app.service
sudo journalctl -u klosetlab-app.service -f

# Nginx
sudo systemctl reload/restart nginx
sudo nginx -t
```

**헬스체크**:
```bash
curl http://localhost:8000/health
curl http://localhost:8080/actuator/health
```

**로그 확인**:
```bash
# FastAPI
tail -f /opt/klosetlab-api/logs/app.log

# Spring Boot
tail -f /opt/klosetlab-app/logs/application.log

# Nginx
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```
