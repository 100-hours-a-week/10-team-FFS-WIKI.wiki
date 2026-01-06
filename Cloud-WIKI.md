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

**주요 리소스**:
1. 네트워크 아키텍처
VPC (Virtual Private Cloud): 격리된 가상 네트워크 환경 구성
Public Subnet: 인터넷과 직접 통신 가능한 서브넷에 애플리케이션 배포
Internet Gateway: 외부 인터넷 트래픽을 VPC로 라우팅
Route 53: DNS 서비스를 통한 도메인 관리 및 라우팅

2. 보안 구성
IAM (Identity & Access Management): AWS 리소스에 대한 접근 권한 관리
Certificate Manager (ACM): SSL/TLS 인증서 관리로 HTTPS 통신 보안 확보

3. 애플리케이션 구조
EC2 인스턴스 내부 구성:
Nginx: 리버스 프록시 및 로드 밸런서 역할
React: 프론트엔드 웹 애플리케이션
Spring: 백엔드 비즈니스 로직 처리
FastAPI: 고성능 API 서비스
MySQL: 관계형 데이터베이스

4. 스토리지
S3 (Simple Storage Service): 정적 파일 및 백업 데이터 저장

**특징**
1. 단일 인스턴스 내 백엔드, 프론트엔드, AI 서버 배포
- 단순한 구조를 채택함으로써 학습 곡선 낮추기 -> 빠른 배포 가능
2. RDS 대신 인스턴스 내 MySQL 설치 
- 초기 비용 절감
- 복잡한 설정 대신 간단하게 MySQL 설치하여 DB 사용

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
VERSION="v1.2.0"                              # 배포 버전
SERVER="ubuntu@13.125.xxx.xxx"                # EC2 서버 주소
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"       # SSH 키 경로
```

---

## 4.3 배포 실행

### 4.3.1 메인 배포 스크립트 (master.sh)

**전체 배포를 조율하는 마스터 스크립트:**
```bash
#!/bin/bash
# 빅뱅 배포 마스터 스크립트

set -e  # 에러 시 즉시 중단

echo "========================================="
echo "   빅뱅 배포 시작: v1.2.0"
echo "========================================="
echo ""

# 배포 정보
VERSION="v1.2.0"
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

# 1. 점검 모드 전환
echo "[1/6] 점검 모드 전환 중..."
ssh -i $SSH_KEY $SERVER 'sudo ln -sf /etc/nginx/sites-available/maintenance /etc/nginx/sites-enabled/default && sudo systemctl reload nginx'
echo "✅ 서비스 중단 완료"
echo ""

# 2. React 빌드 및 배포
echo "[2/6] React 배포 중..."
./deploy_react.sh $VERSION
echo "✅ React 배포 완료"
echo ""

# 3. FastAPI 배포
echo "[3/6] FastAPI 배포 중..."
./deploy_fastapi.sh $VERSION
echo "✅ FastAPI 배포 완료"
echo ""

# 4. Spring Boot 배포
echo "[4/6] Spring Boot 배포 중..."
./deploy_spring.sh $VERSION
echo "✅ Spring Boot 배포 완료"
echo ""

# 5. 배포 검증
echo "[5/6] 배포 검증 중..."
./verify_deployment.sh
echo "✅ 검증 완료"
echo ""

# 6. 서비스 재개
echo "[6/6] 서비스 재개 중..."
ssh -i $SSH_KEY $SERVER 'sudo ln -sf /etc/nginx/sites-available/production /etc/nginx/sites-enabled/default && sudo systemctl reload nginx'
echo "✅ 서비스 재개 완료"
echo ""

echo "========================================="
echo "   배포 완료!"
echo "   버전: $VERSION"
echo "   시간: $(date '+%Y-%m-%d %H:%M:%S')"
echo "========================================="
```

**실행 방법:**
```bash
# 1. 스크립트에 실행 권한 부여 (최초 1회)
chmod +x *.sh

# 2. 배포 실행
./master.sh
```

**실행 결과 예시:**
```
=========================================
   빅뱅 배포 시작: v1.2.0
=========================================

