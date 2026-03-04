# 5단계 - 2

생성일: 2026년 1월 27일 오전 10:27

# Klosetlab 인프라 설계 5단계 — Kubeadm 오케스트레이션

| 항목 | 내용 |
| --- | --- |
| 프로젝트 | klosetlab |
| 환경 | Staging v2 / AWS ap-northeast-2 (Seoul) |
| 작성일 | 2026-03-04 |
| 버전 | v1.0 |

---

## 목차

1. [Kubeadm 도입 배경 및 필요성]
2. [Kubeadm 클러스터 아키텍처 설계]
3. [CI/CD 및 배포 고도화]
4. [클러스터 구성도]
5. [구체적인 설정 명세]
6. [운영 시나리오]

---

## 1. Kubeadm 도입 배경 및 필요성

### 1.1 서비스 특성: 인플루언서로 인한 스파이크 트래픽

klosetlab은 AI 코디 추천, 패션 SNS, 실시간 채팅이 결합된 서비스입니다. 이 세 기능이 교차하는 지점에서 일반적인 서비스와 구별되는 트래픽 패턴이 나타납니다. 바로 **인플루언서 효과(Influencer Effect)** 에 의한 순간적 스파이크입니다.

> **핵심 시나리오**
> 
> 
> 팔로워 50만 명 규모의 패션 인플루언서가 klosetlab에 봄 코디를 게시하는 순간, 팔로워들이 일제히 피드를 조회하고 AI 코디 따라하기를 요청하며 "어디서 샀어요?" 채팅이 폭발합니다. 이 세 가지 워크로드가 동시에, 그리고 예고 없이 발생합니다.
> 

구체적인 스파이크 흐름은 다음과 같습니다.

| 경과 시간 | 트리거 이벤트 | 영향 서비스 | 예상 요청 규모 |
| --- | --- | --- | --- |
| T+0s | 인플루언서 코디 게시 | SNS 피드 (App) | TPS 50 → 300 급등 (6배) |
| T+5s | 팔로워 AI 코디 따라하기 요청 | AI 추론 (FastAPI) | AI 요청 5건/초 → 80건/초 (16배) |
| T+10s | "어디서 샀어요?" 채팅 폭발 | 채팅 (Chat WebSocket) | WebSocket 연결 200개 → 2,000개 (10배) |
| T+30s | 알림 받은 추가 유저 유입 | 전 서비스 복합 | TPS 정점 약 500, 10~15분 지속 |

이처럼 klosetlab의 트래픽은 **예측 불가능하고 복합적**입니다. AI 추론, 피드 읽기, WebSocket이라는 이질적인 세 워크로드가 동시에 폭발하므로, 단일 인스턴스 단위의 수평 확장으로는 대응이 불가합니다.

---

### 1.2 현재 인프라(AS-IS)가 이 패턴에 취약한 이유

현재 구조는 EC2 ASG + docker-compose 방식으로, 스파이크 트래픽에 대응하는 유일한 수단이 **EC2 인스턴스 신규 기동**입니다. 핵심 문제는 인플루언서 스파이크가 30초 내에 정점에 도달하는데, EC2 기동 시간(AMI 부팅 + docker-compose pull + Spring Boot 초기화)이 **최소 3~5분** 소요된다는 점입니다.

```
인플루언서 포스팅 순간 타임라인 (AS-IS)

T+0s   : 인플루언서 코디 게시
T+5s   : AI 요청 80건/초 → AI 서버 CPU 100%
T+30s  : AI 컨테이너 OOM, docker-compose 프로세스 종료
T+60s  : 운영자 CloudWatch 알람 수신
T+2분  : 운영자 SSH 접속 후 docker-compose restart 실행
T+3분  : ASG CloudWatch 트리거 → 새 EC2 기동 시작
T+5분  : 새 EC2 AMI 부팅 + docker pull 완료
T+7분  : Spring Boot 초기화 완료, 트래픽 수용 가능

→ 총 장애 시간: 약 4~7분
→ 이 시간 동안 수만 건의 AI 추천 요청 실패, 사용자 이탈 발생
```

| 한계 영역 | AS-IS 현황 | 스파이크 시 발생 문제 |
| --- | --- | --- |
| 스케일링 속도 | ASG: EC2 인스턴스 기동 3~5분 | 스파이크 30초 정점 도달 → 대응 전에 503 오류 |
| 스케일링 단위 | 인스턴스 전체 (all-or-nothing) | AI만 바빠도 App·Chat 인스턴스까지 함께 증설 |
| 자동 복구 | 컨테이너 장애 시 수동 재시작 | AI OOM 발생 시 SSH 접속 후 직접 처리 필요 |
| 배포 중 다운타임 | docker-compose up -d 순단 | 스파이크 직후 긴급 패치 배포 불가 |
| 내부 통신 | App → AI에 Internal ALB 경유 | 스파이크 시 ALB 처리량 한계 도달 가능 |

---

### 1.3 Kubeadm 도입으로 해결하는 문제

Kubernetes HPA(Horizontal Pod Autoscaler)는 이미 실행 중인 노드 위에 컨테이너만 추가하므로, 스파이크 대응 속도가 EC2 ASG 대비 **3~5배 빠릅니다.**

```
인플루언서 포스팅 순간 타임라인 (TO-BE)

T+0s   : 인플루언서 코디 게시
T+5s   : AI 요청 80건/초 → AI CPU 85%
T+15s  : Redis-fastapi 캐시 적중 시작 → 동일 코디 요청 즉시 반환
T+65s  : HPA 60초 관찰 완료 → AI Pod 2개 → 4개로 자동 확장
T+90s  : 신규 Pod Readiness Probe 통과, 트래픽 분산 시작
T+90s  : 서비스 완전 정상화

→ 총 체감 장애 시간: 약 1~2분 (HPA 관찰창 포함)
→ AI OOM 발생 시: Liveness Probe → kubelet 자동 재시작 30초
```

