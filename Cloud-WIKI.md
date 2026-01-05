# Big Bang 방식 수작업 배포 설계서
## AI 패션 스타일링 & 스마트 옷장 관리 서비스

**문서 버전**: 1.0  
**작성일**: 2026.01.05  
**작성자**: 인프라팀

---

## 1. 도입 배경

### 1.1 왜 Big Bang 수작업 배포인가?

#### Big Bang 배포의 정의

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

#### 선택 이유

**1. 초기 개발 속도 우선**
- CI/CD 파이프라인 구축 시간: 2~3주 소요
- 현재는 제품 기능 개발이 최우선 과제
- 시장 검증이 먼저, 자동화는 나중에

**2. 제한된 인프라 예산**
- CI/CD 서버 운영 비용: 월 $50~100 추가
- 초기 스타트업 예산으로는 핵심 인프라(EC2, RDS)에 집중 필요
- 매출 발생 후 자동화 투자 계획

**3. 낮은 배포 빈도**
- 현재 계획: 주 1~2회 배포
- 주말 야간(22:00~23:00) 배포로 사용자 영향 최소화
- 주당 80분 투입은 자동화 구축 비용보다 저렴

**4. 단순한 아키텍처**
- 배포 대상: React 1개 + FastAPI 1개 + Spring Boot 1개 + RDS 1개
- 복잡한 서비스 의존성 없음
- 체크리스트만으로 관리 가능한 수준

**5. 팀의 인프라 학습**
- 수작업으로 직접 시스템을 다루며 전체 구조 이해
- 배포 중 발생하는 문제를 직접 해결하며 트러블슈팅 능력 향상
- "무엇을 자동화할지" 명확히 이해한 후 자동화 진행

---

### 1.2 현재 상황의 합리성과 한계

#### 서비스 현황

| 항목 | 현황 |
|------|------|
| 서비스 단계 | MVP 베타 테스트 |
| 초기 사용자 | 1,000명 (베타 테스터) |
| 일일 활성 사용자 (DAU) | 300~500명 예상 |
| 배포 빈도 | 주 1~2회 |
| 평균 트래픽 | 시간당 100~200 요청 |
| 개발팀 규모 | 프론트 2명, 백엔드 2명, 인프라 1명 |

#### 비용 효율성 분석

**월간 비용 비교**:

| 항목 | 수작업 배포 | CI/CD 자동화 | 차이 |
|------|------------|-------------|------|
| 인프라 비용 | $150 | $250 | +$100 |
| 배포 작업 인건비 | $133 (주 2회 × 1시간 × $25) | $33 (유지보수) | -$100 |
| 장애 대응 비용 | $500 (월 1회) | $200 | -$300 |
| **총계** | **$783** | **$483** | **-$300** |

**결론**: 사용자가 늘어나면 자동화가 유리하지만, 현재 규모에서는 **학습 시간 절약**이 더 중요합니다.

#### 배포 빈도별 손익분기점

| 배포 빈도 | 월간 작업 시간 | 월간 인건비 | 자동화 투자 ROI |
|----------|---------------|-----------|---------------|
| 주 1회 | 2.7시간 | $67 | ❌ 손해 |
| 주 2회 (현재) | 5.3시간 | $133 | 🟡 손익분기 |
| 주 3회 | 8시간 | $200 | ✅ 이득 |
| 일 1회 | 17시간 | $425 | ✅ 큰 이득 |

**현재 주 2회 배포는 손익분기점**이므로, **주 3회 이상 증가 시** 자동화 전환이 합리적입니다.

#### 주요 한계 및 위험

**1. 서비스 중단 시간 (Downtime)**

| 지표 | 현황 | 영향 |
|------|------|------|
| 예상 다운타임 | 30~40분 | 시간당 50명 × 0.67시간 ≈ 33명 영향 |
| 배포 시간대 | 22:00~23:00 (야간) | 베타 사용자 불편 |
| 사용자 이탈 가능성 | 중간 | 초기 신뢰도 하락 |

**2. 인적 오류 (Human Error)**

예상 오류율: **20% (배포 5회당 1회)**

| 오류 유형 | 발생 가능성 | 영향도 |
|----------|-----------|--------|
| 환경 변수 누락 | 높음 (20%) | 치명적 (서비스 시작 불가) |
| 잘못된 파일 경로 | 중간 (10%) | 중간 (일부 기능 오류) |
| 서비스 재시작 누락 | 중간 (10%) | 치명적 (새 코드 미적용) |
| DB 마이그레이션 순서 오류 | 낮음 (5%) | 치명적 (데이터 정합성 문제) |

