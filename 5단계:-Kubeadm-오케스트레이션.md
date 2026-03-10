# 5단계

# 1. Kubernetes 도입 필요성

## 1.1 기존 아키텍처의 한계

현재 서비스는 **AWS 기반의 컨테이너 아키텍처**로 구성되어 있으며 다음과 같은 구조로 운영되고 있다.

- EC2 인스턴스에서 **Docker 기반 컨테이너**로 서비스 실행
- **Spring Backend**와 **FastAPI AI 서비스**를 분리하여 운영
- **Auto Scaling Group (ASG)** 기반으로 인스턴스 확장
- Application Load Balancer (ALB)를 통해 외부 트래픽 분산

또한 인프라 자동화를 위해 다음과 같은 배포 구조를 구성하였다.

- **Launch Template + User-data**를 사용하여 인스턴스 생성 시 컨테이너 자동 실행
- **GitHub Actions 기반 CI/CD 파이프라인** 구축
- Docker 이미지 빌드 후 자동 배포
- 인프라 및 애플리케이션 배포 자동화

배포 안정성을 확보하기 위해 **무중단 배포 전략**도 적용하였다.

- 신규 버전 안정성 검증 후 전체 트래픽 전환
- 문제 발생 시 **빠른 롤백 가능**

현재 아키텍처는 다음과 같은 장점을 가진다.

- 단일 서버 구조에서 벗어난 **수평 확장 구조**
- **CI/CD 기반 자동 배포 환경**
- **무중단 배포 전략 적용**
- **서비스 간 트래픽 분산 구조**

그러나 서비스 규모가 증가하고 컨테이너 수가 늘어날 경우 다음과 같은 **구조적 한계**가 존재한다.

### 1. 단일 노드 기반 컨테이너 운영의 한계

현재 klosetlab은 App, Chat, AI 서비스를 각각 별도의 EC2 인스턴스에서 docker-compose로 운영하고 있습니다. 인프라 수준의 확장은 EC2 Auto Scaling을 통해 가능하지만, 컨테이너 수준의 리소스 관리 및 스케줄링 측면에서는 **안정성** 측면에서 다음과 같은 한계가 존재합니다.

**첫째, 스케일링 상한이 제한적입니다.** App, Chat, AI 모두 ASG max가 2로 설정되어 있습니다. **인플루언서가 코디 게시물을 올린 직후 App 트래픽이 3~4배 급증**하더라도 EC2는 1대밖에 추가할 수 없습니다. 컨테이너 단위 리소스 스케줄링이 불가능하기 때문에 수요에 맞는 세밀한 확장이 어렵고, 스파이크 트래픽으로 인한 서비스 에러가 발생할 수 있습니다.

**둘째, 컨테이너 장애 시 자동 재배치가 불가능합니다.** 현재 EC2에서 컨테이너가 죽으면 ASG health check → 새 인스턴스 생성 → SSM 설정 로드 → ECR 이미지 pull → docker-compose up 순서로 복구되기까지 수분이 소요됩니다. 컨테이너 상태 기반의 자동 재배치 기능이 없기 때문에 장애 대응이 느립니다.

**셋째, 노드 간 리소스 분산이 어렵습니다.** 현재 t3.medium 3대가 서비스별로 고정 할당되어 항상 실행 중입니다. 새벽 시간대처럼 AI 요청이 거의 없는 상황에서도 AI 인스턴스는 유휴 상태로 비용이 발생합니다. 특정 노드에 부하가 집중되더라도 다른 노드의 여유 리소스를 활용하는 분산이 불가능합니다.

### 2. 서비스 증가에 따른 관리 복잡도 증가

klosetlab은 App, Chat, AI 세 서비스가 각각 독립된 EC2에서 운영되며, 서비스 규모가 커질수록 다음과 같은 운영 복잡도가 증가합니다.

**첫째, 장애 복구에 운영자의 수동 개입이 필요합니다.** 현재도 ALB health check나 CloudWatch를 통해 장애 알림을 받을 수 있습니다. 그러나 알림을 받은 이후 운영자가 직접 EC2에 접속하여 docker-compose로 컨테이너를 재시작해야 합니다. 인플루언서 스파이크처럼 트래픽이 급증하는 상황에서 Chat 컨테이너가 죽는다면, 알림 수신 → 운영자 확인 → SSH 접속 → 재시작까지 수 분이 소요되는 동안 WebSocket 연결이 끊긴 사용자들은 서비스를 이용할 수 없습니다. 또한 장애가 새벽에 발생할 경우 운영자가 알림을 즉시 확인하지 못할 수도 있습니다. 반면 K8s의 auto-healing은 liveness probe가 pod의 비정상 상태를 감지하는 즉시 운영자 개입 없이 자동으로 재시작합니다. 운영자가 알림을 확인하기도 전에 서비스가 이미 복구되어 있을 수 있으며, 특히 트래픽이 집중되는 스파이크 상황에서 복구 지연으로 인한 사용자 이탈을 최소화할 수 있습니다.

**둘째, 전체 서비스 상태를 한 곳에서 파악할 수 없습니다.** 현재는 App, Chat, AI 각각의 EC2에 개별적으로 SSH 접속해야만 컨테이너 상태를 확인할 수 있습니다. K8s에서는 kubectl 명령 하나로 전체 pod의 실행 상태, 재시작 횟수, 리소스 사용량을 한 번에 조회할 수 있습니다. 결국, 장애가 났을 떄 훨씬 더 빠르게 원인을 파악하고 대응할 수 있습니다. 

결과적으로 서비스 규모가 커질수록 장애 대응 과정에서 운영자의 수동 개입이 반복적으로 필요하게 되어 시스템 운영 복잡도가 지속적으로 증가합니다.

### 3. 인스턴스 확장에 따른 지연

- 트래픽 증가 시 **EC2 인스턴스 기반 확장 수행**
- 새로운 인스턴스 생성 및 초기화 과정 필요
- User-data 실행 후 컨테이너 실행

이러한 과정으로 인해

- 새로운 인스턴스가 **서비스에 참여하기까지 시간이 소요됨**
- 급격한 트래픽 증가 상황에서 **즉각적인 확장 대응이 어려움**

즉, **인스턴스 단위 확장은 가능하지만 컨테이너 단위의 빠른 확장 대응은 제한적이다.**

## 1.2 Kubernetes 도입 목표

- 서비스 확장성 확보
- 자동 복구(Self-Healing)

앞서 살펴본 기존 아키텍처의 한계는 크게 **컨테이너 운영 관리, 확장성, 장애 대응** 측면에서 나타났다. 이러한 문제를 해결하고 서비스 운영을 보다 안정적이고 효율적으로 관리하기 위해 Kubernetes 기반 컨테이너 오케스트레이션 환경을 도입하고자 한다. Kubernetes 도입을 통해 다음과 같은 목표를 달성하는 것을 목표로 한다.

---

### 1. 컨테이너 단위 리소스 스케줄링 및 클러스터 기반 리소스 관리 (확장성)

현재 시스템은 서비스별로 Auto Scaling Group을 구성하여 인스턴스 단위 확장을 수행하고 있다. 이를 통해 서비스별 확장은 가능하지만, 각 EC2 인스턴스 내부에서는 Docker 컨테이너가 직접 실행되는 구조이기 때문에 **컨테이너 단위의 리소스 스케줄링 기능이 존재하지 않는다.**