| 문제 | AS-IS (EC2 ASG) | TO-BE (Kubeadm + HPA) |
| --- | --- | --- |
| 스케일 아웃 속도 | 3~5분 (인스턴스 기동) | 30~90초 (Pod 기동 + HPA 관찰창) |
| 스케일 단위 | 인스턴스 전체 | 서비스별 Pod 독립 확장 |
| AI OOM 자동 복구 | 수동 SSH 재시작 (3~5분) | Liveness Probe → 자동 재시작 (30초) |
| 무중단 배포 | docker-compose 교체 순단 | Rolling Update (다운타임 0초) |
| App → AI 내부 통신 | Internal ALB 경유 | ClusterIP 직접 통신, ALB 홉 제거 |
| 스파이크 후 비용 | ASG 쿨다운 최소 5분 후 축소 | HPA scaleDown 5분 안정화 후 자동 축소 |

특히 **서비스별 독립 확장**은 klosetlab에서 매우 중요합니다. AI 추론은 CPU 집약적, 채팅은 메모리(연결 수) 집약적, 피드는 읽기 처리량 집약적으로, 세 서비스의 확장 요인이 서로 다릅니다. Kubernetes는 이를 서비스 단위로 독립적으로 확장하므로, AS-IS 대비 인스턴스 비용을 줄이면서 더 빠르게 대응할 수 있습니다.

---

### 1.4 대안 비교 (EKS vs kubeadm vs k3s)

| 항목 | AWS EKS | **kubeadm (선택)** | k3s |
| --- | --- | --- | --- |
| Control Plane 비용 | $0.10/시간 (월 약 7만원) | 없음 (EC2 비용만) | 없음 |
| K8s 표준 호환성 | 완전 호환 | 완전 호환 | 일부 경량화 |
| 클러스터 커스터마이징 | 제한적 | 완전 자유 | 제한적 |
| HPA / Metrics Server | 지원 | 지원 | 지원 |
| 학습 깊이 | 낮음 (추상화됨) | 높음 (Control Plane 직접 구성) | 중간 |
| 프로덕션 YAML 재사용 | 재작성 불필요 | 재작성 불필요 | 일부 재작성 필요 |

kubeadm을 선택한 이유는 Kubernetes Control Plane 구성 요소(etcd, API Server, Scheduler, Controller Manager)를 직접 구성하고 운영함으로써, HPA 동작 원리와 스케줄러 정책을 팀이 깊이 이해할 수 있기 때문입니다. 또한 스테이징에서 검증한 모든 YAML 매니페스트를 프로덕션 EKS 전환 시 그대로 재사용할 수 있어 향후 마이그레이션 비용이 낮습니다.

---

### 1.5 도입 전제 조건 및 한계

| 한계 항목 | 내용 | 대응 방안 |
| --- | --- | --- |
| Control Plane 수동 관리 | etcd 백업, 인증서 갱신(기본 1년) 직접 수행 | `kubeadm certs renew` 자동화 CronJob |
| EBS AZ 귀속 | StatefulSet Pod 다른 AZ 재스케줄링 불가 | nodeAffinity로 AZ 고정, 장기적으로 EFS 전환 검토 |
| 노드 장애 시 수동 조치 | 새 EC2 기동 후 kubeadm join 재실행 필요 | ASG 연동 join 자동화 스크립트 |
| 단일 Master SPOF | Control Plane 장애 시 배포 불가 (실행 중 Pod는 유지) | 스테이징 허용, 프로덕션 전환 시 Multi-Master 구성 |
| StatefulSet 스케일 제한 | MongoDB, Qdrant 등은 단일 인스턴스 유지 | Redis 캐시 적중률 향상으로 DB 부하 간접 완화 |

---

## 2. Kubeadm 클러스터 아키텍처 설계

### 2.1 클러스터 구성 및 노드 산정 근거*

스테이징 환경의 목적(기능 검증, 인플루언서 스파이크 시나리오 테스트, 배포 파이프라인 검증)과 비용 효율을 고려하여 **1 Master + 2 Worker** 구성을 채택합니다.

| 노드 | 역할 | EC2 타입 | 서브넷 / AZ | 비고 |
| --- | --- | --- | --- | --- |
| master-node | Control Plane | t3.medium | Private App a / AZ-a (10.0.11.x) | 워크로드 Pod 미배포 (NoSchedule taint) |
| worker-node-1 | App 워크로드 | t3.large | Private App a / AZ-a (10.0.11.x) | App, Chat + MongoDB, Redis-main, Kafka |
| worker-node-2 | AI 워크로드 | t3.large | Private App c / AZ-c (10.0.12.x) | AI + Qdrant, Redis-fastapi, Monitoring |

**Worker 노드를 t3.large(2vCPU/8GB)로 산정한 근거:**

인플루언서 스파이크 시 AI Pod는 최대 6개까지 확장될 수 있습니다. worker-node-2 단독으로 AI Pod 3개(각 512Mi limit, 합계 1.5GB) + Qdrant(512Mi) + Redis-fastapi(256Mi) + 시스템 예약(약 1.5GB)을 수용해야 합니다. t3.medium(4GB)으로는 이 조합이 불가능하며, **t3.large(8GB)가 스파이크 시에도 여유 있게 처리**할 수 있는 최소 사양입니다.

두 Worker 노드를 각각 AZ-a, AZ-c에 배치함으로써, 단일 AZ 장애 시에도 Deployment Pod(App, Chat, AI)는 다른 노드에서 유지되는 기본적인 고가용성을 확보합니다.

---

### 2.2 서비스별 배포 단위 및 HPA 설계*