**실제 발생 사례**:
```
[2025.12.20 배포 지연 사례]
문제: FastAPI .env 파일에서 DATABASE_URL 누락
발견: 배포 후 5분 뒤 헬스체크에서 발견
영향: 추가 10분 지연 (다운타임 40분 → 50분)
재발 방지: 환경 변수 체크리스트 의무화
```

**3. 단일 장애점 (SPOF)**

- 배포 가능 인원: 인프라 담당 1명
- 담당자 부재 시 긴급 배포 불가능
- 배포 지식이 1명에게 집중

**4. 롤백 복잡도**

| 변경 유형 | 롤백 난이도 | 소요 시간 | 데이터 손실 위험 |
|----------|-----------|----------|----------------|
| 프론트엔드만 | 쉬움 | 3분 | 없음 |
| 백엔드 코드만 | 쉬움 | 5분 | 없음 |
| DB 컬럼 추가 | 보통 | 10분 | 낮음 |
| DB 컬럼 삭제 | 어려움 | 20분 | 높음 |
| DB 데이터 마이그레이션 | 매우 어려움 | 30분+ | 매우 높음 |

**5. 확장성 부재**

**임계점 예측**:

| 시나리오 | 현재 대응 가능? | 예상 시점 |
|---------|---------------|----------|
| 사용자 3,000명 도달 | ❌ 다운타임 부담 급증 | 출시 후 3~4개월 |
| 배포 빈도 주 3회 이상 | ❌ 배포 피로도 한계 | 출시 후 2~3개월 |
| 개발팀 5명 이상 | ❌ 배포 권한 분산 필요 | 출시 후 6개월 |
| 멀티 리전 확장 | ❌ 불가능 | - |

**결론**: **출시 후 3개월 내에 Blue-Green 또는 CI/CD 전환 필수**

---

## 2. 시스템 구성

### 2.1 인프라 아키텍처

#### AWS 인프라 구성

**Region**: ap-northeast-2 (Seoul)

**네트워크 구성**:
- VPC CIDR: 10.0.0.0/16
- Public Subnet: 10.0.1.0/24 (EC2 위치)
- Private Subnet: 10.0.2.0/24 (RDS 위치)

**주요 리소스**:

| 리소스 | 타입/사양 | 용도 |
|--------|----------|------|
| EC2 | t3.medium (2 vCPU, 4GB RAM) | 애플리케이션 서버 |
| RDS | MySQL 8.0, db.t3.micro | 데이터베이스 |
| EIP | Elastic IP | 고정 IP 주소 |
| Route 53 | DNS | fashion-ai.com |
| ACM | SSL 인증서 | HTTPS 암호화 |
| S3 | Standard | 이미지 저장소 |

#### 서버 구성 (EC2 내부)

**Layer 1: Nginx (Port 80, 443)**
- 역할: Reverse Proxy, SSL Termination, Static File Server
- 설치 경로: `/etc/nginx/`
- 설정 파일: `/etc/nginx/sites-available/`

**경로별 라우팅**:
```
/                        → /var/www/html (React)
/api/v1/ai/*             → 127.0.0.1:8000 (FastAPI)
/api/v1/*                → 127.0.0.1:8080 (Spring Boot)
```

**Layer 2: FastAPI (Port 8000)**
- 역할: AI 추천 엔진, 이미지 처리
- 설치 경로: `/opt/fashion-api/`
- 프로세스 관리: systemd (fashion-api.service)
- 실행: Uvicorn ASGI Server

**Layer 3: Spring Boot (Port 8080)**
- 역할: 사용자 관리, 인증, 옷장 관리, SNS 기능
- 설치 경로: `/opt/fashion-app/`
- 프로세스 관리: systemd (fashion-app.service)
- 실행: Embedded Tomcat

**Layer 4: RDS MySQL (Port 3306)**
- Endpoint: fashion-db.xxx.rds.amazonaws.com
- Storage: 20GB GP3
- Backup: 자동 백업 (7일 보관)
- Multi-AZ: 비활성화 (비용 절감)

#### 보안 구성

**EC2 Security Group**:

| Type | Port | Source | 설명 |
|------|------|--------|------|
| SSH | 22 | 개발팀 IP만 | 배포 및 관리용 |
| HTTP | 80 | 0.0.0.0/0 | HTTPS로 리다이렉트 |
| HTTPS | 443 | 0.0.0.0/0 | 웹 트래픽 |

**RDS Security Group**:

| Type | Port | Source | 설명 |
|------|------|--------|------|
| MySQL | 3306 | EC2 SG만 | DB 접근 제한 |

**핵심 보안 원칙**:
- RDS는 Private Subnet에 위치 (인터넷 접근 불가)
- FastAPI/Spring Boot 포트는 외부 노출 안 함
- 모든 웹 트래픽은 HTTPS 강제
- SSH는 개발팀 IP만 허용

---

### 2.2 배포 대상 컴포넌트