이러한 구조에서는 다음과 같은 한계가 존재한다.

- 특정 인스턴스에 **컨테이너 부하가 집중될 수 있음**
- 컨테이너를 **다른 노드로 자동 재배치하는 기능 부재**
- 인스턴스 간 **리소스 활용을 효율적으로 조정하기 어려움**

인플루언서 스파이크 시나리오에서 이 구조의 한계가 드러납니다. 인플루언서 게시물 업로드 직후 AI 추천 요청이 폭증하면 AI 서비스의 ASG가 인스턴스를 추가하지만, 인스턴스 부팅 시간(수 분)이 지나서야 트래픽을 받을 수 있습니다. 반면 같은 시점에 App이나 Chat 인스턴스의 리소스가 남아 있어도 이를 AI에 활용할 방법이 없습니다.

Kubernetes를 도입하면 다음과 같은 기능을 활용할 수 있다.

- **Kubernetes Scheduler**를 통해 CPU와 메모리 사용량을 고려하여 Pod를 적절한 노드에 배치
- 특정 노드에 부하가 집중될 경우 **다른 노드에 Pod를 분산 배치**
- 노드 장애 발생 시 **Pod를 다른 노드로 자동 재배치**
- Pod 실행 시 **Resource Request와 Limit 설정**으로 효율적인 리소스 관리

Kubernetes를 도입하면 App, Chat, AI Pod을 동일한 워커 노드 풀에서 스케줄러가 CPU/메모리 여유를 보고 배치하기 때문에, 스파이크 발생 시 남는 노드 리소스를 즉시 활용할 수 있습니다. 

또한 각 Pod에 Resource Request/Limit을 설정하면 AI Pod이 **과도한 CPU를 점유해 같은 노드의 App/Chat Pod 성능에 영향을 주는 상황을 방지**할 수 있습니다.

결과적으로 Kubernetes는 인스턴스 단위가 아닌 **컨테이너 단위에서 리소스를 관리하고 스케줄링할 수 있는 환경을 제공**하며, 이를 통해 특정 노드에 부하가 집중되는 문제를 완화하고 전체 시스템의 리소스 활용 효율을 높일 수 있다.

---

### 2. 자동 복구(Self-Healing) 기반 서비스 운영 (안정성)

현재 Docker 기반 환경에서는 서비스 장애가 발생할 경우 운영자가 직접 서버에 접속하여 문제를 확인하고 서비스를 다시 실행해야 하는 경우가 존재한다.

예를 들어 다음과 같은 상황이 발생할 수 있다.

- 컨테이너 내부 **애플리케이션 오류 발생**
- **잘못된 설정**으로 인해 서비스 비정상 동작
- 컨테이너 **프로세스 종료 또는 Crash**

문제가 발생한 상태의 컨테이너가 실행된 상태로 유지되기 때문에 서비스 장애가 지속될 수 있으며, 운영자가 직접 서버에 접속하여 문제를 확인하고 서비스를 재시작하거나 다시 배포해야 하는 상황이 발생한다.

현재 klosetlab 인프라에는 Discord 알람을 통한 장애 감지 체계가 구성되어 있어, 컨테이너 장애 발생 시 운영자에게 통보가 가능합니다. 그러나 장애를 감지하더라도 운영자가 직접 서버에 접속하여 컨테이너를 재시작하거나 재배포해야 하기 때문에, 감지 이후 복구까지 일정 시간이 소요됩니다.

인플루언서 스파이크가 진행되는 상황에서 AI Pod이 OOM으로 비정상 종료되는 경우를 예로 들 수 있습니다. Discord 알람이 발생하더라도 운영자가 알람을 확인하고 서버에 접속하여 컨테이너를 재시작하기까지 수 분이 걸리며, 그 사이에 들어오는 AI 추천 요청은 전부 실패합니다.

Kubernetes 환경에서는 이러한 문제를 해결하기 위해 **컨테이너 상태를 직접 감시하는 메커니즘**을 제공한다. Kubernetes는 Pod와 컨테이너 상태를 지속적으로 모니터링하며, 문제가 발생할 경우 다음과 같은 방식으로 자동 복구를 수행한다.

- 컨테이너 장애 발생 시 **Pod 자동 재시작**
- 헬스 체크 실패 시 **컨테이너 재생성**
- 노드 장애 발생 시 **다른 노드로 Pod 재배치**

Kubernetes의 Self-Healing은 이 복구 시간을 줄이는 데 의미가 있습니다. kubelet이 컨테이너 상태를 지속적으로 감시하고 있기 때문에, Pod 비정상 종료 시 운영자 개입 없이 즉시 재시작됩니다. Liveness Probe를 설정하면 프로세스는 살아있지만 응답이 없는 상태도 감지하여 컨테이너를 재생성합니다.

---

## 1.3 Kubeadm 선택 이유

우리 서비스는 인플루언서가 게시글을 업로드하거나 특정 콘텐츠가 많은 사용자에게 노출되는 경우, 짧은 시간 동안 트래픽이 급증하는 특성을 가진다. 이러한 서비스 특성 때문에 다음과 같은 인프라 요구사항이 중요하다.

- 트래픽 급증 상황에 대응할 수 있는 **확장성**
- 서비스 장애 발생 시 빠르게 복구할 수 있는 **운영 안정성**
- 다양한 서비스 컴포넌트를 안정적으로 관리할 수 있는 **컨테이너 오케스트레이션 환경**

이를 위해 Kubernetes 기반 인프라 환경을 도입하고자 하였으며, Kubernetes 클러스터 구축 방식으로 **Amazon EKS, Red Hat OpenShift, kubeadm 기반 Kubernetes**를 비교 검토하였다.

---

## 1) Amazon EKS

Amazon EKS는 AWS에서 제공하는 **Managed Kubernetes 서비스**로 Kubernetes Control Plane을 AWS에서 관리해주는 플랫폼이다.

EKS의 주요 장점은 다음과 같다.

- Kubernetes Control Plane **관리 부담 감소**
- AWS 인프라와 **높은 통합성**
- 안정적인 Kubernetes 운영 환경 제공

그러나 EKS는 다음과 같은 특징이 존재한다.

- Kubernetes Control Plane을 **직접 구성하거나 제어하기 어려움**
    - 트래픽 특성에 맞는 클러스터 정책을 직접 설계 하지 못 함
- 클러스터 내부 동작을 **세밀하게 이해하기 어려움**
    - Kubernetes 클러스터 구성과 동작 방식을 직접 이해하고 운영하는 것을 목표
- Control Plane 운영 비용이 추가로 발생함
    - $0.10/hour ⇒ 약 $72/month

---

## 2) Red Hat OpenShift

Red Hat OpenShift는 Kubernetes 기반의 **엔터프라이즈 컨테이너 플랫폼**으로 Kubernetes 위에 다양한 운영 도구와 개발 환경이 통합된 플랫폼이다.

OpenShift의 주요 특징은 다음과 같다.

- Kubernetes 기반 **엔터프라이즈 플랫폼**
- CI/CD 및 개발 환경 통합
- 다양한 운영 관리 기능 제공

그러나 OpenShift는 다음과 같은 특징을 가진다.