인플루언서 스파이크 시나리오를 기준으로 각 서비스의 HPA 파라미터를 설계합니다.

**애플리케이션 레이어 (Deployment)**

| 서비스 | 평상시 Pod | 스파이크 최대 Pod | HPA 기준 | 스케일 아웃 근거 |
| --- | --- | --- | --- | --- |
| App (Spring API) | 2 | 5 | CPU 60% | 피드 조회 TPS 300 급증 시 읽기 처리 확장 |
| Chat (Spring WebSocket) | 2 | 5 | CPU 60% / Memory 70% | WebSocket 연결 2,000개 시 메모리 압박 |
| AI (FastAPI) | 2 | 6 | CPU 70% | 추론 요청 16배 급증 대응, 가장 넉넉하게 설정 |

**App (Spring API) — CPU 60%, 최대 5개**

App 서버는 피드 조회, 상품 검색, 코디 데이터를 처리하는 전형적인 **읽기 중심 REST API** 서버입니다. 요청이 들어오면 RDS나 Redis에서 데이터를 꺼내 JSON으로 응답하고 끝납니다. 요청당 처리 시간이 짧고 메모리를 오래 점유하지 않습니다.

이런 워크로드는 부하가 늘면 **CPU가 먼저 올라가는 패턴**을 보입니다. 메모리는 상대적으로 안정적이기 때문에 CPU만 기준으로 삼아도 충분합니다. 임계값을 60%로 잡은 이유는, 너무 높게 잡으면(예: 80%) 스파이크 시 이미 CPU가 포화된 상태에서 스케일 아웃이 시작되어 응답 지연이 발생하기 때문입니다. 60%에서 여유 있게 확장하는 게 안전합니다.

최대 5개는 평상시 2개 대비 2.5배 확장입니다. App 서버는 Redis 캐시가 피드 조회의 상당 부분을 흡수해주므로, AI 서버처럼 극단적으로 늘릴 필요가 없습니다.

---

**Chat (Spring WebSocket) — CPU 60% + Memory 70%, 최대 5개**

Chat 서버는 다른 두 서비스와 근본적으로 다릅니다. REST API는 요청-응답이 끝나면 연결이 끊기지만, **WebSocket은 연결이 유지되는 동안 메모리를 계속 점유합니다.** 연결 하나당 수 KB~수십 KB의 메모리가 상태로 잡혀 있습니다.

인플루언서 스파이크 시 WebSocket 연결이 200개에서 2,000개로 늘어나면, CPU보다 메모리가 먼저 한계에 도달합니다. 그래서 **CPU 기준만으로는 실제 병목을 감지하지 못할 수 있어** Memory 70%를 추가 기준으로 넣었습니다. 둘 중 하나라도 임계값을 넘으면 스케일 아웃이 트리거됩니다.

단, WebSocket 스케일 아웃에는 주의할 점이 있습니다. 기존에 chat-pod-1에 연결된 사용자가 chat-pod-3으로 옮겨가지는 않습니다. 새로운 연결만 새 Pod로 분산됩니다. 그래서 Redis pub-sub으로 Pod 간 메시지를 공유하는 구조가 함께 필요합니다.

---

**AI (FastAPI) — CPU 70%, 최대 6개**

AI 서버는 요청이 들어오면 Qdrant에서 벡터 검색을 하고 추론 연산을 수행합니다. **요청 하나당 CPU를 많이, 오래 씁니다.** 이 특성 때문에 CPU가 유일한 의미 있는 지표입니다. 메모리는 모델이 올라와 있는 동안 거의 일정하게 유지됩니다.

임계값을 70%로 App(60%)보다 높게 설정한 이유는, AI 서버는 추론 연산 자체가 CPU를 많이 쓰는 게 정상이기 때문입니다. 60%로 잡으면 평상시 정상 요청에도 너무 자주 스케일 아웃이 트리거될 수 있습니다.

최대 6개로 가장 크게 잡은 데는 두 가지 이유가 있습니다. 첫째, 인플루언서 스파이크 시 AI 요청이 16배로 가장 가파르게 증가하기 때문입니다. 둘째, **Redis 캐시가 미적중이면 Pod 증설 외에 다른 선택지가 없기 때문입니다.** App은 캐시로 어느 정도 버틸 수 있고, Chat은 연결이 유지되므로 새 요청만 늘어나지만, AI는 캐시가 비어있는 스파이크 초기에는 모든 요청이 실제 추론으로 이어집니다. 그래서 가장 넉넉하게 확장 여지를 줬습니다.

> **AI 추론 캐시 전략**
> 
> 
> 인플루언서의 코디를 따라하려는 팔로워들은 동일하거나 유사한 아이템 조합을 요청하는 경우가 많습니다. Redis-fastapi에 추론 결과를 캐시하면, 캐시 적중 시 Qdrant 벡터 검색을 생략하고 즉시 응답할 수 있습니다. 스파이크 초기(T+15s)부터 캐시가 쌓이기 시작하므로, HPA가 완전히 동작하기 전의 공백(T+0~65s)을 캐시가 보완합니다.
> 

**데이터 레이어 (StatefulSet)**

| 서비스 | Replica | PVC | AZ 고정 | 스파이크 시 역할 |
| --- | --- | --- | --- | --- |
| MongoDB | 1 | 20Gi gp3 | AZ-a (worker-node-1) | 채팅 메시지 영속 저장 |
| Redis-main | 1 | 20Gi gp3 | AZ-a (worker-node-1) | 피드/세션 캐시로 RDS 부하 차단 |
| Redis-fastapi | 1 | 20Gi gp3 | AZ-c (worker-node-2) | AI 추론 결과 캐시, 중복 요청 방지 |
| Qdrant | 1 | 20Gi gp3 | AZ-c (worker-node-2) | 벡터 유사도 검색, AI 코디 추천 핵심 |
| Kafka | 1 | 30Gi gp3 | AZ-a (worker-node-1) | 이벤트 버퍼, 스파이크 순간 부하 흡수 |

