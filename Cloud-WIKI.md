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
- CI/CD 서버 운영 비용: 월 $50~100 추가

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
```
월 총 시간 = 30일 × 24시간 × 60분 = 43,200분
가용률 = (43,200 - 210) / 43,200 × 100 = 99.51%
```

**목표 대비 분석:**
- 목표 가용률: 99.9% (월 43.2분 다운타임)
- 실제 가용률: 99.51% (월 210분 다운타임)
- **Gap: -0.39% (약 167분 초과)**

**비즈니스 영향:**
- 산업 표준(99.9%) 미달
- 배포 시간대(22:00~22:35) 완전 서비스 중단
- 사용자 이탈 및 신뢰도 저하 우려

**2. 인적 오류 (Human Error)**
- **오류 발생률**: 20% (최근 20회 배포 중 4회)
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

**5. 숨겨진 비용**
- 야간 배포 초과근무: 월 $400
- 장애 대응 시간: 월 $300
- 배포 지연 기회비용: 월 $500
- **연간 총 비용**: $16,800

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

# 4. 배포 절차

## 4.1 배포 프로세스 흐름

**전체 타임라인**:

| 시간 | 단계 | 소요 시간 | 누적 시간 |
|------|------|----------|----------|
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

## 4.2 배포 실행 

### 4.2.1 점검 모드 전환

**목적**: 사용자에게 점검 중임을 알리고 배포 작업 시작

```bash
# EC2 접속
ssh -i ~/.ssh/klosetlab-prod-key.pem ubuntu@13.125.xxx.xxx

# Nginx 점검 페이지 활성화
sudo ln -sf /etc/nginx/sites-available/maintenance /etc/nginx/sites-enabled/default
sudo systemctl reload nginx

# 브라우저에서 확인
# → "서비스 점검 중입니다" 페이지 표시 확인
```

✅ **체크포인트**: 점검 페이지 정상 표시

**⏱️ 서비스 중단 시작: 22:00**

---

### 4.2.2 React 배포

**Step 1: 로컬 빌드**

```bash
# 로컬 PC에서
cd ~/klosetlab-frontend
git fetch --all
git checkout v1.2.0
npm install  # package.json 변경 시만
npm run build

# 빌드 확인
ls -lh dist/
# index.html, assets/ 폴더 확인
```

✅ **체크포인트**: dist/ 디렉토리 생성 확인

**Step 2: 파일 백업**

```bash
# 서버에서
ssh -i ~/.ssh/klosetlab-prod-key.pem ubuntu@13.125.xxx.xxx
sudo cp -r /var/www/html /var/www/html.backup.$(date +%Y%m%d%H%M%S)
```

✅ **체크포인트**: 백업 디렉토리 생성 확인

**Step 3: 파일 전송**

```bash
# 로컬 PC에서
cd ~/klosetlab-frontend
rsync -avz --progress \
  -e "ssh -i ~/.ssh/klosetlab-prod-key.pem" \
  ./dist/ \
  ubuntu@13.125.xxx.xxx:/tmp/react-build/
```

✅ **체크포인트**: "speedup is 1.00" 메시지 확인

**Step 4: 파일 이동**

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

### 4.2.3 FastAPI 배포

**Step 1: 코드 백업**

```bash
ssh -i ~/.ssh/klosetlab-prod-key.pem ubuntu@13.125.xxx.xxx
sudo cp -r /opt/klosetlab-api /opt/klosetlab-api.backup.$(date +%Y%m%d%H%M%S)
```

**Step 2: 코드 업데이트**

```bash
cd /opt/klosetlab-api
sudo git fetch --all
sudo git checkout v1.2.0
sudo git log -1 --oneline  # 버전 확인
```

✅ **체크포인트**: 올바른 버전 태그 확인

**Step 3: 의존성 업데이트 (필요 시)**

```bash
cd /opt/klosetlab-api
source venv/bin/activate
pip install -r requirements.txt --break-system-packages
```

**Step 4: 환경 변수 확인**

```bash
sudo nano /opt/klosetlab-api/.env

# 필수 항목 체크:
# DATABASE_URL=...
# OPENAI_API_KEY=...
# AWS_ACCESS_KEY_ID=...
# S3_BUCKET_NAME=...
```

✅ **체크포인트**: 모든 환경 변수 존재

**Step 5: DB 마이그레이션**

```bash
cd /opt/klosetlab-api
source venv/bin/activate

# 현재 버전 확인
alembic current

# 마이그레이션 실행
alembic upgrade head

# 결과 확인
alembic current
```

✅ **체크포인트**: 에러 없이 마이그레이션 완료

**Step 6: 서비스 재시작**

```bash
sudo systemctl stop klosetlab-api.service
sudo systemctl start klosetlab-api.service
sudo systemctl status klosetlab-api.service
# "active (running)" 확인

# 헬스체크
curl http://localhost:8000/health
# {"status":"ok"} 확인
```

✅ **체크포인트**: 서비스 정상 시작

---

### 4.2.4 Spring Boot 배포

**Step 1: 로컬 빌드**

```bash
# 로컬 PC에서
cd ~/klosetlab-backend-spring
git fetch --all
git checkout v1.2.0
./gradlew clean bootJar

# 빌드 확인
ls -lh build/libs/
# klosetlab-app-1.2.0.jar 생성 확인 (50~80MB)
```

✅ **체크포인트**: JAR 파일 생성 확인

**Step 2: JAR 백업**

```bash
# 서버에서
ssh -i ~/.ssh/klosetlab-prod-key.pem ubuntu@13.125.xxx.xxx
sudo cp /opt/klosetlab-app/klosetlab-app.jar \
  /opt/klosetlab-app/klosetlab-app.jar.backup.$(date +%Y%m%d%H%M%S)
```

**Step 3: JAR 전송**

```bash
# 로컬 PC에서
cd ~/klosetlab-backend-spring
scp -i ~/.ssh/klosetlab-prod-key.pem \
  build/libs/klosetlab-app-1.2.0.jar \
  ubuntu@13.125.xxx.xxx:/tmp/
```

✅ **체크포인트**: 100% 전송 완료

**Step 4: JAR 교체 및 재시작**

```bash
# 서버에서
sudo mv /tmp/klosetlab-app-1.2.0.jar /opt/klosetlab-app/klosetlab-app.jar
sudo systemctl stop klosetlab-app.service
sudo systemctl start klosetlab-app.service

# 상태 확인
sudo systemctl status klosetlab-app.service
# "active (running)" 확인
```

✅ **체크포인트**: 서비스 정상 시작

**Step 5: Flyway 마이그레이션 확인 (자동)**

```bash
# 로그에서 Flyway 확인
sudo journalctl -u klosetlab-app.service -n 50 --no-pager | grep Flyway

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

### 4.2.5 배포 검증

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

✅ **체크포인트**: 모든 테스트 통과

---

### 4.2.6 서비스 재개

```bash
# Nginx 실제 서비스로 전환
sudo ln -sf /etc/nginx/sites-available/production /etc/nginx/sites-enabled/default
sudo systemctl reload nginx
```

**브라우저 확인**:
**1.** https://klosetlab.com 접속
**2.** 메인 페이지 정상 로딩 확인
**3.** 로그인 기능 테스트
**4.** 옷장 페이지 확인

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