#### 1. React (프론트엔드)

**기술 스택**:
- React 18.2
- Vite 5.x (빌드 도구)
- TypeScript 5.x
- TailwindCSS 3.x

**배포 위치**:
```
/var/www/html/
├── index.html
├── assets/
│   ├── index-[hash].js
│   └── index-[hash].css
└── favicon.ico
```

**빌드 프로세스** (로컬 PC):
```bash
cd ~/fashion-frontend
npm install
npm run build
# 결과: ./dist/ 디렉토리 (약 2~3MB)
# 소요 시간: 3~5분
```

**배포 영향**:
- Nginx 재시작 필요
- 배포 중 프론트엔드 접근 불가

---

#### 2. FastAPI (백엔드 - AI 기능)

**기술 스택**:
- Python 3.11
- FastAPI 0.104
- Uvicorn (ASGI 서버)
- SQLAlchemy 2.x
- Alembic (DB 마이그레이션)

**담당 기능**:
- AI 스타일 추천 엔진
- 이미지 처리 (배경 제거, 자동 태깅)
- OpenAI API 연동

**배포 위치**:
```
/opt/fashion-api/
├── main.py
├── requirements.txt
├── .env (환경 변수)
├── app/
├── alembic/
│   └── versions/
└── logs/
```

**프로세스 관리**:
```bash
# systemd 서비스로 관리
sudo systemctl start fashion-api.service
sudo systemctl stop fashion-api.service
sudo systemctl status fashion-api.service
```

**헬스체크**:
```bash
curl http://localhost:8000/health
# 응답: {"status":"ok","version":"1.2.0"}
```

---

#### 3. Spring Boot (백엔드 - 핵심 기능)

**기술 스택**:
- Java 17
- Spring Boot 3.2
- Spring Security (인증)
- Spring Data JPA
- Flyway (DB 마이그레이션)
- Gradle 8.x

**담당 기능**:
- 사용자 인증 (JWT)
- 옷장 관리 (CRUD)
- SNS 기능 (팔로우, 좋아요, 댓글)
- 피드 관리

**배포 위치**:
```
/opt/fashion-app/
├── fashion-app.jar (실행 가능한 JAR)
├── application-prod.yml
└── logs/
```

**빌드 프로세스** (로컬 PC):
```bash
cd ~/fashion-backend-spring
./gradlew clean bootJar
# 결과: build/libs/fashion-app-1.2.0.jar (약 50~80MB)
# 소요 시간: 5~7분
```

**프로세스 관리**:
```bash
sudo systemctl start fashion-app.service
sudo systemctl stop fashion-app.service
sudo systemctl status fashion-app.service
```

**헬스체크**:
```bash
curl http://localhost:8080/actuator/health
# 응답: {"status":"UP"}
```

---

#### 4. RDS MySQL (데이터베이스)

**데이터베이스 구조**:
```
fashion_db
├── users (사용자 정보)
├── closet_items (옷장 아이템)
├── outfits (코디 조합)
├── posts (SNS 게시물)
├── follows (팔로우 관계)
├── likes (좋아요)
├── comments (댓글)
├── recommendations (AI 추천 이력)
├── flyway_schema_history (Spring Boot 마이그레이션)
└── alembic_version (FastAPI 마이그레이션)
```

**마이그레이션 도구**:

| 도구 | 사용처 | 실행 시점 |
|------|--------|----------|
| Alembic | FastAPI | 수동 실행 필요 |
| Flyway | Spring Boot | 애플리케이션 시작 시 자동 |

**⚠️ 중요: 마이그레이션 순서**
```
1. Alembic 마이그레이션 실행 (FastAPI)
2. Spring Boot 서비스 재시작 (Flyway 자동 실행)
```

**백업 전략**:
- 자동 백업: 매일 04:00 KST (7일 보관)
- 수동 백업: 배포 직전 스냅샷 생성
- 롤백: 배포 직전 스냅샷에서 복원

---

#### 컴포넌트 의존성

**배포 순서의 중요성**:
```
Nginx 중단 → 전체 서비스 접근 불가
FastAPI 중단 → AI 추천 기능만 불가
Spring Boot 중단 → 로그인, 옷장 관리 불가
DB 마이그레이션 → 전체 읽기/쓰기 잠시 중단
```

**결론**: 순차적 중단이 필요하므로 Big Bang 방식 불가피

---

## 3. 배포 절차

### 3.1 배포 프로세스 흐름

**전체 타임라인**:

