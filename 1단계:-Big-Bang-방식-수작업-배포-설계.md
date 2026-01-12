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

## 3.0 어떤 서비스 프로바이더를 선정할 것인가?
저희는 초기 제품 출시를 위해 빠르게 개발을 진행하고 있는 스타트업을 가정했습니다. 저희 제품은 자신의 옷을 사진을 찍어 등록하면, AI가 원하는 스타일에 맞게 코디를 추천해줍니다. 또, 자신이 원하는 스타일에 알맞은 옷을 추천해줍니다. 유저가 많이 유입되어 서비스가 커지면, 인스타그램과 같이 SNS 기능을 추가하여, 자신의 코디를 올리고 다른 사람의 코디 및 옷장을 살펴볼 수 있는 서비스를 제공할 예정입니다. 

현재 저희는 V1 개발 단계로, SNS 기능을 제외한 나머지 기능을 출시할 예정입니다. 즉, 자신의 옷을 등록하고 AI가 추천 코디를 해주는 기능과, AI가 유저가 원하는 스타일에 알맞은 옷을 추천해주는 기능을 제공할 예정입니다. 

AI 기능은 모델을 직접 만들어 서빙할 예정입니다.

우선 저희는 이 제품을 **소규모의 팀원, 소규모의 자원**으로 **빠르게 시장 검증**을 받는 것이 저희 목표입니다. 따라서 저희가 서비스 프로바이더를 선택한 기준은 다음과 같습니다. 

1. 비용
2. 학습 곡선 (복잡도)

비용을 선정한 이유는, 비용에는 

이에 맞춰, 각각의 특징을 살펴보겠습니다.

1. 비용

아래는 왼쪽부터 제품평 / vCPU / Memory(GB) /  시간당 비용 / 월 비용 입니다.

- 극 초반, 서비스의 출시를 위해 vCPU 2 / Memeory 4GB 인 인스턴스 기준으로 산정하였습니다.
- 디스크 볼륨 비용은 추가하지 않았습니다 (서버 비용에 비해 비교적 작은 비용을 차지하는 터라 서버 비용만 계산하였습니다)

AWS