- 플랫폼 구조가 비교적 **무겁고 복잡함**
    - OpenShift가 제공하는 많은 기능을 이미 다른 방식으로 운영 중
        - 불필요한 플랫폼 기능 증가
    - 운영 복잡도 증가
    - 리소스 사용 증가
- 특정 플랫폼 구조에 **의존성이 높음**
- 초기 구축 및 운영 환경 구성이 **상대적으로 복잡**

---

## 3) kubeadm 기반 Kubernetes

kubeadm은 Kubernetes 공식 도구로 Kubernetes 클러스터를 직접 구성할 수 있도록 지원하는 툴이다. 

kubeadm의 주요 특징은 다음과 같다.

- Kubernetes **표준 구조 기반 클러스터 구성 가능**
- Control Plane 구성 요소를 **직접 관리 가능**
- 클러스터 네트워크 및 설정 **유연한 커스터마이징 가능**
- Kubernetes 내부 구조 **학습 및 이해 가능**

특히 우리 서비스는 SNS 기반 플랫폼 특성상 특정 콘텐츠가 확산될 경우 짧은 시간 동안 트래픽이 급격히 증가할 수 있다. 이러한 상황에서는 서비스의 안정적인 운영과 빠른 확장 대응이 중요한 요소가 된다.

kubeadm 기반 Kubernetes 환경에서는 다음과 같은 기능을 통해 이러한 요구사항을 충족할 수 있다.

- 트래픽 특성에 맞는 클러스터 정책 직접 설계
    - Pod 스케줄링 정책
    - HPA 정책
    - 리소스 요청 / 제한
    - 노드 스케일 전략
- 서비스 장애 대응 전략 설계
    - 서비스 다운 시간 최소화
    - 직접 설계하여 서비스 복구 전략 및 트래픽 분산 전략 설계 가능
        - scheduler 정책
        - controller 동작
        - network plugin
        - cluster 구성

이를 통해 특정 서비스에 트래픽이 집중되는 상황에서도 컨테이너 단위 확장이 가능하며, 서비스 장애 발생 시 자동 복구를 통해 운영 안정성을 높일 수 있다.

또한 이번 프로젝트에서는 Kubernetes 클러스터를 단순히 사용하는 것에 그치지 않고, 컨테이너 오케스트레이션 구조를 직접 설계하고 이해하는 것을 목표로 설정하였기 때문에 kubeadm 기반 클러스터 구성이 적합하다고 판단하였다.

---

# 2. Kubernetes 클러스터 아키텍처 설계

## 2.1 전체 아키텍처 개요

- Kubernetes 클러스터 구성
- 외부 트래픽 흐름
- 내부 서비스 통신 구조

(여기에 아키텍처 다이어그램)

---

## 2.2 노드 구성

Kubernetes 클러스터는 **Control Plane Node와 Worker Node로 구성된 구조**로 설계하였다. Control Plane은 클러스터 전체 상태를 관리하고 스케줄링을 수행하는 역할을 담당하며, Worker Node는 실제 애플리케이션 컨테이너(Pod)가 실행되는 노드이다.

우리 서비스는 안정적인 운영을 고려하여 **3개의 Control Plane Node와 2개의 Worker Node로 클러스터를 구성하였다.**

---

## Control Plane Node

Control Plane Node는 Kubernetes 클러스터의 **중앙 관리 역할**을 수행하며 클러스터 상태 관리, 스케줄링, 노드 관리 등의 기능을 담당한다. kubeadm을 활용하여 Control Plane을 직접 구성할 예정이다.

Control Plane Node는 다음과 같은 주요 구성 요소로 이루어진다.

- **kube-apiserver**
    - 사용자 요청 및 클러스터 내부 컴포넌트의 요청을 처리하는 역할을 수행
        - 클러스터 관리 작업 및 리소스 상태 변경 요청을 처리
- **etcd**
    - 클러스터 구성 데이터와 상태 정보를 저장하는 데이터 저장소
        - 분산 Key-Value 저장소
- **kube-scheduler**
    - 새로운 Pod가 생성될 때 어느 Worker Node에서 실행될지를 결정하는 스케줄러
        - 노드의 CPU, 메모리와 같은 리소스 상태를 고려하여 Pod를 적절한 노드에 배치하는 역할을 수행
- **kube-controller-manager**
    - 클러스터의 상태를 지속적으로 감시
        - Desired State와 현재 상태를 비교하여 필요한 작업을 수행하는 컨트롤러 집합
        - Node Controller, ReplicaSet Controller 등 여러 컨트롤러가 실행됨

Control Plane Node는 클러스터 전체의 상태를 관리하는 핵심 구성 요소이기 때문에 안정적인 운영을 위해 3개의 Control Plane Node로 구성하여 고가용성을 확보하였다.

---

## Worker Node

Worker Node는 실제 애플리케이션 컨테이너가 실행되는 노드이며 Kubernetes에서 관리되는 Pod가 배치되는 영역이다. 

Spring Backend, FastAPI AI 서비스, 그리고 데이터 관련 서비스 중 Redis, MongoDB, Qdrant를 Worker Node에서 실행하도록 설계하였다.

Worker Node는 Kubernetes Control Plane과 통신하며 Pod 실행 상태를 관리하고 서비스 트래픽을 처리하는 역할을 수행한다.

Worker Node는 다음과 같은 주요 구성 요소로 이루어진다.

- **kubelet**
    - Control Plane에서 전달된 PodSpec을 기반으로 컨테이너를 실행
    - 해당 Pod가 정상적으로 실행되고 있는지를 지속적으로 관리하는 역할을 수행
- **kube-proxy**
    - 네트워크 규칙을 설정하여 서비스 트래픽을 적절한 Pod로 전달하는 역할을 수행
- **container runtime**
    - Docker 또는 containerd와 같은 컨테이너 실행 환경
        - Container Runtime Interface(CRI)를 통해 다양한 컨테이너 런타임과 통합될 수 있음

비용 제약을 고려하여 **2개의 Worker Node를 구성하여 애플리케이션 Pod를 실행하도록 설계하였다.** Kubernetes의 Pod 스케줄링 기능을 통해 Worker Node 간 리소스를 효율적으로 활용할 수 있으며 노드 장애 발생 시 Pod가 다른 노드로 재배치될 수 있도록 클러스터를 구성하였다.

---

## 2.3 노드 수 선정 이유

Kubernetes 클러스터는 **3개의 Control Plane Node와 2개의 Worker Node로 구성**하였다. 노드 수는 서비스 안정성, 운영 비용, 그리고 향후 확장 가능성을 고려하여 결정하였다.

---

### Control Plane Node (3개)

Control Plane Node는 클러스터의 상태 관리 및 스케줄링을 담당하는 핵심 구성 요소이기 때문에 **고가용성 확보를 위해 3개 노드로 구성하였다.**

- Kubernetes 클러스터의 관리 기능은 **Control Plane에 의존**
- Control Plane 장애 발생 시 **클러스터 관리 기능 중단 가능**
- 이를 방지하기 위해 **다중 Control Plane 구조로 설계**

또한 Kubernetes에서 사용하는 **etcd는 quorum 기반으로 동작**하기 때문에 다음과 같은 특징이 있다.

- etcd는 **과반수 노드가 살아 있어야 정상 동작**
- 3개의 Control Plane Node 구성 시 **1개 노드 장애까지 허용 가능**
- Control Plane 장애 상황에서도 **클러스터 관리 기능 유지 가능**