| 시간 | 단계 | 소요 시간 | 누적 시간 |
|------|------|----------|----------|
| D-1 17:00 | 사전 준비 | 15분 | - |
| 22:00 | 점검 모드 전환 | 2분 | 2분 |
| 22:02 | 로컬 빌드 (병렬) | 7분 | 9분 |
| 22:09 | 파일 전송 | 3분 | 12분 |
| 22:12 | FastAPI 배포 | 6분 | 18분 |
| 22:18 | Spring Boot 배포 | 8분 | 26분 |
| 22:26 | React 배포 | 3분 | 29분 |
| 22:29 | 배포 검증 | 5분 | 34분 |
| 22:34 | 서비스 재개 | 1분 | 35분 |
| 22:35 | 배포 완료 | - | - |

**총 다운타임**: 35분 (22:00 ~ 22:35)

---

### 3.2 사전 준비 (D-1)

**수행 시점**: 배포 전날 17:00까지  
**담당자**: 인프라 담당 + 개발 리드  
**소요 시간**: 15분

#### 체크리스트

```
□ 1. Git 버전 태깅
   $ git checkout main
   $ git pull origin main
   $ git tag -a v1.2.0 -m "Release v1.2.0"
   $ git push origin v1.2.0

□ 2. RDS 백업
   - AWS Console → RDS → Take Snapshot
   - 이름: fashion-db-pre-deploy-YYYYMMDD
   - 스냅샷 ID 기록: _________________

□ 3. 배포 공지
   - Slack #dev-general 채널 공지
   - 베타 테스터 이메일 발송

□ 4. 환경 변수 검토
   FastAPI .env:
   □ DATABASE_URL
   □ OPENAI_API_KEY
   □ AWS_ACCESS_KEY_ID
   □ S3_BUCKET_NAME
   
   Spring Boot application-prod.yml:
   □ spring.datasource.url
   □ jwt.secret
   □ aws.credentials

□ 5. 접속 정보 확인
   - SSH Key: ~/.ssh/fashion-prod-key.pem
   - EC2 IP 접속 테스트 성공
   - Git pull 가능 확인

□ 6. 긴급 연락망
   - 배포 책임자: _______ (연락처: _________)
   - 보조 담당자: _______ (연락처: _________)
```

---

### 3.3 배포 실행 (D-Day)

#### 3.3.1 점검 모드 전환 (2분)

**목적**: 사용자에게 점검 중임을 알리고 배포 작업 시작

```bash
# EC2 접속
ssh -i ~/.ssh/fashion-prod-key.pem ubuntu@13.125.xxx.xxx

# Nginx 점검 페이지 활성화
sudo ln -sf /etc/nginx/sites-available/maintenance /etc/nginx/sites-enabled/default
sudo systemctl reload nginx

# 브라우저에서 확인
# → "서비스 점검 중입니다" 페이지 표시 확인
```

✅ **체크포인트**: 점검 페이지 정상 표시

**⏱️ 서비스 중단 시작: 22:00**

---

#### 3.3.2 React 배포 (10분)

**Step 1: 로컬 빌드 (5분)**

```bash
# 로컬 PC에서
cd ~/fashion-frontend
git fetch --all
git checkout v1.2.0
npm install  # package.json 변경 시만
npm run build

# 빌드 확인
ls -lh dist/
# index.html, assets/ 폴더 확인
```

✅ **체크포인트**: dist/ 디렉토리 생성 확인

**Step 2: 파일 백업 (1분)**

```bash
# 서버에서
ssh -i ~/.ssh/fashion-prod-key.pem ubuntu@13.125.xxx.xxx
sudo cp -r /var/www/html /var/www/html.backup.$(date +%Y%m%d%H%M%S)
```

✅ **체크포인트**: 백업 디렉토리 생성 확인

**Step 3: 파일 전송 (2분)**

```bash
# 로컬 PC에서
cd ~/fashion-frontend
rsync -avz --progress \
  -e "ssh -i ~/.ssh/fashion-prod-key.pem" \
  ./dist/ \
  ubuntu@13.125.xxx.xxx:/tmp/react-build/
```

✅ **체크포인트**: "speedup is 1.00" 메시지 확인

**Step 4: 파일 이동 (2분)**

```bash
# 서버에서
sudo rm -rf /var/www/html/*
sudo mv /tmp/react-build/* /var/www/html/
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html

# 확인
ls -la /var/www/html/
# 소유자가 www-data인지 확인
```

✅ **체크포인트**: 파일 권한 정상 설정

---

#### 3.3.3 FastAPI 배포 (8분)

**Step 1: 코드 백업 (1분)**

```bash
ssh -i ~/.ssh/fashion-prod-key.pem ubuntu@13.125.xxx.xxx
sudo cp -r /opt/fashion-api /opt/fashion-api.backup.$(date +%Y%m%d%H%M%S)
```

**Step 2: 코드 업데이트 (1분)**

```bash
cd /opt/fashion-api
sudo git fetch --all
sudo git checkout v1.2.0
sudo git log -1 --oneline  # 버전 확인
```