StatefulSet은 데이터 무결성을 위해 단일 인스턴스를 유지합니다. 스파이크 시 App, Chat, AI Pod 수가 늘어나더라도 데이터 레이어는 확장하지 않으며, Redis 캐시 적중률을 높여 MongoDB, RDS, Qdrant에 도달하는 요청 수 자체를 줄이는 전략으로 대응합니다.

---

### 2.3 노드 토폴로지 및 네트워크 설계

**필수 포트 (Security Group 설정 기준)**

| 포트 | 프로토콜 | 방향 | 용도 |
| --- | --- | --- | --- |
| 6443 | TCP | Worker → Master | Kubernetes API Server |
| 2379-2380 | TCP | Master 내부 | etcd 클라이언트/피어 통신 |
| 10250 | TCP | Master → Worker | kubelet API |
| 10256 | TCP | 모든 노드 | kube-proxy health check |
| 4789 | UDP | 모든 노드 간 | Calico VXLAN 오버레이 |

**CNI: Calico VXLAN 선택 - 여긴 나도 모름 걍 넘기삼ㅋ**

| CNI | 장점 | 단점 | 선택 여부 |
| --- | --- | --- | --- |
| **Calico** | NetworkPolicy 완전 지원, VXLAN 모드로 VPC 수정 불필요 | 설정 상대적으로 복잡 | ✅ 채택 |
| Flannel | 설치 단순 | NetworkPolicy 미지원 | ❌ |
| Cilium | eBPF 기반 고성능 | 학습 곡선 높음 | ❌ |

**CIDR 설계 (VPC 비중첩)**

| 구분 | CIDR | 비고 |
| --- | --- | --- |
| Node 네트워크 | 10.0.11.0/24, 10.0.12.0/24 | 기존 VPC Private App 서브넷 |
| Pod CIDR | 192.168.0.0/16 | Calico 기본값, VPC와 비중첩 |
| Service CIDR | 172.20.0.0/16 | kubeadm init `--service-cidr`, VPC와 비중첩 |

---

### 2.4 StatefulSet AZ 고정 및 EBS 연동*

AWS EBS는 단일 AZ에 귀속됩니다. Pod가 다른 AZ로 재스케줄링되면 기존 EBS를 마운트할 수 없으므로, StatefulSet에 `nodeAffinity`를 적용하여 EBS가 생성된 AZ의 노드에만 배포되도록 고정합니다.

```yaml
# StatefulSet에 적용하는 AZ 고정 nodeAffinity (MongoDB 예시)
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: topology.kubernetes.io/zone
          operator: In
          values:
          - ap-northeast-2a   # worker-node-1 AZ
```

`StorageClass`의 `volumeBindingMode: WaitForFirstConsumer` 설정으로 Pod가 스케줄링되는 AZ와 동일한 AZ에 EBS가 생성되어 AZ 불일치 문제를 방지합니다.

---

### 2.5 Secret 관리: ExternalSecrets Operator*

기존 EC2 부팅 스크립트에 의존하던 SSM Parameter Store 로드 방식을, ExternalSecrets Operator를 통해 Kubernetes Secret으로 자동 동기화하는 구조로 전환합니다.

```
SSM Parameter Store
  /klosetlab/staging/db/password
  /klosetlab/staging/redis/password
  /klosetlab/staging/ai/api-key
          │
          │  ExternalSecrets Operator (1분 주기 폴링)
          ▼
  K8s Secret (klosetlab namespace)
  app-secret / chat-secret / ai-secret
          │
          │  envFrom.secretRef
          ▼
  Pod 컨테이너 환경변수 자동 주입
```

---

## 3. CI/CD 및 배포 고도화

### 3.1 기존 배포 방식과의 차이

현재 klosetlab 배포는 ECR 이미지 Push 후 EC2에 SSH 접속하거나 부팅 스크립트에 의존합니다. 인플루언서 스파이크 직후 긴급 패치가 필요한 상황에서도 수동 작업이 필요하며, 어떤 버전이 어느 서버에 배포되어 있는지 Git 이력만으로 추적이 불가능합니다.

| 항목 | AS-IS | TO-BE (ArgoCD + Helm) |
| --- | --- | --- |
| 배포 트리거 | 수동 SSH or EC2 부팅 스크립트 | Git Push → 자동 배포 |
| 배포 이력 추적 | 불가 | Git 커밋 이력으로 완전 추적 |
| 긴급 패치 소요 시간 | SSH 접속 + 재시작 약 5분 | Git Push → Rolling Update 2~3분 |
| 롤백 | 이전 이미지 태그 수동 지정 | ArgoCD UI 원클릭 롤백 |
| 환경별 설정 분리 | SSM 경로로만 구분 | Helm values-staging.yaml / values-prod.yaml |
| 배포 상태 가시성 | 없음 | ArgoCD 대시보드 실시간 확인 |

---

### 3.2 ArgoCD GitOps 설계*

**레포지토리 구조**

```
klosetlab-app-repo/              ← 애플리케이션 소스 코드
  .github/workflows/
    deploy.yaml                  ← 빌드 후 gitops-repo image.tag 자동 업데이트

klosetlab-gitops-repo/           ← 클러스터 선언적 상태 (ArgoCD 감시)
  apps/
    app/
      values.yaml                ← 공통 기본값
      values-staging.yaml        ← image.tag: <Git SHA>  ← GitHub Actions가 자동 업데이트
      templates/
        deployment.yaml
        service.yaml
        hpa.yaml
        ingress.yaml
    chat/
    ai/
    data/                        ← StatefulSet Helm Chart
  argocd/
    applications.yaml            ← ArgoCD Application 오브젝트
```