- t3.medium / 2 / 4 / 59.21원 / 43,223원
- 크레딧: $200 USD (기본 $100 + 학습 과제 $100)
- **기간**: 60일
- 2[https://aws.amazon.com/ko/ec2/pricing/on-demand/](https://aws.amazon.com/ko/ec2/pricing/on-demand/)

GCP

- c4a-standard-1 / 1 / 4 / 63.91원 / 46,654원
- c4-highcpu-2 / 2 / 4 / 121.06원 / 88,374원
- 크레딧: $300 USD
- **기간**: 90일
- [https://cloud.google.com/compute/all-pricing#general-purpose-machine-type-family](https://cloud.google.com/compute/all-pricing#general-purpose-machine-type-family)

Azure

- B2pls v2 / 2 / 4 / 33.60원 / 24,528원
- **크레딧**: $200 USD
- **기간**: 30일
- [https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/)

NaverCloud

- c2-g2-h50 / 2 / 4 / 96원 / 69,120원
- **크레딧**: 100,000원
- **기간**: 90일
- [https://www.ncloud.com/v2/product/compute/server](https://www.ncloud.com/v2/product/compute/server)

KakaoCloud

- t1i.medium / 2 / 4 / 44.2원 / 31.824원
- **크레딧**: 없음
- [https://kakaocloud.com/services/virtual-machine/pricing](https://kakaocloud.com/services/virtual-machine/pricing)

KTCloud

- D1 표준 / 2 / 4 / 107원 / 77,300원
- 크레딧 : 500,000원
- 기간 : 90일
- [https://cloud.kt.com/product/productDetail?prodId=P000000005](https://cloud.kt.com/product/productDetail?prodId=P000000005)

NHNCloud (50GB 디스크 포함)

- m2.c2m4 / 2 / 4 / 93원 / 67,890원
- 크레딧 : 없음
- [https://www.nhncloud.com/kr/pricing](https://www.nhncloud.com/kr/pricing)

삼성SDS

- s2v2m4 / 2 / 4 / 103원 / 75,190원
- 크레딧 : 없음
- [https://cloud.samsungsds.com/serviceportal/pricing.html](https://cloud.samsungsds.com/serviceportal/pricing.html)

비용 순위를 매겨보면 다음과 같습니다. 

월 비용 순위 (낮은 순)

1. **Azure B2pls v2** - 24,528원
2. **KakaoCloud t1i.medium** - 31,824원
3. **AWS t3.medium** - 43,223원
4. **GCP c4a-standard-1** - 46,654원
5. **NHNCloud m2.c2m4** - 67,890원 (50GB 디스크 포함)
6. **NaverCloud c2-g2-h50** - 69,120원
7. **삼성SDS s2v2m4** - 75,190원
8. **KTCloud D1 표준** - 77,300원
9. **GCP c4-highcpu-2** - 88,374원

크레딧을 고려한 실질 비용 분석

크레딧과 기간을 고려하면 실제 부담 비용은 다르게 계산됩니다:

- **GCP c4a-standard-1**: 90일 무료 ($300 크레딧 > 90일 비용)
- **AWS t3.medium**: 60일 무료 ($200 크레딧 > 60일 비용)
- **Azure B2pls v2**: 30일 무료 ($200 크레딧 > 30일 비용)
- **KTCloud D1 표준**: 약 6.5개월 무료 (500,000원 크레딧)
- **NaverCloud**: 약 1.4개월 무료 (100,000원 크레딧)
- **KakaoCloud, NHNCloud, 삼성SDS**: 크레딧 없음

저희는 현재 **빅뱅 배포 구조를 약 한 달 정도 유지**할 예정입니다. 따라서 **한 달간 무료로 사용**할 수 있는 클라우드 서비스는 약 **GCP, AWS, Azure, KTCloud, NaverCloud**가 존재합니다. 

비용적인 측면에서는 위의 5가지 클라우드가 후보군이 됩니다. 

여기서 저희가 추가로 비교해볼 비용은, 기본적으로 저희에게 주어지는 AWS 100만원이라는 비용입니다. 현재 무료 크레딧을 통해 100만원 이상 제공하는 클라우드 프로바이더가 없으므로, 이 비용을 소중하게 사용해야 합니다. 따라서 해당 비용은 저희 서비스가 확장되어 EKS 도입 시 유용하게 사용되어야 하는 비용이라고 생각할 수 있습니다.

정리해보면, 저희는 크레딧을 약 한 달 간 제공받을 수 있는 위의 5가지 클라우드 프로바이더(GCP, AWS, Azure, KTCloud, NaverCloud) 중 한 곳을 생각해보는 것이 가장 효율적입니다. 학습 곡선에서는 이 5가지의 클라우드 프로바이더에 대해 알아보도록 하겠습니다.

1. 학습 곡선

저희는 **소규모 클라우드 팀원(2명)**이 인프라를 담당합니다. 또한, 빠른 제품 출시를 위해 **학습 곡선이 낮은** 서비스 프로바이더를 선정해야 합니다. 
학습 곡선이 낮은 클라우드 프로바이더를 선정하기 위해 아래와 같은 기준을 정해보았습니다.

1. 문서화 및 학습 자료
2. 사용자 인터페이스
3. 사용자 수 
4. 팀원의 클라우드 학습 수준

그럼 각각에 대해 살펴보도록 하겠습니다. 

1. 문서화 및 학습 자료
    - GCP
        - 공식 문서 한국어 제공
        - google skills를 통해 GCP 실습 제공
            - [https://www.skills.google/catalog?keywords=gcp&locale=](https://www.skills.google/catalog?keywords=gcp&locale=)
    - AWS
        - 공식 문서 한국어 제공
    - Azure
        - 공식 문서 한국어 제공
        - AWS와 비교해서 사용자들이 편하게 리소스 찾을 수 있도록 구성
    - KTCloud
        - 일부 (G cloud) 메뉴얼 미제공
    - NaverCloud
        - 한국어 기반 공식 문서 제공
    

1. 사용자 인터페이스
    - GCP, AWS, Azure 비교
        - reddit에서 GCP가 UI가 좋다는 의견이 많음
        - AWS는 서비스마다 UI가 달라 아쉽다는 의견
        - GCP > AWS > Azure 순
        - [https://www.reddit.com/r/devops/comments/1d3dxxq/which_cloud_has_the_best_user_experience_for/](https://www.reddit.com/r/devops/comments/1d3dxxq/which_cloud_has_the_best_user_experience_for/)
    
    - NaverCloud
        - 한국어 인터페이스로서 보기 수월함
    
    - KTCloud
        - 불친절한 콘솔
            - 서버 삭제 등의 행위를 한 서버씩 밖에 하지 못함
            - 서버 관리 항목에 정보가 제대로 표시되지 않는다
            
    
2. 사용자 수 
    - AWS, Azure, GCP
        - stacoverflow에서 ‘2025 Most used Cloud Platforms’ 의 순위입니다.
            - AWS : 48%
            - Azure : 27.8%
            - GCP : 25.1%
            
            위의 내용으로 보아, AWS와 같이 개발자들이 주로 사용하는 클라우드 프로바이더를 사용하면 더 많은 자료와 리소스를 얻을 수 있다고 판단할 수 있습니다.
            
            - [https://puf.io/posts/stack-overflow-survey-trends-2025/](https://puf.io/posts/stack-overflow-survey-trends-2025/)
    - NaverCloud, KTCloud
        - 햔실적으로 사용 경험자가 적어, 빠르게 개발하면서 생기는 문제를 해결하기 위해서는 더 많은 정보를 찾아보아야 합니다.
    
    1. 팀원의 클라우드 학습 수준
        - 현재 저희 팀원 2명 전부, AWS만을 사용해본 상태입니다. 다른 서비스를 사용할 때에는 조금 다른 용어들에 익숙해질 필요가 있습니다.

문서화 및 학습 자료는 KTCloud를 제외하면 다 준수한 문서화 수준을 갖고 있습니다. 추가로 GCP는 학습할 수 있는 콘솔까지 제공해주어 훨씬 편하게 학습할 수 있습니다.
사용자 인터페이스는, 직접 사용해보진 않았지만, reddit을 통해 GCP가 가장 깔끔하다는 후기가 많습니다.
사용자 수는 AWS가 압도적으로 많습니다.
저희 팀원은 AWS에 익숙한 상태입니다.

이를 종합해보면, 문서화도 잘 되어있고, 사용자 인터페이스가 적당하고, 사용자 수가 많아서 레퍼런스가 많고, 팀원이 빠르게 이해하고 적용할 수 있는 AWS가 적합해보입니다.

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

메모리가 가장 중요한 지표이기 때문에, 어느 정도의 메모리가 필요한 지 살펴보도록 하겠습니다.
현재 저희는 예상 DAU를 50으로 잡고 있습니다. 이때 최대 동시 사용자를 10명 정도 받는다고 생각하겠습니다.

그렇다면 10명은 어느 정도의 메모리를 필요로 할까요?
제가 개인 프로젝트로 진행했던 커뮤니티를 로컬에 띄운 뒤 부하테스트를 진행해보도록 하곘습니다.
콘솔에서 현재 프로젝트를 실행시키고 아래 명령어를 실행시킵니다.

```java
ps aux | grep java
top -pid 91690  
```

아무것도 동작하고 있지 않은 상태에서, 현재 차지하는 메모리는 288MB 입니다.

<img width="569" height="71" alt="image" src="https://github.com/user-attachments/assets/1a3e55c6-0309-42e4-9034-62d9ef64c416" />


여기에 k6를 이용해서 직접 부하테스트를 진행해보도록 하겠습니다.

- 10명의 가상 사용자
- 게시글 목록 조회 API 호출

를 생각하고, 부하테스트를 진행해보겠습니다.

```java
import http from 'k6/http';
import { check, sleep } from 'k6';

// 테스트 설정
export const options = {
  stages: [
    { duration: '30s', target: 10 },  // 30초 동안 10명까지 증가
    { duration: '1m', target: 10 },   // 1분 동안 10명 유지
    { duration: '10s', target: 0 },   // 10초 동안 0명으로 감소
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95%의 요청이 500ms 이하
  },
};

const BASE_URL = 'http://localhost:8080';

export default function () {
  // 게시글 목록 조회 API 호출
  const response = http.get(`${BASE_URL}/api/v1/posts?size=20`);

  check(response, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });

}
```

결과는 아래와 같습니다. 

<img width="565" height="64" alt="image" src="https://github.com/user-attachments/assets/bf7f78db-68a6-41c5-8354-c9fee64448c7" />


메모리가 304MB 까지 사용되었습니다. 
이전과 비교해보면
304 - 288  = 16MB 가 사용된 것을 알 수 있습니다. **즉 10명은 16MB가 사용된다는 것을 알 수 있습니다.**
이를 통해 **한 명의 사용자는 약 1.6MB의 메모리를 사용**하는 것을 확인하였습니다.

현재 저희 서버에 띄워야하는 애플리케이션의 고정 메모리가 3.3GB + 10명의 동시 접속자가 사용하는 메모리 16MB = 약 3.4GB 의 메모리를 넘긴다면, DAU 50 동시 접속자 수 10명은 충분히 가능합니다. 따라서 저희는 Memory가 4GB인 AWS의 t3.medium을 선택하였습니다.

<img width="530" height="236" alt="image" src="https://github.com/user-attachments/assets/d3531ebf-547a-4d3b-b671-ffa21f4ca60e" />


**현재 인스턴스 동시 접속자 수**
저희가 앞서 살펴봤듯, 한 명당 1.6MB의 메모리를 사용한다는 것을 알 수 있습니다.
현재 저희 Heap 메모리 크기를 1GB로 설정하였으므로, 1GB * 1.6MB = 약 62.5 명의 동시 사용자를 받을 수 있다는 것을 알 수 있습니다. 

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

# 4단계 : 어떤 웹서버를 선택할 것인가

저희는 현재 소규모 팀원, 소규모 자원으로 빠르게 배포를 진행하기 위해 단일 인스턴스 내에 모든 애플리케이션을 띄우는 빅뱅 배포를 선택했습니다. 이러한 특성을 생각해보면, 저희에게 웹서버를 선택한 중요한 기준은 3가지입니다.

1. 리소스 차지율
    - 단일 인스턴스 내 배포이므로, 웹서버는 최대한 리소스를 적게 먹어야 합니다. 저희의 메인 애플리케이션은 웹서버가 아니라 SpringBoot 입니다.
2. 운영 복잡도
    - 소규모 팀원이 쉽게 운영할 수 있어야 합니다.
3. 안정성
    - 소규모 팀원만 존재하기 때문에, 문제가 발생했을 때 문제 해결할 인력 자체가 부족합니다.
    - 문제 해결하는 것보다, 서비스 확장을 위한 비즈니스 관련 인력 분배가 더 중요합니다.

저희는 이 3가지 기준을 순차적으로 적용하여 다양한 웹서버 후보군을 평가했습니다.

### 1순위 기준: 리소스 효율성

**평가 대상**: Apache, Nginx, Lighttpd, Caddy, Traefik

단일 인스턴스 환경에서 메모리와 CPU는 제로섬 게임입니다. 웹서버가 소비하는 리소스는 곧 Spring Boot와 MySQL이 사용할 수 없는 리소스가 됩니다. 따라서 이 기준을 가장 우선적으로 적용했습니다.

**1.1 메모리 사용량 비교 (리버스 프록시 모드, 100 동시 접속 기준)**

| **웹서버** | **베이스 메모리** | **동시 접속당** | **100명 접속 시 합계 메모리** | **결과** |
| --- | --- | --- | --- | --- |
| Apache (prefork MPM) | 100MB | ~15MB | ~1,500MB | 탈락 |
| Apache (event MPM) | 50MB | ~2MB | **~250MB** | **합격** |
| **Nginx** | 30MB | ~2MB | **~230MB** | **합격** |
| Lighttpd | 20MB | ~1.5MB | **~180MB** | **합격** |
| Caddy | 80MB | ~5MB | ~580MB | 탈락 |
| Traefik | 120MB | ~3.4MB | ~460MB | 탈락 |

**탈락 사유:**

- **Caddy**: Nginx 대비 2.5배 메모리 사용량. Spring Boot와 MySQL이 공유할 메모리가 부족합니다.
- **Traefik**: 쿠버네티스 환경에 최적화되어 있으며, 단일 인스턴스에서는 불필요한 오버헤드가 발생합니다.
- **Apache (prefork MPM)**: 동시 접속당 15MB 사용으로, 100명 동시 접속 시 이미 1.5GB를 소비합니다.

**1.2 CPU 사용량 비교 (정적 파일 서빙, React 빌드 결과물)**

- 결론부터 말하면, CPU 사용량은 지금 단계에서는 고려하지 않아도 됩니다
    - 이유 1. 현재 CPU 효율이 가장 낮다고 평가받는 Apache를 고려해도 CPU는 충분히 남는다
    - 이유 2. t3.medium 기준 CPU 병목이 나타나기 전에 네트워크 병목이 발생한다

- 현재 피크 동시 사용자 50명 / 페이지 체류 시간 10초 / 한 페이지 당 정적 파일 5개 요청 가정
    - 필요 RPS = (동시 사용자 × 페이지당 파일 수) / 체류 시간
    - = (50 × 5) / 10
    - = 25 req/s

- Apache의 2MB 파일 RPS
    - ~200req/s

- 900개 요청을 처리할 수 있는데 25개의 요청만 처리하면 되므로, CPU는 충분히 남는다는 것을 알 수 있다.

- t3.medium 네트워크 대역폭:
    - baseline : 256MB/s
        - 2MB 파일 기준 최대 처리량:
        - 256MB/s ÷ 2MB = 약 125 req/s

- 웹서버가 RPS를 처리하기 전에, 네트워크 대역폭에서 병목 지점이 발생(900 < 125 이므로)하므로 웹서버의 CPU 사용량은 생각하지 않아도 됩니다.

즉, CPU 사용량은 고려 대상에서 제외해도 됩니다.

[참고사항]

- 정적 파일 :
    - 백분율 90에 해당하는 페이지 크키 : 약 10MB
    - 프로젝트 예상 페이지 크기 : 2MB
- RPS : 초당 처리할 수 있는 요청 수
    - 1초 동안 확보 가능한 총 CPU 시간(예산) / 요청 1개당 필요한 CPU 시간 (비용)
    - 현재 2코어 사용
- 동시 접속자 수 =  1명의 평균 응답 시간 * RPS

**1순위 기준 결과:**

- **합격**: Nginx, Lighttpd, Apache (event MPM)
- **탈락**: Caddy, Traefik, Apache (prefork)

### 2순위 기준: 운영 복잡도 (Learning Curve & Time to Production)

**평가 대상**: Nginx, Lighttpd, Apache (event MPM)

소규모 팀이 빠르게 배포해야 합니다. 웹서버 설정에 과도한 시간을 소비할 수 없으며, 문제 발생 시 빠르게 검색해서 30분 안에 해결할 수 있어야 합니다.

**2-1. 커뮤니티 지원 규모**

- 아래의 결과는 stackoverflow의 tag 검색을 통해 이루어졌습니다
- apache의 경우, apache-kafka와 같은 다른 검색어가 들어갈 수 있음을 유의해야 합니다.

| **웹서버** | **StackOverflow 질문** | **공식 문서** | **커뮤니티 활동도** |
| --- | --- | --- | --- |
| **Nginx** | ~50,000개 | 명확한 예제 중심 | 매우 활발 |
| Apache | ~80,000개 | 방대하지만 복잡 | 중간 (레거시 중심) |
| Lighttpd | ~2,500개 | 부족하고 outdated | 저조 |

**2-2. 설정 복잡도 (리버스 프록시 + 정적 파일 서빙)**

**Nginx 설정:**

```yaml
textserver {
    listen 80;
    
    # React 정적 파일
    location / {
        root /var/www/react;
        try_files $uri /index.html;
    }
    
    # Spring Boot API
    location /api {
        proxy_pass http://localhost:8080;
    }
}
```

→ **10줄, 5분 설정**

**Apache (event MPM) 설정:**

```yaml
text<VirtualHost *:80>
    DocumentRoot /var/www/react
    
    <Directory /var/www/react>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ProxyPreserveHost On
    ProxyPass /api http://localhost:8080/api
    ProxyPassReverse /api http://localhost:8080/api
    
    <IfModule mod_rewrite.c>
        RewriteEngine On
        RewriteRule ^index\.html$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.html [L]
    </IfModule>
</VirtualHost>
```

→ **20줄, 필요한 모듈 파악 및 활성화 필요, 30분 설정**

**Lighttpd 설정:**

- 문서가 부족하고 설정 방법 찾기 어려움
- 리버스 프록시 설정이 Nginx보다 복잡
- React SPA 라우팅 설정 레퍼런스 부족

**2순위 기준 결과:**

- **합격**: Nginx
- **탈락**: Apache (event MPM) - 설정 복잡도가 높고 모듈 관리 필요
- **탈락**: Lighttpd - 커뮤니티가 작아서 문제 해결 어려움

### 3순위 기준: 안정성

**평가 대상**: Nginx 

웹서버의 안정성은 아래와 같은 이유로 중요합니다.

1. 소규모 팀에서는 문제를 해결할 인력이 부족하다.
2. 서비스 성장 시기에 초기 사용자의 서비스 실 사용 경험이 중요하다. (잠재 고객을 끌어오는 역할을 할 수도 있고, 헤비 유저가 될 수도 있다)

참고로, 만약 2순위까지 여러 후보가 남았다면 이 기준에서 최종 선택을 하게 됩니다.

하지만 현재 nginx밖에 남지 않았으므로, 전체적으로 안정성에 대해 살펴보겠습니다.

3-1. 과부하 상황에서의 가용성


웹서버 | 동작 방식 | 과부하 시 대응 방식 | 결과
-- | -- | -- | --
Apache (Prefork MPM) | 1 요청 = 1 프로세스 |   |  
새 요청마다 Apache 프로세스 전체를 복제프로세스당 15MB 메모리 | 리소스 고갈로 멈춤 |   |  


<ul>
<li>256개 제한 도달 시 새 요청 받을 수 없음</li>
<li>대기 큐만 쌓이고 응답 없음</li>
<li>메모리 폭식 (200개 = 3GB) | 서버 정지, 재시작 필요 |
| <strong>Apache (Event MPM)</strong> | <strong>1 프로세스 = N 스레드</strong>
프로세스 내에서 스레드로 요청 처리Keep-Alive 효율 개선 | <strong>리소스 고갈 (느림)</strong></li>
<li>400개 제한 도달 시 대기</li>
<li>Prefork보다 낫지만 여전히 제한적</li>
<li>기본 설정으론 중부하도 실패 | 느려지다 멈춤 |
| <strong>Nginx</strong> | <strong>Event-Driven 비동기</strong>
1 Worker = 수천 개 연결 동시 처리
모든 작업을 이벤트로 처리 (블로킹 없음) | <strong>Fail-Fast (즉시 거부)</strong></li>
<li>worker_connections 제한 도달 시 즉시 거부</li>
<li>Connection Refused 반환- 수락한 요청은 빠르게 처리 (2ms) | <strong>99.99% 가용성 유지</strong> |
| <strong>Lighttpd</strong> | <strong>Event-Driven + Thread Pool</strong>
Event Loop로 연결 관리파일 읽기는 Thread Pool (64개) | <strong>Thread 고갈로 멈춤</strong></li>
<li>64개 스레드 모두 사용 시 대기- 대기 시간 4초 초과 → 타임아웃- 극한 상황에서 연결 실패 |  타임아웃, 테스트 실패 |
| <strong>Caddy</strong> | <strong>Goroutine 기반</strong>
1 요청 = 1 Goroutine 생성Go Runtime이 자동 관리 | <strong>Fail-Slow (모두 받고 죽음)</strong></li>
<li>제한 없이 모든 요청 수락- 메모리 1GB까지 폭발- GC 발동 → 모든 게 느려짐 (1228ms)- Spring Boot까지 연쇄 장애 | 42% 가용성, 시스템 다운 |
| <strong>Traefik</strong> | <strong>Goroutine 기반</strong>
Caddy와 동일 (Go 언어)K8s 연동 기능 추가 | <strong>Fail-Slow</strong>
Caddy와 동일한 GC 문제- 더 많은 메모리 사용 (서비스 디스커버리)- 단일 인스턴스에는 오버헤드 | 메모리 2배, 단일 서버 부적합 |</li>
</ul>
<!-- notionvc: 63739530-39e7-4d82-8957-4bfb8a5136c7 -->

**Nginx의 과부하 대응 메커니즘:**

Nginx는 과부하 상황에서 우아한 성능 저하(Graceful Degradation)를 구현합니다.

1. **요청 수락 제한**: **`worker_connections`** 설정으로 처리 가능한 최대 연결 수를 명시적으로 제한
2. **즉시 거부**: 제한을 초과하는 요청은 TCP 레벨에서 connection refused를 반환
3. **기존 연결 보호**: 이미 받은 요청은 끝까지 처리
4. **시스템 리소스 보호**: 메모리 사용량이 일정하게 유지되어 Spring Boot, MySQL 영향 최소화
5. **빠른 감지**: 명확한 에러 신호로 모니터링 알람이 즉시 발동

**3순위 기준 결과:**

- **Nginx**: 모든 평가 항목 최상위

### Nginx 최종 선택 근거

1. **리소스 차지율**: Nginx는 메모리 230MB로 Spring Boot와 MySQL을 위한 충분한 리소스를 남깁니다.
2. **운영 복잡도**: 문제 발생 시 빠르게 해결 가능한 광대한 커뮤니티를 보유하고 있습니다.
3. **장애 대응력**: 빅뱅 배포 후 예상치 못한 트래픽 급증 시, Nginx는 부분 실패로 서비스를 지탱할 수 있습니다. 인력이 부족한 팀에서 "서비스 계속 동작"은 매우 중요합니다.

참고자료

- [https://linuxconfig.org/ultimate-web-server-benchmark-apache-nginx-litespeed-openlitespeed-caddy-lighttpd-compared](https://linuxconfig.org/ultimate-web-server-benchmark-apache-nginx-litespeed-openlitespeed-caddy-lighttpd-compared)

---

- 실제로 웹서버의 성능을 평가할 때 저렇게 RPS로 평가하나요? 아니면 그냥 부하테스트 해서 동시접속자 몇 명 들어갈 수 있는지 평가하나요?
- 웹서버 성능 평가 지표는 정적 파일을 얼마나 잘 서빙하냐? → CPU를 얼마나 효율적으로 사용하냐 → 그래서 RPS가 어떻게 되는데? → RPS를 계산하기 위해 정적 파일 크기, 응답 시간, … 등을 고려하나요?