✅ **체크포인트**: 올바른 버전 태그 확인

**Step 3: 의존성 업데이트 (필요 시, 2분)**

```bash
cd /opt/fashion-api
source venv/bin/activate
pip install -r requirements.txt --break-system-packages
```

**Step 4: 환경 변수 확인 (1분)**

```bash
sudo nano /opt/fashion-api/.env

# 필수 항목 체크:
# DATABASE_URL=...
# OPENAI_API_KEY=...
# AWS_ACCESS_KEY_ID=...
# S3_BUCKET_NAME=...
```

✅ **체크포인트**: 모든 환경 변수 존재

**Step 5: DB 마이그레이션 ⚠️ (2분)**

```bash
cd /opt/fashion-api
source venv/bin/activate

# 현재 버전 확인
alembic current

# 마이그레이션 실행
alembic upgrade head

# 결과 확인
alembic current
```

✅ **체크포인트**: 에러 없이 마이그레이션 완료

**Step 6: 서비스 재시작 (1분)**

```bash
sudo systemctl stop fashion-api.service
sudo systemctl start fashion-api.service
sudo systemctl status fashion-api.service
# "active (running)" 확인

# 헬스체크
curl http://localhost:8000/health
# {"status":"ok"} 확인
```

✅ **체크포인트**: 서비스 정상 시작

---

#### 3.3.4 Spring Boot 배포 (12분)

**Step 1: 로컬 빌드 (7분)**

```bash
# 로컬 PC에서
cd ~/fashion-backend-spring
git fetch --all
git checkout v1.2.0
./gradlew clean bootJar

# 빌드 확인
ls -lh build/libs/
# fashion-app-1.2.0.jar 생성 확인 (50~80MB)
```

✅ **체크포인트**: JAR 파일 생성 확인

**Step 2: JAR 백업 (1분)**

```bash
# 서버에서
ssh -i ~/.ssh/fashion-prod-key.pem ubuntu@13.125.xxx.xxx
sudo cp /opt/fashion-app/fashion-app.jar \
  /opt/fashion-app/fashion-app.jar.backup.$(date +%Y%m%d%H%M%S)
```

**Step 3: JAR 전송 (2분)**

```bash
# 로컬 PC에서
cd ~/fashion-backend-spring
scp -i ~/.ssh/fashion-prod-key.pem \
  build/libs/fashion-app-1.2.0.jar \
  ubuntu@13.125.xxx.xxx:/tmp/
```

✅ **체크포인트**: 100% 전송 완료

**Step 4: JAR 교체 및 재시작 (2분)**

```bash
# 서버에서
sudo mv /tmp/fashion-app-1.2.0.jar /opt/fashion-app/fashion-app.jar
sudo systemctl stop fashion-app.service
sudo systemctl start fashion-app.service

# 상태 확인
sudo systemctl status fashion-app.service
# "active (running)" 확인
```

✅ **체크포인트**: 서비스 정상 시작

**Step 5: Flyway 마이그레이션 확인 (자동)**

```bash
# 로그에서 Flyway 확인
sudo journalctl -u fashion-app.service -n 50 --no-pager | grep Flyway

# 출력 예시:
# INFO  [Flyway] Successfully applied 2 migrations
```

✅ **체크포인트**: 마이그레이션 성공 로그 확인

**Step 6: 헬스체크**

```bash
curl http://localhost:8080/actuator/health
# {"status":"UP"} 확인
```

✅ **체크포인트**: 헬스체크 성공

---

#### 3.3.5 배포 검증 (5분)

**API 헬스체크**:

```bash
# FastAPI
curl http://localhost:8000/health
# 예상: {"status":"ok","version":"1.2.0"}

# Spring Boot
curl http://localhost:8080/actuator/health
# 예상: {"status":"UP"}
```

**주요 기능 테스트**:

```bash
# 1. 로그인 API
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"test123"}'
# 예상: JWT 토큰 반환

# 2. 옷장 조회 API
curl http://localhost:8000/api/v1/closet/items \
  -H "Authorization: Bearer [토큰]"
# 예상: 옷장 아이템 목록 반환

# 3. AI 추천 API
curl http://localhost:8000/api/v1/ai/recommend?style=casual
# 예상: 추천 결과 반환
```

**데이터베이스 연결 확인**:

```bash
mysql -h fashion-db.xxx.rds.amazonaws.com -u admin -p
# 접속 성공 확인
SHOW DATABASES;
USE fashion_db;
SHOW TABLES;
```

✅ **체크포인트**: 모든 테스트 통과

---

#### 3.3.6 서비스 재개 (1분)

```bash
# Nginx 실제 서비스로 전환
sudo ln -sf /etc/nginx/sites-available/production /etc/nginx/sites-enabled/default
sudo systemctl reload nginx
```