**GitHub Actions → GitOps 레포 업데이트 흐름**

```yaml
# .github/workflows/deploy.yaml 핵심 부분
- name: Build and Push image
  env:
    IMAGE_TAG: ${{ github.sha }}
  run: |
    docker build -t $ECR_REGISTRY/klosetlab-staging-v2-ai:$IMAGE_TAG .
    docker push $ECR_REGISTRY/klosetlab-staging-v2-ai:$IMAGE_TAG

- name: Update GitOps repo image tag
  run: |
    cd klosetlab-gitops-repo
    sed -i "s/tag:.*/tag: $IMAGE_TAG/" apps/ai/values-staging.yaml
    git commit -am "chore: update ai image tag to $IMAGE_TAG"
    git push
# → ArgoCD가 변경 감지 → Rolling Update 자동 실행
```

**ArgoCD Application 오브젝트 (AI 서비스)**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: klosetlab-ai
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/klosetlab/klosetlab-gitops-repo
    targetRevision: main
    path: apps/ai
    helm:
      valueFiles:
      - values.yaml
      - values-staging.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: klosetlab
  syncPolicy:
    automated:
      prune: true       # Git에서 삭제된 리소스 클러스터에서도 삭제
      selfHeal: true    # 클러스터 상태가 Git과 달라지면 자동 복구
```

---

### 3.3 Helm Chart

### Helm을 사용하는 이유

klosetlab에서 Helm을 사용하는 이유는 두 가지입니다.

**첫째, 환경별 설정 분리입니다.**

스테이징과 프로덕션에서 실제로 다른 값은 이미지 태그, replica 수, 리소스 요청량 정도입니다. 그런데 Helm 없이 bare YAML로 관리하면 구조가 동일한 파일을 환경 수만큼 복제해야 합니다. 예를 들어 AI 서비스 포트를 바꾸면 스테이징 파일과 프로덕션 파일을 각각 수정해야 하고, 하나를 빠뜨리면 환경 간 불일치가 생깁니다. Helm은 구조(템플릿)는 하나만 유지하고, 환경마다 달라지는 값만 values 파일로 분리합니다.

**둘째, Jenkins가 건드리는 곳이 한 줄로 줄어듭니다.**

Helm 없이 bare YAML을 쓰면 Jenkins가 deployment.yaml 파일 안에서 image 태그를 직접 찾아 sed로 교체해야 합니다. Helm을 쓰면 Jenkins는 values-staging.yaml의 `image.tag` 한 줄만 바꾸면 됩니다. 배포 스크립트가 단순해지고, 배포 자동화가 깨질 여지가 줄어듭니다.

---

### 사용 방법

AI 서비스 Chart를 예시로 설명합니다.

**파일 구조**

```java
apps/ai/
  Chart.yaml             ← "이건 Helm Chart입니다"라고 선언하는 메타데이터 파일
  values.yaml            ← 공통 기본값 (프로덕션 기준으로 작성)
  values-staging.yaml    ← 스테이징에서 달라지는 값만 선언
  templates/
    deployment.yaml      ← {{ .Values.image.tag }} 형태로 values 값 참조
    service.yaml
    hpa.yaml
    ingress.yaml
```

Chart.yaml은 Chart의 이름과 버전을 선언하는 파일입니다. 이 파일이 있어야 Helm이 해당 폴더를 Chart로 인식합니다.

```java
# Chart.yaml
apiVersion: v2
name: klosetlab-ai
description: klosetlab AI 서비스 (FastAPI)
version: 1.0.0
```

**values 파일 구조**

values.yaml에 공통 기본값을 선언합니다.

```java
# values.yaml
image:
  repository: 123456789.dkr.ecr.ap-northeast-2.amazonaws.com/klosetlab-staging-v2-ai
  tag: latest
replicaCount: 2
hpa:
  minReplicas: 2
  maxReplicas: 6
  cpuUtilization: 70
resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
probe:
  path: /health
  port: 8000
```

values-staging.yaml에는 스테이징에서 달라지는 값만 선언합니다. 선언하지 않은 항목은 values.yaml을 그대로 씁니다. 즉 HPA maxReplicas, probe 경로 등은 스테이징·프로덕션 동일하게 유지됩니다.

yaml

```java
# values-staging.yaml
image:
  tag: abc1234     # Jenkins가 배포 시 Git SHA로 자동 교체
resources:
  requests:
    cpu: 250m      # 스테이징 비용 절감
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

**템플릿이 값을 참조하는 방식**

templates/ 파일은 `{{ .Values.필드명 }}` 문법으로 values 파일의 값을 참조합니다.

```java
`# templates/deployment.yaml 일부
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
replicas: {{ .Values.replicaCount }}
resources:
  requests:
    cpu: {{ .Values.resources.requests.cpu }}
    memory: {{ .Values.resources.requests.memory }}`

`# templates/hpa.yaml 일부
minReplicas: {{ .Values.hpa.minReplicas }}
maxReplicas: {{ .Values.hpa.maxReplicas }}
averageUtilization: {{ .Values.hpa.cpuUtilization }}`
```

**ArgoCD에서 두 values 파일을 순서대로 지정합니다.** 나중에 읽는 파일이 앞 파일을 덮어씁니다.

```java
helm:
  valueFiles:
  - values.yaml          # 먼저 읽음
  - values-staging.yaml  # 이 파일의 값이 앞을 덮어씀
```

**결과적으로 배포 흐름에서 각자의 역할은 이렇습니다.**