따라서 서비스 안정성과 클러스터 운영 안정성을 고려하여 **3개의 Control Plane Node를 구성하였다.**

---

### Worker Node (2개)

Worker Node는 실제 애플리케이션 Pod가 실행되는 환경으로 서비스 트래픽을 처리하는 역할을 담당한다.

우리 서비스에서는 다음과 같은 주요 워크로드가 존재한다.

- **Spring Backend 및 Chat Spring**
    - 사용자 요청을 처리하는 API 서비스
- **FastAPI AI 서비스**
    - 코디 추천 및 AI 기반 연산 수행
- **Redis, MongoDB, Qdrant**
    - 캐시 및 데이터 저장, 벡터 검색을 담당하는 데이터 서비스

일반적으로 이러한 서로 다른 워크로드를 고려하면 API 서비스, AI 서비스, 데이터 서비스를 분리하여 **여러 Worker Node로 구성하는 것이 이상적**이다.

그러나 **클라우드 인프라 운영 비용을 고려하여 Worker Node를 2개로 구성하였다.**

---

### **1. 최소 Worker Node 구성**

초기 클러스터는 다음과 같은 최소 구조로 설계하였다.

```
Control Plane Node : 3
Worker Node : 2
```

Worker Node를 최소 구성으로 설계함으로써

- 초기 인프라 운영 비용 절감
- 프로젝트 환경에서의 리소스 사용량 고려
- Kubernetes 클러스터 운영 구조 학습

을 동시에 고려하였다.

---

### 2. Worker Node 간 워크로드 분산

Worker Node가 2개로 구성되더라도 특정 노드에 부하가 집중되지 않도록 **워크로드 분산 구조를 설계하였다.**

예시 구성은 다음과 같다.

### Worker Node 1

- Spring Backend
- Chat Spring
- Redis
- MongoDB

→ **API 요청 처리 중심 노드**

---

### Worker Node 2

- FastAPI AI 서비스
- Redis
- Qdrant

→ **AI 연산 및 데이터 처리 중심 노드**

---

### 3. 서비스 격리를 통한 안정성 확보

AI 추천 서비스는 연산량이 많은 작업을 수행하기 때문에 CPU 사용량이 증가할 수 있다.

만약 이러한 AI 워크로드가 API 서비스와 동일한 노드에서 실행될 경우 다음과 같은 문제가 발생할 수 있다.

- API 응답 지연
- 서버 리소스 경쟁
- 서비스 응답 시간 증가

이를 방지하기 위해 다음과 같은 전략을 적용하였다.

- **AI 서비스와 API 서비스를 서로 다른 Worker Node에 배치**
- Kubernetes의 **Resource Request / Limit 설정을 활용하여 리소스 사용 제한**
- Kubernetes Scheduler가 **노드 리소스를 고려하여 Pod를 배치하도록 구성**

이를 통해 AI 연산이 API 서비스 성능에 영향을 미치지 않도록 설계하였다.

---

### 4. 노드 장애 상황을 고려한 서비스 가용성 확보

Worker Node를 2개로 구성하더라도 Kubernetes의 **Pod 재스케줄링 기능**을 통해 일정 수준의 서비스 가용성을 확보할 수 있다.

노드 장애 발생 시 Kubernetes는 다음과 같은 방식으로 동작한다.

1️⃣ Control Plane이 **노드 상태 이상 감지**

2️⃣ 해당 노드에서 실행 중인 Pod 상태 변경

3️⃣ 다른 Worker Node에서 **Pod 재생성**

예를 들어

```
Worker Node 2 장애
→ FastAPI Pod 종료
→ Worker Node 1에서 Pod 재생성
```

이러한 구조를 통해 노드 장애 상황에서도 **서비스가 완전히 중단되지 않도록 클러스터를 구성하였다.**

---

### 5. 향후 확장 전략

현재 Worker Node는 비용을 고려하여 **2개 노드로 최소 구성**하였지만 Kubernetes의 수평 확장 구조를 활용하여 서비스 성장에 따라 쉽게 확장할 수 있다.

서비스 트래픽이 증가할 경우 다음과 같은 확장이 가능하다.

- Worker Node 추가
- Pod 수 증가 (Horizontal Pod Autoscaler)
- 특정 워크로드 전용 노드 구성

예를 들어 향후 서비스 규모가 증가할 경우 다음과 같은 구조로 확장이 가능하다.

```
Control Plane : 3
Worker Node : 4 ~ 6
```

이와 같은 구조를 통해 초기에는 비용 효율적인 클러스터를 운영하면서도 서비스 성장에 따라 **유연하게 확장 가능한 인프라 구조를 설계하였다.**

---

## 2.4 노드 인스턴스 스펙 선정

본 Kubernetes 클러스터는 Control Plane Node와 Worker Node로 구성되며, 각 노드는 역할에 맞는 인스턴스 사양을 사용하도록 설계하였다. Control Plane Node는 클러스터 관리 및 스케줄링을 담당하기 때문에 안정적인 운영을 위한 적절한 리소스를 확보하도록 구성하였다. Worker Node는 실제 애플리케이션 컨테이너가 실행되는 환경이므로 서비스 트래픽과 워크로드 특성을 고려하여 인스턴스 사양을 선정하였다.

본 프로젝트에서 사용한 노드 인스턴스 구성은 다음과 같다.

---

## Control Plane 노드 스펙

### 인스턴스: t3.medium (2 vCPU, 4GB RAM) × 3대

Control Plane은 애플리케이션 Pod을 실행하지 않는다.
etcd, kube-apiserver, kube-scheduler, kube-controller-manager만 실행한다.

| 컴포넌트 | CPU | Memory | 역할 |
| --- | --- | --- | --- |
| etcd | 100~200m | 500MB~1GB | 클러스터 상태 저장소 |
| kube-apiserver | 100~300m | 256~512MB | API 요청 처리 |
| kube-scheduler | 50~100m | 64~128MB | Pod 배치 결정 |
| kube-controller-manager | 50~100m | 64~128MB | 상태 조정 루프 |
| OS + kubelet + kube-proxy | 100m | 300MB | 시스템 오버헤드 |
| **합계** | **400~800m** | **1.2~2GB** |  |

t3.medium(2 vCPU, 4GB)은 노드 1대 기준으로 Control Plane 컴포넌트 수용에 충분하다.

---

## Worker Node 스펙

### 인스턴스: t3.large (2 vCPU, 8GB RAM)

### 노드당 실제 Pod 가용 리소스

| 항목 | 전체 | 시스템 오버헤드 | Pod 가용량 |
| --- | --- | --- | --- |
| CPU | 2,000m | 100m | **1,900m** |
| Memory | 8,192Mi | 512Mi | **7,680Mi** |

### 노드 그룹 편성

| 노드 | 배치 Pod | 역할 |
| --- | --- | --- |
| Worker 1 | Spring App, Chat Spring, Redis(main), MongoDB | API 요청 및 채팅 처리 |
| Worker 2 | FastAPI AI, Redis(fastapi), Qdrant | AI 추론 및 벡터 검색 |

AI 서비스를 별도 노드로 분리하는 이유는 FastAPI AI의 CPU 집중 점유가 Spring App/Chat의 응답 지연을 유발하는 것을 방지하기 위함이다. (단, Taint는 적용하지 않아 노드 장애 시 재스케줄링을 허용한다.)