**브라우저 확인**:
1. https://fashion-ai.com 접속
2. 메인 페이지 정상 로딩 확인
3. 로그인 기능 테스트
4. 옷장 페이지 확인

✅ **체크포인트**: 서비스 정상 동작

**⏱️ 서비스 중단 종료: 22:35**

---

**배포 완료 공지**:

```
Slack #dev-general:
@channel v1.2.0 배포 완료되었습니다.
- 배포 시간: 22:00~22:35 (35분)
- 주요 변경: AI 추천 성능 개선
- 특이사항: 없음
```

---

### 3.4 배포 체크리스트

**배포 당일 인쇄용 체크리스트**

```
┌─────────────────────────────────────────────────────────┐
│     AI 패션 스타일링 서비스 배포 체크리스트             │
│                                                          │
│  배포 일시: 2026년 __월 __일 22:00                       │
│  배포 버전: v________                                    │
│  배포 담당: ______________                               │
│  보조 담당: ______________                               │
└─────────────────────────────────────────────────────────┘

[ ] 사전 준비 완료 (D-1)
    [ ] Git 태그 생성
    [ ] RDS 스냅샷 백업
    [ ] 배포 공지 발송
    [ ] 환경 변수 검토

[ ] 점검 모드 전환 (22:00)
    [ ] EC2 SSH 접속
    [ ] Nginx 점검 모드 활성화
    [ ] 점검 페이지 표시 확인

[ ] React 배포 (10분)
    [ ] 로컬 빌드 완료
    [ ] 파일 백업 완료
    [ ] 파일 전송 완료
    [ ] 권한 설정 완료

[ ] FastAPI 배포 (8분)
    [ ] 코드 백업
    [ ] Git checkout v____
    [ ] Alembic 마이그레이션 성공
    [ ] 서비스 재시작
    [ ] /health 헬스체크 OK

[ ] Spring Boot 배포 (12분)
    [ ] JAR 빌드 완료
    [ ] JAR 백업
    [ ] JAR 전송 완료
    [ ] 서비스 재시작
    [ ] Flyway 마이그레이션 성공
    [ ] /actuator/health UP

[ ] 배포 검증 (5분)
    [ ] FastAPI 헬스체크
    [ ] Spring 헬스체크
    [ ] 로그인 API 테스트
    [ ] 옷장 조회 테스트
    [ ] AI 추천 테스트
    [ ] DB 연결 확인

[ ] 서비스 재개 (1분)
    [ ] Nginx 실제 서비스 전환
    [ ] 브라우저 접속 확인
    [ ] 주요 기능 정상 동작

[ ] 배포 완료
    [ ] Slack 공지
    [ ] 배포 일지 기록
    [ ] 모니터링 시작 (1시간)

─────────────────────────────────────────────────────────
시간 기록:
배포 시작: 22:__
서비스 재개: 22:__
배포 완료: 22:__
총 다운타임: ___분

특이사항:
_________________________________________________________
_________________________________________________________
```

---

## 4. 롤백 및 장애 대응

### 4.1 롤백 절차

#### 롤백 판단 기준

다음 상황 발생 시 **즉시 롤백 결정**:

| 상황 | 판단 기준 | 대응 |
|------|----------|------|
| API 오류율 급증 | 5분간 에러율 > 5% | 즉시 롤백 |
| 데이터베이스 연결 실패 | 연속 3회 연결 실패 | 즉시 롤백 |
| 프론트엔드 White Screen | 메인 페이지 로딩 실패 | 즉시 롤백 |
| 로그인 불가 | 로그인 API 응답 없음 | 즉시 롤백 |
| 치명적 보안 이슈 발견 | 데이터 유출 가능성 | 즉시 롤백 |

**롤백 결정 시간**: 배포 후 **10분 이내** 판단

#### 롤백 실행 (15~20분)

**Step 1: 점검 모드 재전환 (1분)**

```bash
sudo ln -sf /etc/nginx/sites-available/maintenance /etc/nginx/sites-enabled/default
sudo systemctl reload nginx
```

**Step 2: 백엔드 롤백 (8분)**

```bash
# Spring Boot 롤백
sudo systemctl stop fashion-app.service
sudo cp /opt/fashion-app/fashion-app.jar.backup.* /opt/fashion-app/fashion-app.jar
sudo systemctl start fashion-app.service

# FastAPI 롤백
sudo systemctl stop fashion-api.service
sudo rm -rf /opt/fashion-api
sudo cp -r /opt/fashion-api.backup.* /opt/fashion-api
sudo systemctl start fashion-api.service

# 헬스체크
curl http://localhost:8000/health
curl http://localhost:8080/actuator/health
```

**Step 3: 프론트엔드 롤백 (2분)**