```java
Jenkins
  └─ values-staging.yaml의 image.tag 한 줄만 교체

Helm
  └─ templates/ + values.yaml + values-staging.yaml 합쳐서 최종 YAML 렌더링

ArgoCD
  └─ 렌더링된 YAML을 클러스터에 apply → Rolling Update 실행
```

Jenkins는 값만 바꾸고, 구조는 Helm 템플릿이 유지하며, 적용은 ArgoCD가 합니다. 각 도구가 하는 일이 명확하게 분리됩니다.

```yaml
# values.yaml (공통 기본값)
image:
  repository: 123456789.dkr.ecr.ap-northeast-2.amazonaws.com/klosetlab-staging-v2-ai
  tag: latest
replicaCount: 2
hpa:
  enabled: true
  minReplicas: 2
  maxReplicas: 6
  cpuUtilization: 70     # 스파이크 대응 임계값
resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

```yaml
# values-staging.yaml (스테이징 오버라이드)
image:
  tag: abc1234           # GitHub Actions가 Git SHA로 자동 교체
resources:
  requests:
    cpu: 250m            # 스테이징 비용 절감
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

---

## 4. 클러스터 구성도

### 4.1 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  AWS ap-northeast-2 (Seoul)                                                 │
│                                                                             │
│  인터넷                                                                      │
│     │                                                                       │
│     ▼                                                                       │
│  External ALB (staging-api.klosetlab.site · HTTPS 443 · TLS 1.3)           │
│  ├─ /ws*           → chat-service:8081                                      │
│  ├─ /api/v2/chat/* → chat-service:8081                                      │
│  └─ /api/*         → app-service:8080                                       │
│     │                                                                       │
│  ┌──▼──────────────────────────────────────────────────────────────────┐   │
│  │  VPC 10.0.0.0/16                                                    │   │
│  │                                                                     │   │
│  │  ┌─────────────────────────────────────────────────────────────┐   │   │
│  │  │  Kubernetes Cluster (kubeadm)                               │   │   │
│  │  │  Pod CIDR: 192.168.0.0/16 · Service CIDR: 172.20.0.0/16    │   │   │
│  │  │  CNI: Calico VXLAN (UDP 4789)                               │   │   │
│  │  │                                                             │   │   │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ │   │   │
│  │  │  │ master-node  │  │worker-node-1 │  │  worker-node-2   │ │   │   │
│  │  │  │ t3.medium    │  │ t3.large     │  │  t3.large        │ │   │   │
│  │  │  │ AZ-a         │  │ AZ-a         │  │  AZ-c            │ │   │   │
│  │  │  │──────────────│  │──────────────│  │──────────────────│ │   │   │
│  │  │  │ API Server   │  │ [App Pod ×2] │  │ [AI Pod ×2~6]    │ │   │   │
│  │  │  │ etcd         │  │ [Chat Pod×2] │  │ (HPA 최대 6개)    │ │   │   │
│  │  │  │ Scheduler    │  │──────────────│  │──────────────────│ │   │   │
│  │  │  │ Controller   │  │ StatefulSet  │  │  StatefulSet     │ │   │   │
│  │  │  │──────────────│  │ MongoDB      │  │  Qdrant          │ │   │   │
│  │  │  │ ArgoCD       │  │ Redis-main   │  │  Redis-fastapi   │ │   │   │
│  │  │  │ ExtSecrets   │  │ Kafka        │  │──────────────────│ │   │   │
│  │  │  │ MetricsServer│  │ (EBS PVC     │  │  Prometheus       │ │   │   │
│  │  │  │ AWS LB Ctrl  │  │  AZ-a 고정)  │  │  Grafana         │ │   │   │
│  │  │  └──────────────┘  └──────────────┘  └──────────────────┘ │   │   │
│  │  │          ↕ Calico VXLAN 오버레이 (Pod 간 직접 통신)          │   │   │
│  │  └─────────────────────────────────────────────────────────────┘   │   │
│  │                                                                     │   │
│  │  AWS 관리형: RDS MySQL 8.0 · ECR · S3+CloudFront · SSM             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  Bastion Host (3.37.22.178)                                                 │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### 4.2 트래픽 흐름도 (인플루언서 스파이크 시)

**① 피드 조회 (TPS 50 → 300)**

```
클라이언트
  └─HTTPS 443──▶ External ALB
                  └─/api/*──▶ Ingress Controller
                              └─▶ app-service (ClusterIP)
                                  └─▶ App Pod ×2~5 (HPA 자동 확장)
                                      ├─▶ Redis-main:6379  (캐시 우선 조회)
                                      └─▶ RDS MySQL:3306   (캐시 미적중 시)
```

**② AI 코디 추천 (5건/초 → 80건/초)**

```
App Pod
  └─▶ ai-service (ClusterIP)      ← Internal ALB 제거, 직접 통신
      └─▶ AI Pod ×2~6 (HPA 최대 6개)
          ├─▶ Redis-fastapi:6379   (캐시 적중 → 즉시 반환, Qdrant 생략)
          └─▶ Qdrant:6333          (캐시 미적중 → 벡터 유사도 검색)
```

**③ 채팅 WebSocket (연결 200 → 2,000개)**

```
클라이언트 (WSS)
  └─▶ External ALB (idle timeout 3600s)
      └─/ws*──▶ Ingress Controller
                └─▶ chat-service (ClusterIP)
                    └─▶ Chat Pod ×2~5 (HPA 자동 확장)
                        ├─▶ MongoDB:27017    (메시지 영속 저장)
                        ├─▶ Redis-main:6379  (pub-sub, 세션)
                        └─▶ Kafka:9092       (이벤트 발행)
```

> **Internal ALB 제거 효과:** 기존 App → AI 통신은 Internal ALB를 경유했습니다. 스파이크 시 ALB 연결 처리량 한계에 도달할 수 있었으나, ClusterIP 직접 통신으로 전환하면 kube-proxy iptables 규칙으로 처리되어 ALB 병목이 원천 제거됩니다.
> 

---

## 5. 구체적인 설정 명세

### 5.1 kubeadm init / join 명령

**사전 준비 (전체 노드 공통)**

```bash
# 스왑 비활성화 (kubeadm 필수 요건)
swapoff -a && sed -i '/ swap / s/^/#/' /etc/fstab

# containerd SystemdCgroup 활성화
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd

# kubeadm / kubelet / kubectl 설치 (v1.29)
apt-get install -y kubelet=1.29.0-1.1 kubeadm=1.29.0-1.1 kubectl=1.29.0-1.1
apt-mark hold kubelet kubeadm kubectl
```

**Master 노드 초기화**

```bash
kubeadm init \
  --apiserver-advertise-address=10.0.11.x \   # master-node Private IP
  --pod-network-cidr=192.168.0.0/16 \         # Calico 기본 CIDR
  --service-cidr=172.20.0.0/16 \              # VPC와 비중첩
  --kubernetes-version=v1.29.0 \
  --node-name=master-node

# kubectl 설정
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

# Calico CNI 설치
kubectl apply -f \
  https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

**Worker 노드 Join**

```bash
# worker-node-1 (AZ-a)
kubeadm join 10.0.11.x:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --node-name=worker-node-1

# worker-node-2 (AZ-c)
kubeadm join 10.0.11.x:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --node-name=worker-node-2

# 토큰 만료 시 재발급
kubeadm token create --print-join-command
```

**노드 레이블 설정 (StatefulSet nodeAffinity용)**

```bash
kubectl label node worker-node-1 topology.kubernetes.io/zone=ap-northeast-2a
kubectl label node worker-node-2 topology.kubernetes.io/zone=ap-northeast-2c
kubectl label node worker-node-1 node-role=app
kubectl label node worker-node-2 node-role=ai
```

---

### 5.2 서비스별 Pod 명세

**애플리케이션 레이어**

| 항목 | App | Chat | AI |
| --- | --- | --- | --- |
| 이미지 | ECR/klosetlab-staging-v2-app:<SHA> | ECR/klosetlab-staging-v2-chat:<SHA> | ECR/klosetlab-staging-v2-fastapi:<SHA> |
| 컨테이너 포트 | 8080 | 8081 | 8000 |
| 기본 Replica | 2 | 2 | 2 |
| 스파이크 최대 Replica | 5 | 5 | 6 |
| HPA 기준 | CPU 60% | CPU 60% / MEM 70% | CPU 70% |
| CPU request / limit | 250m / 500m | 250m / 500m | 500m / 1000m |
| MEM request / limit | 256Mi / 512Mi | 256Mi / 512Mi | 512Mi / 1Gi |
| Liveness / Readiness path | `/actuator/health` | `/actuator/health` | `/health` |
| 배포 노드 | worker-node-1 | worker-node-1 | worker-node-2 |

**StatefulSet 레이어**

| 항목 | MongoDB | Redis-main | Redis-fastapi | Qdrant | Kafka |
| --- | --- | --- | --- | --- | --- |
| 이미지 | mongo:7.0 | redis:7.2-alpine | redis:7.2-alpine | qdrant/qdrant:latest | bitnami/kafka:3.6 |
| 포트 | 27017 | 6379 | 6379 | 6333 | 9092 |
| PVC | 20Gi gp3 | 20Gi gp3 | 20Gi gp3 | 20Gi gp3 | 30Gi gp3 |
| AZ 고정 | AZ-a | AZ-a | AZ-c | AZ-c | AZ-a |
| 스파이크 시 역할 | 채팅 저장 | 피드 캐시, RDS 부하 차단 | AI 추론 캐시, 중복 방지 | 벡터 검색 | 이벤트 버퍼 |

---

## 6. 운영 시나리오

### 6.1 메인 시나리오: 인플루언서 스파이크 대응

> **시나리오 설정:** 패션 인플루언서(팔로워 50만 명)가 오후 8시에 봄 코디를 포스팅합니다. 팔로워들이 일제히 피드를 조회하고, AI 코디 따라하기를 누르며, 채팅으로 구매 링크를 묻습니다. TPS 500 정점이 30초 이내에 도달하고 10~15분간 지속됩니다.
> 

**타임라인별 대응 흐름**

| 경과 시간 | 시스템 상태 | Kubernetes 동작 | 사용자 경험 |
| --- | --- | --- | --- |
| T+0s | App×2, Chat×2, AI×2, CPU ~25% | HPA 모니터링 중 | 정상 서비스 |
| T+5s | 피드 TPS 300 급등, App CPU 70% 초과 | HPA 관찰창 시작 | 피드 로딩 약간 느려짐 |
| T+10s | AI 요청 80건/초, AI CPU 85% | AI HPA 관찰창 시작 | AI 추천 응답 지연 시작 |
| T+15s | Redis-fastapi 캐시 적중 시작 | 동일 코디 요청 즉시 반환 | 일부 AI 응답 즉시 반환 |
| T+65s | HPA 스케일 아웃 실행 | App 2→4개, AI 2→4개, Chat 2→3개 | 응답 속도 정상화 시작 |
| T+90s | 신규 Pod Readiness Probe 통과 | 트래픽 분산, 서비스 완전 복구 | 정상 서비스 |
| T+15분 | 트래픽 점진적 감소, CPU 30% 이하 | HPA scaleDown 안정화 시작 | 정상 서비스 유지 |
| T+20분 | HPA scaleDown 실행 | Pod 수 최소값으로 복귀 | 비용 효율화 완료 |

**AS-IS vs TO-BE 비교**

| 구분 | AS-IS (EC2 ASG) | TO-BE (Kubeadm + HPA) |
| --- | --- | --- |
| 스케일 아웃 완료 | T+5분 (인스턴스 기동 포함) | T+90초 (Pod 기동만) |
| AI OOM 복구 | 수동 SSH → 약 3~5분 | Liveness Probe → 자동 재시작 30초 |
| 총 체감 장애 시간 | 약 4~7분 | 약 1~2분 |
| 스케일링 비용 효율 | AI만 바빠도 전 서버 증설 | AI Pod만 독립 확장 |

---

### 6.2 Rolling Update 시나리오

**시나리오:** 스파이크 직후 AI 추천 품질 개선을 위한 긴급 패치(v1.3.0)를 무중단으로 배포합니다.

```
초기: AI Pod 2개 (v1.2.0) — 모두 Running, 서비스 중
  │
  ▼ Git Push → ArgoCD sync → Rolling Update 시작
─────────────────────────────────────────────────
Step 1: 신규 Pod 생성 (maxSurge: 1)
  ai-pod-1 (v1.2.0) Running   ← 서비스 중
  ai-pod-2 (v1.2.0) Running   ← 서비스 중
  ai-pod-3 (v1.3.0) Pending   ← 이미지 Pull 중
  │
  ▼ ai-pod-3 Readiness Probe 통과 → 엔드포인트 등록
─────────────────────────────────────────────────
Step 2: 구버전 Pod 1개 제거 (maxUnavailable: 1)
  ai-pod-1 (v1.2.0) Terminating
  ai-pod-2 (v1.2.0) Running   ← 서비스 중
  ai-pod-3 (v1.3.0) Running   ← 서비스 중
  │
  ▼ ai-pod-4 (v1.3.0) 생성 → Probe 통과
─────────────────────────────────────────────────
Step 3: 마지막 구버전 제거
  ai-pod-2 (v1.2.0) Terminating
  ai-pod-3 (v1.3.0) Running   ← 서비스 중
  ai-pod-4 (v1.3.0) Running   ← 서비스 중
  │
  ▼
─────────────────────────────────────────────────
완료: v1.3.0 ×2 Running — 다운타임 0초, 소요 시간 약 2~3분
```

**긴급 롤백 (v1.3.0 오류 발생 시)**

```bash
# kubectl로 즉시 롤백
kubectl rollout undo deployment/ai-deployment -n klosetlab

# ArgoCD UI에서 이전 Git 커밋 상태로 원클릭 sync
argocd app rollback klosetlab-ai <REVISION>

# 롤아웃 상태 확인
kubectl rollout status deployment/ai-deployment -n klosetlab
kubectl rollout history deployment/ai-deployment -n klosetlab
```

Readiness Probe를 통과하지 못한 Pod는 Service 엔드포인트에 등록되지 않으므로, 오류가 있는 버전으로 트래픽이 유입되지 않습니다.

---

### 6.3 노드 장애 시나리오

**시나리오:** 스파이크 처리 중 worker-node-1이 EC2 하드웨어 장애로 갑작스럽게 종료됩니다.

| 경과 시간 | 이벤트 | Kubernetes 동작 | 영향 및 조치 |
| --- | --- | --- | --- |
| T+0s | worker-node-1 EC2 종료 | heartbeat 중단 감지 시작 | — |
| T+40s | 노드 상태 Unknown | — | 대기 |
| T+5분 | Eviction 실행 | App, Chat Pod → worker-node-2 재스케줄링 | 서비스 유지 (자동) |
| T+5~6분 | StatefulSet Eviction | MongoDB, Redis-main, Kafka → AZ-a 고정으로 Pending | 채팅 서비스 일시 제한 |
| T+10분 | 운영자 새 EC2 기동 + kubeadm join | AZ-a에 새 worker-node-1 합류 | 운영자 조치 |
| T+15분 | StatefulSet 재스케줄링 | EBS PVC 재마운트, 데이터 유지 | 완전 복구 |

> **채팅 서비스 부분 장애 최소화 전략:** MongoDB 일시 중단 시, Chat Pod는 메시지를 Kafka에 우선 발행합니다. MongoDB 복구 후 Kafka 컨슈머가 미처리 메시지를 재처리하는 이벤트 소싱 패턴으로, 노드 장애 중에도 메시지 유실 없이 복구가 가능합니다.
> 

**운영자 복구 명령**

```bash
# 1. 장애 노드 확인 및 제거
kubectl get nodes
kubectl drain worker-node-1 --ignore-daemonsets --delete-emptydir-data
kubectl delete node worker-node-1

# 2. 새 EC2 기동 후 kubeadm join
kubeadm join 10.0.11.x:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --node-name=worker-node-1

# 3. AZ 레이블 재적용
kubectl label node worker-node-1 topology.kubernetes.io/zone=ap-northeast-2a

# 4. StatefulSet Pod 복구 확인
kubectl get pods -n klosetlab -o wide
kubectl get pvc -n klosetlab
```

---

### 6.4 HPA 스케일링 모니터링

```bash
# HPA 실시간 상태 확인 (스파이크 중)
kubectl get hpa -n klosetlab -w

# 출력 예시 (인플루언서 스파이크 T+65s)
# NAME      REFERENCE            TARGETS   MINPODS  MAXPODS  REPLICAS
# app-hpa   Deployment/app       72%/60%   2        5        4
# chat-hpa  Deployment/chat      68%/60%   2        5        3
# ai-hpa    Deployment/ai        85%/70%   2        6        4

# 전체 Pod 상태 실시간 모니터링
watch kubectl get pods -n klosetlab -o wide

# 스케일링 이벤트 이력 확인
kubectl get events -n klosetlab --sort-by='.lastTimestamp' \
  | grep -i "scaled\|hpa\|replica"
```