[1/6] 점검 모드 전환 중...
✅ 서비스 중단 완료

[2/6] React 배포 중...
✅ React 배포 완료

[3/6] FastAPI 배포 중...
✅ FastAPI 배포 완료

[4/6] Spring Boot 배포 중...
✅ Spring Boot 배포 완료

[5/6] 배포 검증 중...
✅ 검증 완료

[6/6] 서비스 재개 중...
✅ 서비스 재개 완료

=========================================
   배포 완료!
   버전: v1.2.0
   시간: 2026-01-05 22:31:00
=========================================
```

---

### 4.3.2 React 배포 (deploy_react.sh)

**프론트엔드 빌드 및 배포:**
```bash
#!/bin/bash
# React 배포 스크립트

VERSION=$1
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

cd ~/klosetlab-frontend

# 코드 업데이트
git fetch --all
git checkout $VERSION

# 의존성 설치 및 빌드
npm ci                    # package-lock.json 기반 의존성 설치
npm run build             # 프로덕션 빌드

# 빌드 결과 확인
if [ ! -f "dist/index.html" ]; then
    echo "❌ 빌드 실패"
    exit 1
fi

# 서버에 배포
rsync -avz --delete \
    -e "ssh -i $SSH_KEY" \
    ./dist/ \
    $SERVER:/var/www/html/

echo "✅ React 배포 완료"
```

**주요 단계:**
1. Git에서 배포 버전 체크아웃
2. `npm ci`로 의존성 설치 (npm install보다 안정적)
3. `npm run build`로 프로덕션 빌드
4. `rsync`로 서버에 파일 전송

**소요 시간**: 약 5분

---

### 4.3.3 FastAPI 배포 (deploy_fastapi.sh)

**AI 추천 API 서버 배포:**
```bash
#!/bin/bash
# FastAPI 배포 스크립트

VERSION=$1
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

echo "FastAPI 배포 시작..."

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
    
    # 서비스 시작 대기
    sleep 5
    
    # 헬스체크
    curl -f http://localhost:8000/health || exit 1
    
    echo "✅ FastAPI 정상 동작"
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

**백엔드 API 서버 배포:**
```bash
#!/bin/bash
# Spring Boot 배포 스크립트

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
if [ ! -f "$JAR_FILE" ]; then
    echo "❌ JAR 파일 없음"
    exit 1
fi

# 서버에 전송
scp -i $SSH_KEY $JAR_FILE $SERVER:/tmp/app.jar

# 서버에서 배포
ssh -i $SSH_KEY $SERVER << EOF
    set -e
    
    # JAR 교체
    sudo mv /tmp/app.jar /opt/klosetlab-app/klosetlab-app.jar
    
    # 서비스 재시작
    sudo systemctl restart klosetlab-app.service
    
    # 서비스 시작 대기
    sleep 10
    
    # 헬스체크
    curl -f http://localhost:8080/actuator/health || exit 1
    
    echo "✅ Spring Boot 정상 동작"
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

**전체 시스템 정상 동작 확인:**
```bash
#!/bin/bash
# 배포 검증 스크립트

SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

echo "배포 검증 시작..."

ssh -i $SSH_KEY $SERVER << 'EOF'
    FAILED=0
    
    # 1. FastAPI 헬스체크
    echo -n "  FastAPI: "
    if curl -sf http://localhost:8000/health > /dev/null; then
        echo "✅"
    else
        echo "❌"
        FAILED=1
    fi
    
    # 2. Spring Boot 헬스체크
    echo -n "  Spring Boot: "
    if curl -sf http://localhost:8080/actuator/health > /dev/null; then
        echo "✅"
    else
        echo "❌"
        FAILED=1
    fi
    
    # 3. React 정적 파일
    echo -n "  React: "
    if curl -sf http://localhost > /dev/null; then
        echo "✅"
    else
        echo "❌"
        FAILED=1
    fi
    
    # 4. DB 연결
    echo -n "  Database: "
    if curl -sf http://localhost:8000/health/db > /dev/null; then
        echo "✅"
    else
        echo "❌"
        FAILED=1
    fi
    
    if [ $FAILED -eq 1 ]; then
        echo ""
        echo "❌ 검증 실패!"
        exit 1
    fi
    
    echo ""
    echo "✅ 모든 검증 통과"