```bash
sudo rm -rf /var/www/html/*
sudo cp -r /var/www/html.backup.*/* /var/www/html/
```

**Step 4: 데이터베이스 롤백 (필요 시, 5~10분)**

⚠️ **경고**: 최후의 수단, 데이터 손실 가능

```
AWS Console → RDS → Restore from Snapshot
→ fashion-db-pre-deploy-YYYYMMDD 선택
→ 복원 (5~10분 소요)
```

**Step 5: 검증 및 서비스 재개 (3분)**

```bash
# 헬스체크
curl http://localhost:8000/health
curl http://localhost:8080/actuator/health

# Nginx 실제 서비스 전환
sudo ln -sf /etc/nginx/sites-available/production /etc/nginx/sites-enabled/default
sudo systemctl reload nginx
```

**Step 6: 롤백 완료 공지**

```
Slack #dev-general:
@channel 긴급 롤백 완료
- 롤백 사유: [사유 기재]
- 이전 버전: v1.1.0
- 서비스 정상화 완료
- 원인 분석 후 재배포 예정
```

---

### 4.2 주요 장애 시나리오

#### 시나리오 1: 환경 변수 누락

**증상**:
```
FastAPI 시작 실패
로그: KeyError: 'DATABASE_URL'
```

**원인**:
- .env 파일에서 DATABASE_URL 누락

**해결**:
```bash
# 1. 환경 변수 추가
sudo nano /opt/fashion-api/.env
# DATABASE_URL=mysql://... 추가

# 2. 서비스 재시작
sudo systemctl restart fashion-api.service

# 3. 헬스체크
curl http://localhost:8000/health
```

**예방**:
- 배포 전 환경 변수 체크리스트 의무화
- .env.example 파일과 비교하는 스크립트 작성

---

#### 시나리오 2: 데이터베이스 마이그레이션 실패

**증상**:
```
Alembic 마이그레이션 에러
sqlalchemy.exc.OperationalError: (1062, "Duplicate entry")
```

**원인**:
- 중복 데이터로 인한 UNIQUE 제약 위반

**해결**:
```bash
# 1. 즉시 롤백 결정
# 2. 이전 버전으로 복구
# 3. 마이그레이션 스크립트 수정 후 재배포
```

**예방**:
- 개발 환경에서 프로덕션 DB 복사본으로 마이그레이션 사전 테스트
- 마이그레이션 스크립트에 롤백 코드 포함

---

#### 시나리오 3: 파일 전송 중 네트워크 끊김

**증상**:
```
rsync 전송 중 "Connection reset by peer"
```

**해결**:
```bash
# rsync는 이어서 전송 가능
rsync -avz --progress \
  -e "ssh -i ~/.ssh/fashion-prod-key.pem" \
  ./dist/ \
  ubuntu@13.125.xxx.xxx:/tmp/react-build/

# 전송 완료 후 체크섬 확인
md5sum ./dist/index.html
ssh ubuntu@ec2 "md5sum /tmp/react-build/index.html"
# 두 값이 동일해야 함
```

**예방**:
- 모바일 핫스팟 준비
- 배포 시작 전 네트워크 안정성 확인

---

#### 시나리오 4: 서비스 재시작 후 포트 충돌

**증상**:
```
systemctl start fashion-app.service 실패
로그: "Address already in use: bind"
```

**원인**:
- 이전 프로세스가 완전히 종료되지 않음

**해결**:
```bash
# 1. 포트 사용 프로세스 확인
sudo lsof -i :8080

# 2. 강제 종료
sudo kill -9 [PID]

# 3. 서비스 재시작
sudo systemctl start fashion-app.service
```

**예방**:
- systemd 서비스 설정에 TimeoutStopSec=30 추가
- 재시작 전 포트 사용 여부 확인

---

#### 시나리오 5: Nginx 설정 오류

**증상**:
```
sudo nginx -t
nginx: [emerg] unknown directive "proxy_pass" in /etc/nginx/sites-enabled/default:42
```

**해결**:
```bash
# 1. 설정 파일 롤백
sudo cp /etc/nginx/sites-available/production.backup /etc/nginx/sites-available/production

# 2. 심볼릭 링크 재생성
sudo ln -sf /etc/nginx/sites-available/production /etc/nginx/sites-enabled/default

# 3. 테스트 및 재시작
sudo nginx -t
sudo systemctl reload nginx
```

**예방**:
- Nginx 설정 변경 시 반드시 `nginx -t`로 문법 검사
- 설정 파일 백업 자동화

---

## 5. 개선 계획

### 5.1 현 방식의 한계 지표

#### 정량적 한계 분석

**현재 vs 목표 지표**:

