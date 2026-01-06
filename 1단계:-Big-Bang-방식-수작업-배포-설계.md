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
         ↓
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

**Nginx를 왜 사용하는지**

Nginx는 단일 EC2 인스턴스 내에서 여러 애플리케이션을 효율적으로 운영하기 위한 핵심 컴포넌트입니다. 사용자의 모든 HTTP/HTTPS 요청을 받아 URL 경로에 따라 React 정적 파일, Spring Boot API, FastAPI로 적절히 라우팅하는 리버스 프록시 역할을 수행합니다. 특히 배포 시에는 설정 파일만 교체하면 점검 페이지로 즉시 전환할 수 있어 빅뱅 배포 방식에 매우 적합합니다. 또한 정적 파일 제공 성능이 뛰어나 React 빌드 파일을 효율적으로 서빙하며, ACM 인증서와 연동하여 SSL/TLS 종료 지점 역할도 담당합니다.

**IAM을 왜 사용하는지**

AWS 환경에서는 EC2, S3, RDS 등 다양한 리소스에 접근해야 하는데, IAM을 통해 이러한 접근 권한을 체계적으로 관리합니다. 배포 과정에서 애플리케이션이 S3에 이미지를 업로드하거나, RDS 데이터베이스에 연결하려면 적절한 권한이 필요한데, IAM 역할을 통해 EC2 인스턴스에 필요한 최소한의 권한만 부여하여 보안을 강화합니다. 또한 개발자가 서버에 SSH 접속할 때도 IAM 사용자 인증을 거치며, API 키와 같은 민감한 인증 정보를 중앙에서 안전하게 관리할 수 있습니다.

**ACM을 왜 사용하는지**

AI 패션 스타일링 서비스는 사용자의 로그인 정보, 개인 취향, 옷 사진 등 민감한 데이터를 다루기 때문에 HTTPS 통신이 필수입니다. ACM(AWS Certificate Manager)을 사용하면 SSL/TLS 인증서를 무료로 발급받을 수 있어 Let's Encrypt 등 다른 인증서 발급 방식 대비 비용을 절감할 수 있습니다. 가장 큰 장점은 인증서가 자동으로 갱신되어 만료로 인한 서비스 중단 위험이 없다는 점입니다. Nginx와 연동하여 모든 HTTP 트래픽을 HTTPS로 리다이렉트하고, 암호화된 통신으로 사용자 데이터를 안전하게 보호합니다.

**S3를 왜 사용하는지**

사용자가 자신의 옷 사진을 업로드하면 이를 저장할 공간이 필요한데, EC2 인스턴스의 로컬 디스크에 저장하는 것은 여러 문제가 있습니다. 디스크 용량이 부족하면 인스턴스를 교체해야 하고, 인스턴스 장애 시 모든 이미지가 손실될 위험이 있습니다. S3는 사실상 무제한 스토리지를 제공하며, 내구성이 99.999999999%로 매우 안정적입니다. 또한 이미지 파일을 CDN과 연동하여 빠르게 제공할 수 있고, 배포 전 백업 파일이나 로그 파일을 보관하는 용도로도 활용합니다. EC2 디스크를 확장하는 것보다 비용도 저렴하여 경제적입니다.

**왜 단일 인스턴스 내에 배포했는지**

초기 서비스 단계에서는 트래픽이 많지 않아 단일 EC2 인스턴스로도 충분히 처리할 수 있습니다. 만약 프론트엔드, 백엔드를 각각 별도 인스턴스로 분리하면 인프라 비용이 2배 이상 증가하는데, 제한된 예산으로는 부담스럽습니다. 또한 여러 서버를 관리하려면 네트워크 설정, 보안 그룹 관리, 배포 동기화 등 운영 복잡도가 크게 증가합니다. 빅뱅 배포 방식에서는 한 서버에서만 작업하면 되므로 배포 시간도 단축되고 롤백도 간단합니다. 향후 트래픽이 증가하면 로드 밸런서를 추가하고 인스턴스를 확장할 계획이지만, 현재는 단일 인스턴스가 가장 효율적인 선택입니다.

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
    
    # DB 마이그레이션
    alembic upgrade head
    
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