EOF
```

**검증 항목:**
- FastAPI 서비스 정상 동작
- Spring Boot 서비스 정상 동작
- React 정적 파일 서빙
- 데이터베이스 연결 상태

**실행 결과 예시:**
```
배포 검증 시작...
  FastAPI: ✅
  Spring Boot: ✅
  React: ✅
  Database: ✅

✅ 모든 검증 통과
```

**소요 시간**: 약 3분

---

## 4.4 롤백 절차

### 4.4.1 롤백 스크립트 (rollback.sh)

**문제 발생 시 이전 버전으로 복구:**
```bash
#!/bin/bash
# 긴급 롤백 스크립트

PREVIOUS_VERSION=$1  # 예: v1.1.0
SERVER="ubuntu@13.125.xxx.xxx"
SSH_KEY="~/.ssh/klosetlab-prod-key.pem"

if [ -z "$PREVIOUS_VERSION" ]; then
    echo "사용법: ./rollback.sh <이전_버전>"
    echo "예시: ./rollback.sh v1.1.0"
    exit 1
fi

echo "========================================="
echo "   롤백 시작: $PREVIOUS_VERSION"
echo "========================================="

# 점검 모드 전환
echo "서비스 중단 중..."
ssh -i $SSH_KEY $SERVER 'sudo ln -sf /etc/nginx/sites-available/maintenance /etc/nginx/sites-enabled/default && sudo systemctl reload nginx'

# 각 서비스 롤백 (역순)
echo "Spring Boot 롤백 중..."
./deploy_spring.sh $PREVIOUS_VERSION

echo "FastAPI 롤백 중..."
./deploy_fastapi.sh $PREVIOUS_VERSION

echo "React 롤백 중..."
./deploy_react.sh $PREVIOUS_VERSION

# 검증
echo "검증 중..."
./verify_deployment.sh

# 서비스 재개
echo "서비스 재개 중..."
ssh -i $SSH_KEY $SERVER 'sudo ln -sf /etc/nginx/sites-available/production /etc/nginx/sites-enabled/default && sudo systemctl reload nginx'

echo "========================================="
echo "   롤백 완료: $PREVIOUS_VERSION"
echo "========================================="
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
# Flyway는 수동 롤백이 어려움
# 백업 복원 필요:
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

---

# 5. 개선 계획

## 5.1 Phase 1: 배포 안정화

**목표**: 인적 오류 20% → 10%, 롤백 시간 20분 → 10분

**실행 항목**:
**1.** 배포 전 자동 검증 스크립트 작성 (환경변수, DB연결, 디스크 확인)
**2.** 배포 체크리스트 문서화 및 의무화
**3.** 원클릭 롤백 스크립트 구축
**4.** 배포 전 백업 자동화

## 5.2 Phase 2: Blue-Green 배포 전환

**목표**: 다운타임 35분 → 0분, 배포 시간 40분 → 25분

**실행 항목**:
**1.** EC2 인스턴스 1대 추가 (Green 환경)
**2.** ALB(Application Load Balancer) 구성
**3.** Blue/Green 간 트래픽 전환 자동화
**4.** 카나리 배포 옵션 추가 (10% → 50% → 100%)

## 5.3 Phase 3: CI/CD 파이프라인

**목표**: 인적 오류율 <2%, 배포 시간 5~10분, 자동 롤백

**실행 항목**:
**1.** GitHub Actions 워크플로우 구축
**2.** 자동 테스트 (Unit/Integration) 실행
**3.** 자동 배포 트리거 (main 브랜치 머지 시)
**4.** Slack 알림 연동

## 5.4 Phase 4: 고도화 (지속적)

**실행 항목**:
**1.** 모니터링/알림 강화 (Prometheus, Grafana)
**2.** DB 마이그레이션 무중단 전략 (Expand-Contract 패턴)
**3.** 배포 권한 확대 (전체 개발자 → Self-Service)
**4.** 멀티 리전 배포 검토

---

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