## 2.5. Pod별 Resource Request / Limit

### 산정 원칙

- **Memory**: 프로세스 구성 요소별 점유량 합산으로 역산한다. JVM 플래그, Redis maxmemory, MongoDB cacheSizeGB 등 설정값을 명시하고 Limit을 도출한다.
- **CPU**: 초기값을 설정하고 부하 테스트 후 재산정한다.

### 최종 설정 요약

| Pod | 종류 | CPU Request | CPU Limit | Memory Request | Memory Limit | HPA min | HPA max |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Spring App | Deployment | 250m | 500m | 768Mi | 1Gi | 1 | **3** |
| Chat Spring | Deployment | 250m | 500m | 800Mi | 1Gi | 1 | **3** |
| FastAPI AI | Deployment | 300m | 600m | 900Mi | 1Gi | 1 | **5** |
| Redis (main) | StatefulSet | 100m | 200m | 384Mi | 512Mi | 1 | 1 |
| Redis (fastapi) | StatefulSet | 100m | 200m | 288Mi | 384Mi | 1 | 1 |
| MongoDB | StatefulSet | 100m | 300m | 680Mi | 1Gi | 1 | 1 |
| Qdrant | StatefulSet | 100m | 200m | 360Mi | 512Mi | 1 | 1 |

---

### Spring App — Memory 산정

| 구성 요소 | 크기 | 근거 |
| --- | --- | --- |
| JVM 힙 (-Xmx) | 512MB | 명시적 설정값 |
| Metaspace | 128MB | Spring Boot 클래스 로딩 기준 |
| 스레드 스택 | 100MB | 200스레드 × 512KB |
| RDS 커넥션 풀 | 10MB | HikariCP 기본 10커넥션 × 1MB |
| Redis 커넥션 | 10MB | Lettuce 커넥션 풀 기준 |
| **합계** | **760MB** |  |
- Memory Request = 760MB → 768Mi
- Memory Limit   = 760MB + GC 버퍼 및 일시적 객체 증가 여유 → 1Gi
- CPU 초기값 250m(Request) / 500m(Limit). 부하 테스트 후 재산정.

---

### Chat Spring — Memory 산정

| 구성 요소 | 크기 | 근거 |
| --- | --- | --- |
| JVM 힙 (-Xmx) | 512MB | 명시적 설정값 |
| Metaspace | 128MB | Spring Boot 클래스 로딩 기준 |
| 스레드 스택 | 100MB | 200스레드 × 512KB |
| RDS 커넥션 풀 | 10MB | HikariCP 기본 10커넥션 × 1MB |
| MongoDB 커넥션 | 10MB | MongoDB Java Driver 커넥션 풀 기준 |
| Redis 커넥션 | 10MB | Lettuce 커넥션 풀 기준 |
| WebSocket 커넥션 | 20MB | 1,000커넥션 × 20KB (소켓 버퍼 8KB + 세션 객체 12KB) |
| **합계** | **790MB** |  |
- Memory Request = 790MB → 800Mi
- Memory Limit   = 790MB + 메시지 버퍼 증가 및 GC 버퍼 → 1Gi
- CPU 초기값 250m(Request) / 500m(Limit). 부하 테스트 후 재산정.

---

### FastAPI AI — Memory 산정

| 구성 요소 | 크기 | 근거 |
| --- | --- | --- |
| 실 측정 | **811MB** |  |
- Memory Request = 811MB → 900Mi  (모델 상주 보장 최소치)
- Memory Limit   = 900MB + 배치 추론 시 중간 텐서 버퍼 여유 → 1Gi

CPU 초기값 300m(Request) / 600m(Limit). 부하 테스트 후 재산정.

---

### Redis (main) — Memory 산정

```java
# redis.conf
maxmemory 300mb
maxmemory-policy allkeys-lru
```

| 캐시 데이터 항목 | 크기 | 키 수 | 합계 |
| --- | --- | --- | --- |
| 세션 토큰 | 200B | 3만개 (DAU 기준) | 6MB |
| 피드 캐시 (페이지 단위) | 2KB | 3만개 | 60MB |
| Pub/Sub 메시지 버퍼 | 가변 | - | 50MB |
| **합계** |  |  | **116MB** |

maxmemory는 300MB로 유지하여 트래픽 급증 여유분을 확보한다.

- Memory Request = maxmemory(300MB) + Redis 프로세스(30MB) + OS 오버헤드(50MB) = 380MB → 384Mi
- Memory Limit   = maxmemory(300MB) + 오버헤드(80MB) + Pub/Sub 버퍼 급증 여유(132MB) = 512MB → 512Mi
- CPU 초기값 100m(Request) / 200m(Limit). 부하 테스트 후 재산정.

---

### Redis (fastapi) — Memory 산정

```java
# redis.conf
maxmemory 200mb
maxmemory-policy allkeys-lru
```

| 캐시 데이터 항목 | 크기 | 키 수 | 합계 |
| --- | --- | --- | --- |
| AI 추천 결과 캐시 | 5KB (JSON 응답) | 3만개 (스타일 태그 조합 수) | 150MB |
- Memory Request = maxmemory(200MB) + 오버헤드(80MB) = 280MB → 288Mi
- Memory Limit   = maxmemory(200MB) + 오버헤드(80MB) + 여유(80MB) = 360MB → 384Mi
- CPU 초기값 100m(Request) / 200m(Limit). 부하 테스트 후 재산정.

---

### MongoDB — Memory 산정

```java
env:
- name: MONGO_INITDB_CONFIG
  value: "storage.wiredTiger.engineConfig.cacheSizeGB: 0.5"
```

| 구성 요소 | 크기 | 근거 |
| --- | --- | --- |
| WiredTiger 캐시 | 512MB | cacheSizeGB: 0.5 명시 설정 |
| 커넥션 버퍼 | 50MB | Chat Spring 커넥션 10개 × 5MB |
| MongoDB 프로세스 기본 | 100MB | 저널링, 인덱스 메타데이터 포함 |
| **합계** | **662MB** |  |
- Memory Request = 662MB → 680Mi
- Memory Limit   = 662MB + 동시 쓰기 집중 구간 버퍼 여유 → 1Gi
- CPU 초기값 100m(Request) / 300m(Limit). 부하 테스트 후 재산정.

---

### Qdrant — Memory 산정

- 벡터 1개 크기 = 512차원 × 4바이트(float32) = 2KB
- 패션 아이템 수 = 10만건 (가정)
- 원시 벡터 데이터 = 10만 × 2KB = 200MB
- HNSW 그래프 오버헤드 = 원시 데이터의 약 50%
- HNSW 인덱스 총 크기 = 200MB × 1.5 = 300MB

| 구성 요소 | 크기 | 근거 |
| --- | --- | --- |
| HNSW 인덱스 | 300MB | 10만 벡터 × 2KB × HNSW 오버헤드 1.5배 |
| Qdrant 프로세스 기본 | 50MB | API 서버, 세그먼트 관리 |
| **합계** | **350MB** |  |
- Memory Request = 350MB → 360Mi
- Memory Limit   = 350MB + 아이템 수 증가 및 검색 결과 버퍼 여유 → 512Mi