| 지표 | 현재 (Big Bang) | Blue-Green 목표 | CI/CD 목표 |
|------|----------------|-----------------|------------|
| 서비스 다운타임 | 35분 | 0분 | 0분 |
| 배포 소요 시간 | 40분 | 25분 | 5~10분 |
| 인적 오류율 | 20% | 10% | <2% |
| 롤백 시간 | 15~20분 | 5분 | 2분 (자동) |
| 배포 가능 빈도 | 주 1~2회 | 일 1~2회 | 시간당 여러 번 |
| 배포 담당자 | 1명 | 2명 | 전체 개발자 |

#### 확장성 한계

**임계점 계산**:

| 시나리오 | 임계점 | 예상 도달 시점 | 현 방식 대응 |
|---------|--------|---------------|------------|
| 사용자 수 | 3,000명 | 출시 후 3~4개월 | ❌ 불가능 |
| 배포 빈도 | 주 3회 | 출시 후 2~3개월 | ❌ 불가능 |
| 개발팀 규모 | 5명 이상 | 출시 후 6개월 | ⚠️ 어려움 |
| 트래픽 | 시간당 1,000 요청 | 출시 후 4~5개월 | ❌ 불가능 |

**결론**: **출시 후 3개월이 전환 시점**

---

### 5.2 다음 단계 전환 시점

#### 2단계: Blue-Green 배포 전환

**전환 조건 (2개 이상 충족 시)**:

- [ ] 일일 활성 사용자(DAU) 3,000명 이상
- [ ] 배포 빈도 주 3회 이상
- [ ] 최근 3개월 내 배포 실패 2회 이상
- [ ] 다운타임으로 인한 고객 불만 접수
- [ ] 개발팀 5명 이상

**예상 효과**:
- 다운타임: 35분 → 0분 (무중단)
- 롤백 시간: 15분 → 5분
- 배포 안정성: 20% 오류 → 10% 오류

**필요 투자**:
- 추가 EC2 1대 (Blue-Green 환경)
- 비용: 월 +$50
- 구축 시간: 1~2주

---

#### 3단계: CI/CD 자동화 전환

**전환 조건 (3개 이상 충족 시)**:

- [ ] 일일 활성 사용자(DAU) 10,000명 이상
- [ ] 배포 빈도 일 2회 이상
- [ ] 멀티 리전 확장 계획
- [ ] 마이크로서비스 아키텍처 전환
- [ ] 개발팀 10명 이상

**예상 효과**:
- 배포 시간: 40분 → 5~10분
- 자동 테스트 및 검증
- 전체 개발자 배포 권한
- 배포 이력 자동 추적

**필요 투자**:
- Jenkins 또는 GitHub Actions
- 테스트 자동화 구축
- 비용: 월 +$100
- 구축 시간: 2~3주

---

#### 로드맵

```
[현재] Big Bang 수작업 배포
  ↓ (3~4개월, 사용자 3,000명)
[2단계] Blue-Green 무중단 배포
  ↓ (6개월, 사용자 10,000명)
[3단계] CI/CD 자동화 파이프라인
  ↓ (1년, 사용자 50,000명)
[4단계] 멀티 리전 + Kubernetes
```

---

## 부록

### A. 긴급 연락망

| 역할 | 이름 | 연락처 | 비상 연락처 |
|------|------|--------|------------|
| 배포 책임자 (인프라) | 홍길동 | 010-1234-5678 | Slack DM |
| 백엔드 (Spring) | 김철수 | 010-2345-6789 | - |
| 백엔드 (FastAPI) | 이영희 | 010-3456-7890 | - |
| 프론트엔드 | 박민수 | 010-4567-8901 | - |
| PM | 최지훈 | 010-5678-9012 | - |

**배포 중 긴급 상황**:
1. Slack #emergency-deploy 채널에 @channel
2. 배포 책임자에게 즉시 전화
3. 5분 내 응답 없으면 차순위자 연락

---

### B. 주요 명령어 모음

**서비스 관리**:
```bash
# FastAPI
sudo systemctl start/stop/restart/status fashion-api.service
sudo journalctl -u fashion-api.service -f

# Spring Boot
sudo systemctl start/stop/restart/status fashion-app.service
sudo journalctl -u fashion-app.service -f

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
tail -f /opt/fashion-api/logs/app.log

# Spring Boot
tail -f /opt/fashion-app/logs/application.log

# Nginx
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

---

### C. 배포 이력 기록 양식

| 날짜 | 버전 | 담당자 | 다운타임 | 성공 여부 | 주요 이슈 | 비고 |
|------|------|--------|----------|-----------|-----------|------|
| 2026.01.05 | v1.2.0 | 홍길동 | 35분 | ✅ 성공 | 없음 | - |
| | | | | | | |

---

**문서 종료**

이 문서는 출시 후 3개월마다 검토하고, Blue-Green 또는 CI/CD 전환 시 갱신합니다.
