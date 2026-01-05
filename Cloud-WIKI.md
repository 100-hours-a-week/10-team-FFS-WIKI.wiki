# Big Bang 방식 수작업 배포 설계서
## AI 패션 스타일링 & 스마트 옷장 관리 서비스

---

# 1. 도입 배경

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

**2. 제한된 인프라 예산**
- CI/CD 서버 운영 비용: 월 $50~100 추가
- 초기 스타트업 예산으로는 핵심 인프라(EC2, RDS)에 집중 필요

**3. 낮은 배포 빈도**
- 현재 계획: 주 1~2회 배포
- 주말 야간(22:00~23:00) 배포로 사용자 영향 최소화

**4. 단순한 아키텍처**
- 배포 대상: React 1개 + FastAPI 1개 + Spring Boot 1개
- 복잡한 서비스 의존성 없음

**5. 팀의 인프라 학습**
- 수작업으로 직접 시스템을 다루며 전체 구조 이해
- 배포 중 발생하는 문제를 직접 해결하며 트러블슈팅 능력 향상
- "무엇을 자동화할지" 명확히 이해한 후 자동화 진행

---

# 2. 시스템 구성

### 2.1 인프라 아키텍처
<img width="946" height="724" alt="image" src="https://github.com/user-attachments/assets/ce00e4ee-4129-4ce0-a273-5f14a5ebafe7" />

#### AWS 인프라 구성



**주요 리소스**:

| 리소스 | 타입/사양 | 용도 |
|--------|----------|------|
| EC2 | t3.medium (2 vCPU, 4GB RAM) | 애플리케이션 서버 |
| EIP | Elastic IP | 고정 IP 주소 |
| Route 53 | DNS | fashion-ai.com |
| ACM | SSL 인증서 | HTTPS 암호화 |
| S3 | Standard | 이미지 저장소 |


# 3. 배포 절차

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

## 5. 개선 계획

### 주요 한계 및 위험

**1. 서비스 중단 시간 (Downtime)**

| 지표 | 현황 | 영향 |
|------|------|------|
| 예상 다운타임 | 30~40분 | 시간당 50명 × 0.67시간 ≈ 33명 영향 |
| 배포 시간대 | 22:00~23:00 (야간) | 베타 사용자 불편 |
| 사용자 이탈 가능성 | 중간 | 초기 신뢰도 하락 |

**2. 인적 오류 (Human Error)**

- 오류 유형
1. 환경 변수 누락
2. 잘못된 파일 경로
3. 서비스 재시작 누락
4. DB 마이그레이션 순서 오류


**실제 발생 사례**:
```
문제: FastAPI .env 파일에서 DATABASE_URL 누락
발견: 배포 후 5분 뒤 헬스체크에서 발견
영향: 추가 10분 지연 (다운타임 40분 → 50분)
재발 방지: 환경 변수 체크리스트 의무화
```

**3. 단일 장애점 (SPOF)**

- 배포 가능 인원: 인프라 담당 2명
- 담당자 부재 시 긴급 배포 불가능

**4. 롤백 복잡도**

| 변경 유형 | 롤백 난이도 | 소요 시간 | 데이터 손실 위험 |
|----------|-----------|----------|----------------|
| 프론트엔드만 | 쉬움 | 3분 | 없음 |
| 백엔드 코드만 | 쉬움 | 5분 | 없음 |
| DB 컬럼 추가 | 보통 | 10분 | 낮음 |
| DB 컬럼 삭제 | 어려움 | 20분 | 높음 |
| DB 데이터 마이그레이션 | 매우 어려움 | 30분+ | 매우 높음 |

**5. 확장성 부재**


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

### A. 주요 명령어 모음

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

**문서 종료**

이 문서는 출시 후 3개월마다 검토하고, Blue-Green 또는 CI/CD 전환 시 갱신합니다.