CPU 초기값 100m(Request) / 200m(Limit). 부하 테스트 후 재산정.

---

## 2.5 네트워크 설계

### CNI으로 Calico 선택 이유

Kubernetes 클러스터에서 네트워크는 Pod 간 통신, 서비스 트래픽 전달, 외부 요청 처리 등 클러스터 전체 동작에 중요한 역할을 한다. Kubernetes에서는 이러한 네트워크 기능을 제공하기 위해 **CNI(Container Network Interface)** 기반 네트워크 플러그인을 사용한다.

우리 서비스는 SNS 기반 플랫폼 특성상 특정 콘텐츠가 확산될 경우 짧은 시간 동안 트래픽이 급격히 증가할 수 있다. 이러한 상황에서는 서비스 간 통신이 안정적으로 이루어지는 네트워크 구조가 중요하다.

또한 이번 프로젝트에서는 Kubernetes 네트워크 구조를 직접 설계하고 이해하는 것을 목표로 설정하고 있으며, Kubernetes 환경을 처음 도입하는 상황이기 때문에 운영 복잡도가 지나치게 높은 네트워크 플러그인을 사용하는 것은 초기 클러스터 운영에 부담이 될 수 있다. 따라서 안정적인 네트워크 기능을 제공하면서도 비교적 단순한 구조로 운영할 수 있는 CNI를 선택하는 것이 중요하다고 판단하였다.

이를 기반으로 Kubernetes 클러스터 네트워크 구성을 위해 **Calico, Flannel, Cilium**을 비교 검토하였으며 서비스 특성과 운영 환경을 고려하여 적절한 CNI를 선택하였다.

---

# 1) Flannel

Flannel은 Kubernetes에서 가장 기본적인 CNI 플러그인 중 하나로 **단순한 네트워크 구성**을 제공하는 경량 네트워크 솔루션이다.

Flannel의 주요 특징은 다음과 같다.

- 단순한 네트워크 구조
- 설치 및 설정이 간단
- 낮은 운영 복잡도

그러나 Flannel은 다음과 같은 한계가 존재한다.

- 네트워크 정책(Network Policy) 기능 부족
- 보안 정책 적용 제한
- 대규모 클러스터 환경에서 네트워크 제어 기능 부족

특히 우리 서비스는 서비스 트래픽 증가에 따른 네트워크 제어와 서비스 간 통신 관리가 중요하기 때문에 **Flannel의 제한적인 네트워크 정책 기능은 서비스 운영에 충분하지 않다고 판단하였다.**

---

# 2) Cilium

Cilium은 eBPF 기반으로 동작하는 고성능 Kubernetes 네트워크 플러그인으로 **고급 네트워크 기능과 보안 정책을 제공하는 CNI**이다.

Cilium의 주요 특징은 다음과 같다.

- eBPF 기반 고성능 네트워크 처리
- 고급 네트워크 정책 지원
- 서비스 메시 수준의 트래픽 가시성 제공
- 보안 정책 및 트래픽 제어 기능 강화

그러나 Cilium은 다음과 같은 특징을 가진다.

- 네트워크 구조가 비교적 복잡
- 운영 및 관리 난이도 증가
- 추가적인 운영 학습 비용 발생

또한 이번 프로젝트에서는 Kubernetes 네트워크 구조를 직접 설계하고 이해하는 것을 목표로 설정하고 있다. 동시에 Kubernetes 환경을 처음 도입하는 상황이기 때문에 초기 클러스터 구성 단계에서 운영 복잡도가 지나치게 높은 네트워크 플러그인을 사용하는 것은 운영 부담이 될 수 있다.

---

# 3) Calico

Calico는 Kubernetes에서 널리 사용되는 CNI 플러그인으로 **네트워크 정책과 안정적인 Pod 네트워크를 제공하는 CNI**이다.

Calico의 주요 특징은 다음과 같다.

- Kubernetes Network Policy 지원
- 안정적인 Pod 네트워크 구성
- **BGP 기반 네트워크 라우팅을 지원**
    - 클러스터 노드 간 Pod 네트워크 통신을 효율적으로 구성할 수 있음

Calico는 다음과 같은 기능을 통해 우리 서비스의 요구사항을 충족할 수 있다.

- Kubernetes Network Policy 지원
    - 서비스 간 접근 제어와 네트워크 보안 정책을 적용할 수 있음
    - 안정적으로 관리 가능
- 안정적인 네트워크 기능을 제공
- Cilium보다 비교적 단순한 구조로 운영할 수 있음
    - 초기 클러스터 운영에 적합
- Kubernetes Network Policy와 Pod 네트워크 구조를 명확하게 구성할 수 있음
    - Kubernetes 네트워크 동작 방식 이해 및 학습 가능

# Ingress / Gateway 선택 검토

Kubernetes에서는 외부 트래픽을 클러스터 내부 서비스로 전달하기 위해 **Ingress** 또는 **Gateway API** 기반 구조를 사용할 수 있다.

최근 Kubernetes 공식 문서에서는 기존 Ingress API보다 더 확장성이 높은 **Gateway API 사용을 권장**하고 있다.

Gateway API는 Ingress보다 다음과 같은 장점을 가진다.

- 보다 **확장성 있는 네트워크 구조**
    - 역할 분리 구조가 있음
    - 복잡한 네트워크 정책 구성 가능
    - 대규모 네트워크 구조 설계 가능
- L4 / L7 트래픽 정책 분리 가능
- 보다 **세밀한 트래픽 제어 기능 제공**

그러나 Gateway API의 장점은 다음과 같은 환경에서 나타난다.

- 플랫폼 팀 / 네트워크 팀 분리
- 여러 서비스 팀이 같은 클러스터 사용
- 복잡한 트래픽 정책 필요
- TCP / gRPC / multi-gateway 구조

또한 이러한 특징도 존재한다.

- 비교적 **최근에 도입된 API**
- Ingress 대비 **운영 및 구성 난이도가 높은 편**
- 대표적인 Ingress Controller 대비 **생태계와 운영 사례가 상대적으로 적음**

Gateway API 역시 Kubernetes에서 점차 사용이 확대되고 있는 안정적인 네트워크 API이다. 그러나 Gateway API는 Gateway와 Route 리소스를 분리하여 보다 복잡한 네트워크 구조와 다양한 프로토콜(L4, L7) 기반 트래픽 제어를 지원하도록 설계된 API로, 주로 여러 서비스 팀이 하나의 클러스터를 사용하는 플랫폼 환경에서 장점이 나타난다.

우리 서비스는 HTTP 기반 API 중심의 구조로 운영되며, TCP 또는 UDP 기반의 L4 트래픽 제어까지 고려할 필요가 없는 환경이다. 또한 Kubernetes 환경을 처음 도입하는 단계이기 때문에 초기 클러스터 운영에서 지나치게 복잡한 네트워크 구조를 도입하는 것은 운영 부담을 증가시킬 수 있다.

따라서 우리 서비스에서는 서비스 구조와 운영 환경을 고려하여 Gateway API 대신 보다 단순하고 운영 사례가 풍부한 Ingress 기반 구조를 사용하는 것이 적합하다고 판단하였다.

---

# Ingress Controller 비교

Kubernetes에서 Ingress 리소스를 실제로 동작시키기 위해서는 **Ingress Controller**가 필요하다.

대표적으로 다음과 같은 Ingress Controller를 사용할 수 있다.

- NGINX Ingress Controller
- Traefik
- HAProxy Ingress Controller
- AWS ALB Ingress Controller

서비스 특성과 운영 환경을 고려하여 대표적인 Ingress Controller를 비교 검토하였다.

---

# 1) NGINX Ingress Controller

NGINX Ingress Controller는 Kubernetes 환경에서 가장 널리 사용되는 Ingress Controller 중 하나로, **NGINX 기반의 HTTP 프록시 서버를 활용하여 클러스터 내부 서비스로 트래픽을 라우팅하는 방식으로 동작한다.**

주요 특징은 다음과 같다.

- 다양한 HTTP 라우팅 기능 제공
    - 도메인 기반 라우팅
    - Path 기반 라우팅
    - 헤더 기반 라우팅
- 높은 커스터마이징 가능성
    - 다양한 트래픽 제어 설정 가능
    - NGINX 설정을 통한 세밀한 라우팅 정책 구성 가능
- 안정적인 운영 사례 존재

---

# 2) Traefik

Traefik은 클라우드 네이티브 환경에서 사용되는 Ingress Controller로, **HTTP 프록시 기반 트래픽 처리 솔루션이다.**

주요 특징은 다음과 같다.

- 자동 서비스 디스커버리 지원
    - Kubernetes 서비스 및 Pod 상태를 기반으로 자동 라우팅 구성
- 동적 라우팅 설정 지원
    - 트래픽 정책을 동적으로 적용 가능
- 클라우드 네이티브 환경에 최적화된 구조

---

# 3) HAProxy Ingress Controller

HAProxy Ingress Controller는 **고성능 로드 밸런서인 HAProxy 기반**으로 동작하는 Ingress Controller이다.

주요 특징은 다음과 같다.

- 높은 성능의 HTTP 트래픽 처리
    - 대규모 트래픽 환경에서도 안정적인 요청 처리 가능
- 다양한 로드 밸런싱 정책 지원
    - Round Robin
    - Least Connection
    - 다양한 트래픽 분산 정책 적용 가능
- 안정적인 네트워크 처리 성능

---

# 4) AWS ALB Ingress Controller

AWS ALB Ingress Controller는 Kubernetes와 **AWS Application Load Balancer(ALB)** 를 연동하여 사용할 수 있도록 지원하는 Ingress Controller이다.

주요 특징은 다음과 같다.

- AWS ALB와 **직접 연동**
    - Ingress 리소스 생성 시 AWS ALB가 자동 생성됨
- AWS 네트워크 환경과 **높은 호환성**
    - VPC, Security Group, Target Group과 자연스럽게 통합
- HTTP / HTTPS 트래픽 **로드 밸런싱 지원**
- 도메인 기반 라우팅 지원
- TLS 종료 지원
- Multi-AZ 기반 **자동 트래픽 분산**

---

# AWS ALB Ingress Controller 선택 이유

우리 서비스는 다음과 같은 이유로 **AWS ALB 기반 Ingress Controller를 선택하였다.**

- AWS 인프라와 **네이티브 통합 가능**
- 외부 트래픽 처리를 위한 **별도의 Load Balancer 구성 불필요**
    - 네트워크 운영 복잡도 감소
- ALB 기반 **Multi-AZ 트래픽 분산 지원**
    - 가용성 증가
- HTTPS 및 도메인 기반 라우팅 지원
- Kubernetes Service와 **자동 연동 가능**

NGINX, Traefik, HAProxy Ingress Controller는 모두 안정적인 트래픽 처리 기능을 제공하지만 AWS 환경에서는 외부 Load Balancer와 Ingress Controller를 별도로 구성해야 하는 구조를 가진다. 이 경우 네트워크 계층이 추가되며 운영 관리 포인트가 증가할 수 있다.

반면 AWS ALB Ingress Controller는 Kubernetes Ingress 리소스를 기반으로 AWS Application Load Balancer를 자동으로 생성하고 관리할 수 있기 때문에 AWS 네트워크 인프라와 자연스럽게 통합되는 구조를 제공한다. 그리고 초기 Kubernetes 도입 환경에서 클러스터 운영과 네트워크 구성을 단순하게 유지할 수 있다는 장점이 있다.

또한 SNS 기반 플랫폼 특성상 특정 콘텐츠가 확산될 경우 **짧은 시간 동안 트래픽이 급격히 증가할 수 있기 때문에 안정적인 트래픽 분산 구조가 중요하다.**

AWS ALB는 AWS 네트워크 인프라와 통합된 로드 밸런싱 기능을 제공하여 **안정적인 트래픽 처리와 확장성 확보 측면에서 유리한 선택**이 될 수 있다.

따라서 본 프로젝트에서는 **AWS 환경과의 높은 통합성과 안정적인 트래픽 분산 구조를 고려하여 AWS ALB Ingress Controller를 선택하였다.**

---

# 3. 서비스 배포 전략

## 3.1 서비스 구성

---

## 3.2 Deployment 전략

---

## 3.3 Auto Scaling 전략

---

## 3.4 장애 대응 전략

---

# 4. CI/CD 및 배포 자동화

기존 klosetlab은 **GitHub Actions + Docker + ECR + docker-compose** 조합으로 CI/CD를 운영했다. App, Chat, AI 레포가 분리되어 있어서 커밋하면 각 레포의 워크플로가 독립 실행됐고, ECR에 이미지 푸시 기록도 남았다. 잘 동작했다.

그런데 K8s로 전환하는 순간, 이 구조에서 기존에 없던 두 가지 문제가 새로 생긴다. 그 2가지 문제를 알아보고, 해당 기준으로 배포 도구를 선택해보도록 하겠다.

**기준 1. 지금 클러스터에 무엇이 떠 있는지 즉시 알 수 있는가**

기존 docker-compose 방식에서는 배포 명령(`docker-compose up -d`)과 실제 실행이 같은 EC2 위에서 동시에 일어났다. "배포 성공" 로그 = 서비스가 올라와 있다는 뜻이었다.

K8s는 다르다. **`helm upgrade` 성공은 "K8s API가 요청을 받았다"는 뜻이지, "Pod가 지금 그 상태로 떠 있다"는 뜻이 아니다.** 게다가 K8s는 `kubectl`로 **누구든 클러스터를 직접 수정할 수 있는 진입점이 항상 열려 있다.** 팀원이 장애 대응 중 `kubectl set image`로 클러스터를 직접 수정하면, 파이프라인 로그와 실제 클러스터 상태가 달라진다.

이 상황에서 인플루언서 스파이크 중 Chat 서비스에 버그가 생겼다고 하자. 로그엔 v1.2가 떠 있다고 나오는데 실제론 v1.1이 떠 있다. v1.2에 버그가 있다고 생각하고 v1.1로 롤백했더니 버그가 그대로다. 처음부터 v1.1이 떠 있었기 때문이다. 수천 명이 접속 중인 상황에서 원인도 모르고 엉뚱한 조치만 취하는 시간이 흘러간다.

**기준 2. 잘못된 배포가 나갔을 때 즉시 되돌릴 수 있는가**

기존 방식이라면 ECR에서 이전 태그 이미지를 직접 pull해서 올리면 됐다. 단순했다. K8s 환경에서는 패키징 도구에 따라 롤백 속도가 크게 달라진다.

오후 3시 스파이크 중 Chat 서비스에 긴급 패치를 배포했는데 버그가 있었다. 메시지 전송이 아예 안 된다. **이 순간 롤백에 1~2분이 걸리는 것과 수초 안에 되는 것의 차이는 크다.**

위의 기준을 만족시킬 수 있는 배포 도구를 선택해보도록 하겠다. 

### CI 도구: Jenkins vs GitHub Actions

CI는 코드를 받아서 테스트하고 ECR에 이미지를 올리는 역할이다. 이 도구는 K8s 상태와 직접 관련이 없기 때문에 기준 1, 2가 아니라 **보안과 비용**으로 판단했다.

**GitHub Actions의 문제**

레포가 App, Chat, AI로 분리되어 있어서 runner가 겹치는 문제는 없다. ECR 푸시 기록도 남는다. CI 역할만 보면 기존과 동일하게 잘 동작한다.

문제는 K8s 배포 연동 방식에서 생긴다. GitHub Actions에서 K8s에 직접 배포하려면 클러스터 접근 권한이 담긴 kubeconfig를 GitHub Secrets에 저장해야 한다. kubeconfig는 클러스터에 무엇이든 할 수 있는 마스터 키다. **이걸 외부 서비스인 GitHub 서버에 저장한다는 건, 클러스터 전체를 GitHub 보안에 맡기는 것과 같다. GitHub 계정이 털리거나 Secrets가 유출되면 클러스터가 통째로 노출된다.**

비용 문제도 있다. **GitHub Actions는 빌드 시간 단위로 과금한다**. 인플루언서 스파이크 이후 App, Chat, AI 세 서비스에 동시에 핫픽스가 들어오면 세 레포의 Actions가 동시에 돌아간다. 이 순간 비용이 얼마나 나올지 예측하기 어렵다.

**Jenkins가 합리적인 이유**

Jenkins 서버를 클러스터와 같은 VPC 내부에 두면 kubeconfig를 외부에 노출할 필요가 없다. 클러스터 접근이 VPC 내부 네트워크에서만 이루어지기 때문에, GitHub 계정이 털려도 클러스터는 안전하다. 기존 EC2를 Jenkins 서버로 재활용하면 추가 비용도 없다. 세 서비스가 동시에 빌드를 돌려도 비용이 고정이다.

|  | GitHub Actions | Jenkins |
| --- | --- | --- |
| **보안** | kubeconfig를 GitHub 서버에 저장, 외부 유출 위험 | VPC 내부 접근, 클러스터 키 외부 노출 없음 |
| **비용** | 빌드 시간 과금, 동시 배포 시 예측 불가 | 기존 EC2 재활용, 고정 비용 |

### 배포 방식: GitOps(ArgoCD) vs Jenkins 직접 배포 - 기준 1

이건 "Jenkins가 직접 K8s에 배포할 것인가, ArgoCD를 중간에 둘 것인가"의 문제다. **기준 1(지금 클러스터에 무엇이 떠 있는지 즉시 알 수 있는가)** 으로 판단했다.

**Jenkins 직접 배포 — 기준 1 실패**

Jenkins에서 `helm upgrade`를 직접 실행하는 방식이다. 파이프라인 로그에 배포 기록이 남는다.

문제는 이 로그가 "배포 명령을 실행했다"는 기록이지, "클러스터가 지금 그 상태다"라는 보장이 아니라는 점이다. 팀원이 장애 대응 중 `kubectl set image`로 클러스터를 직접 수정하는 순간, Jenkins 로그와 실제 클러스터 상태가 달라진다. 기준 1에서 설명한 문제가 그대로 발생한다.

**GitOps + ArgoCD — 기준 1 해결**

ArgoCD는 클러스터 안에서 Git을 계속 감시한다. Git 상태와 클러스터 상태가 달라지는 순간 자동으로 Git 쪽으로 되돌린다. 누가 `kubectl`로 직접 수정해도 ArgoCD가 감지하고 Git 상태로 복구한다. Git에 있는 것만 클러스터에 존재할 수 있다.

장애가 터졌을 때 Git 히스토리만 보면 지금 클러스터 상태를 그대로 알 수 있다. ArgoCD UI에서 지금 클러스터에 떠 있는 이미지 태그, 마지막 배포 시각, 동기화 상태를 한 화면에서 바로 확인한다. "로그와 현실이 다른" 상황 자체가 구조적으로 불가능해진다.

|  | Jenkins 직접 배포 | GitOps (ArgoCD) |
| --- | --- | --- |
| **기준 1** (클러스터 상태 파악) | 로그 ≠ 실제 상태일 수 있음 | Git = 클러스터 상태 항상 보장, UI에서 즉시 확인 |

**→ GitOps + ArgoCD.** Git 하나가 클러스터의  **'단일 진실 원천(Single Source of Truth)'** 이 된다

### 패키징 도구: Helm vs Kustomize — 기준 2

패키징 도구는 K8s 설정 파일을 어떻게 관리하고 배포할지의 문제다. **기준 2(잘못된 배포가 나갔을 때 즉시 되돌릴 수 있는가)** 로 판단했다.

**Kustomize — 기준 2 실패**

Kustomize는 설정 파일 관리 도구다. 자체 릴리스 히스토리가 없다. 잘못된 배포를 되돌리려면 Git을 직접 건드려야 한다.

오후 3시 스파이크 중 Chat v1.3에 버그가 발견됐다. 롤백 과정이 이렇다.

1. Git에서 revert 커밋 작성  (급할수록 실수 가능)
2. GitHub에 push
3. ArgoCD가 변경 감지        (webhook 있어도 수초~수십초 소요)
4. ArgoCD sync 실행
5. K8s가 Pod 띄우고 헬스체크 통과까지 대기

단계가 5개다. 빠르면 1~2분, ①번에서 실수가 끼면 그 이상이다.

**Helm — 기준 2 해결**

Helm은 배포할 때마다 릴리스 히스토리를 자동으로 쌓는다. 게임의 세이브 포인트처럼, 배포할 때마다 돌아올 수 있는 지점이 자동으로 생긴다.

- 릴리스 1 (오전 10시) — Chat v1.1, 정상
- 릴리스 2 (오후 1시)  — Chat v1.2, 정상
- 릴리스 3 (오후 3시)  — Chat v1.3, 버그 있음  ← 지금 여기

버그를 발견한 순간 할 일은 하나다.

`helm rollback klosetlab-chat 2`

Git을 건드릴 필요 없다. ArgoCD 감지를 기다릴 필요 없다. 이 명령 하나가 K8s에 직접 전달되고, 수초 안에 Chat v1.2가 다시 클러스터에 반영된다.

|  | Kustomize | Helm |
| --- | --- | --- |
| **기준 2** (빠른 복구) | Git revert → push → ArgoCD 감지 → sync, 단계 5개 | `helm rollback` 명령 하나, 즉시 반영 |
| 환경별 설정 분리 | base + overlay 구조 | values + values-staging 오버라이드 |

**→ Helm.** 자체 릴리스 히스토리로 스파이크 상황에서도 즉시 롤백 가능하다.

---

# 5. 운영 시나리오

## 5.1 노드 장애 발생 시

---

## 5.2 Rolling Update 과정

---