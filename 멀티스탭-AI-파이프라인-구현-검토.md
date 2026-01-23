# 단계 4: 멀티스텝 AI/파이프라인 구현

> 본 문서는 AI 옷장 프로젝트의 **멀티스텝 AI 파이프라인** 설계를 상세히 기술합니다.

---

## 목차

1. [개요 및 멀티스텝 도입 이유](#1-개요-및-멀티스텝-도입-이유)
2. [버전별 기능 범위 (V1/V2/V3)](#2-버전별-기능-범위)
3. [V2 이미지 처리 파이프라인](#3-v2-이미지-처리-파이프라인)
4. [모델·도구·프레임워크 목록](#4-모델도구프레임워크-목록)
5. [Latency 기준 및 병목 분석](#5-latency-기준-및-병목-분석)

---

## 1. 개요 및 멀티스텝 도입 이유

### 1.1 서비스 개요

AI 옷장은 사용자의 옷을 등록·분석하고, 자연어로 코디를 추천받으며, 가상으로 착용해볼 수 있는 서비스입니다.

### 1.2 멀티스텝 도입 이유

| 도입 이유 | 설명 | 기대 효과 |
|----------|------|----------|
| **정확도 향상** | 복잡한 작업을 작은 단위로 분해 | 각 단계별 최적 모델 적용 가능 |
| **비용 최적화** | 무거운 모델 호출 전 경량 모델로 필터링 | 불필요한 고비용 연산 방지 |
| **UX 개선** | 시간 소요 작업을 비동기로 분리 | 즉각적인 반응 제공 |
| **모듈화** | 각 단계가 독립적인 입출력을 가짐 | 모델 교체/유지보수 용이 |

---

## 2. 버전별 기능 범위

| 파이프라인 | V1 (MVP) | V2 (핵심 기능) | V3 (고도화) |
|-----------|:--------:|:-------------:|:-----------:|
| **GPU/Infra** | A10 (24GB) | A10 (24GB) | A10 (24GB) |
| **Segmentation** | **YOLOv8s + GrabCut** | **YOLOv8s + SAM** | YOLOv8s + SAM(미정) |
| **정면화 모델** | - | **SD 1.5 + ControlNet** | SD 1.5 + ControlNet |
| **P1: 옷 등록** | 정면 플랫레이만 | 착용샷 정면화 추가 | V2와 동일 |
| **P2: 코디 추천** | **내 옷장 기반** (gpt-4o-mini) | **+ 커머스 검색** (Shopping) | V2 동일 |
| **P5: 가상 착용** | **Nano Banana** | **VTON Preview (08-04)** | **VTON Preview (08-04)** |

> 💡 **V3 = V2 모델 스택 유지**: 예산 제약으로 SDXL/OpenPose 도입 보류
> 
> 🔧 **V3+ 고도화 옵션**: Mask2Former를 DeepFashion2로 파인튜닝하면 YOLO 대체 가능 (추가 연구 필요)

---

## 3. 이미지 처리 파이프라인 (V1/V2)

### 3.1 V1 파이프라인: Segmentation + Refinement

**"정면으로 촬영된 단일 의류 이미지만 처리 (YOLOv8 기반)"**

```
┌─────────────────────────────────────────────────────────────────┐
│                    V1 파이프라인                                 │
├─────────────────────────────────────────────────────────────────┤
│   [정면 플랫레이 이미지 1장]                                     │
│          │                                                      │
│          ▼                                                      │
│   ┌─────────────────────────────────────────────────┐           │
│   │ Step 1: Segmentation (YOLOv8-seg)               │           │
│   │   • 의류 영역 감지 및 마스크 추출               │           │
│   │   • 확률기반 유형 판별 (상의/하의/아우터 등)     │           │
│   └─────────────────────────────────────────────────┘           │
│          │                                                      │
│          ▼                                                      │
│   ┌─────────────────────────────────────────────────┐           │
│   │ Step 2: Refinement (OpenCV GrabCut)             │           │
│   │   • YOLO 마스크를 초기 힌트로 배경 정밀 제거      │           │
│   └─────────────────────────────────────────────────┘           │
│          │                                                      │
│          ▼                                                      │
│   ┌─────────────────────────────────────────────────┐           │
│   │ Step 3: Feature Extraction                      │           │
│   │   • 속성 분류 (Fashion-CLIP)                    │           │
│   │   • 캡션/임베딩 (BLIP-2)                        │           │
│   └─────────────────────────────────────────────────┘           │
│          │                                                      │
│          ▼                                                      │
│   [S3 저장 + VectorDB 저장]                                     │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 [PLANNED] V2 파이프라인: Generative Frontalization + SAM

**"착용샷/다양한 형태의 옷을 정밀 분리 + 정면화"**

```
┌─────────────────────────────────────────────────────────────────┐
│                    V2 파이프라인 (예정)                          │
├─────────────────────────────────────────────────────────────────┤
│   [다양한 이미지: 착용샷, 측면, 멀티아이템]                       │
│          │                                                      │
│          ▼                                                      │
│   ┌─────────────────────────────────────────────────┐           │
│   │ Step 1: Detection (YOLOv8s-seg)                 │           │
│   │   • 착용샷/다중 아이템 판별                      │           │
│   │   • 박스 좌표 추출 (SAM 프롬프트용)              │           │
│   └─────────────────────────────────────────────────┘           │
│          │                                                      │
│          ▼                                                      │
│   ┌─────────────────────────────────────────────────┐           │
│   │ Step 2: Refinement (SAM)                        │           │
│   │   • YOLO 박스를 프롬프트로 사용                  │           │
│   │   • 정밀 마스크 생성 (경계 품질 95%+)            │           │
│   └─────────────────────────────────────────────────┘           │
│          │                                                      │
│          ▼                                                      │
│   ┌─────────────────────────────────────────────────┐           │
│   │ Step 3: Generative Frontalization               │           │
│   │   • SD 1.5 + ControlNet                         │           │
│   │   • 비정면 의류를 정면 플랫레이로 변환           │           │
│   └─────────────────────────────────────────────────┘           │
│          │                                                      │
│          ▼                                                      │
│   [S3 저장] → [Feature Extraction (CLIP/BLIP)] → [VectorDB]    │
└─────────────────────────────────────────────────────────────────┘
```

> 💡 **V1 vs V2 차이**: GrabCut → **SAM** (착용샷 겹침 처리 강화)
---

## 4. 모델·도구·프레임워크 목록

### 4.1 Vision Service 모델

| Step | 기능 | 모델 | VRAM | V1 | V2 |
|:---:|------|------|:----:|:---:|:---:|
| 1 | 세그멘테이션(Detection) | **YOLOv8-seg (DeepFashion2)** | 0.5GB | ✅ | ✅ |
| 2 | 마스크 정제(Refinement) | **OpenCV GrabCut** | 0 (CPU) | ✅ | ✅ |
| 3 | 정면화 생성 | SD 1.5 + ControlNet | 8.0GB | - | ✅ |
| 4 | 속성 분류 | Fashion-CLIP | 0.6GB | ✅ | ✅ |
| 5 | 캡션/임베딩 | BLIP-2 (4bit) | 2.5GB | ✅ | ✅ |


### 4.2 외부 API

| 용도 | 서비스 | 비용 |
|:---:|--------|:----:|
| LLM (코디 추천) | GPT-4o-mini | $0.00045/요청 |
| VTON (가상 착용) | VTON Preview (08-04) | $0.13/장 |

---

## 5. Latency 기준 및 병목 분석

### 5.1 Step별 예상 Latency (A10 GPU 기준)

| Step | 기능 | p50 | p95 | p99 | 비고 |
|:---:|------|:---:|:---:|:---:|------|
| 1 | **감지/분리/마스킹** | 50ms | 70ms | 90ms | **YOLOv8-seg (All-in-One)** |
| 2 | **마스크 정제** | 150ms | 200ms | 300ms | GrabCut (CPU) |
| 3 | **속성 분류** | 20ms | 30ms | 40ms | Fashion-CLIP |
| 4 | **캡션 생성** | 600ms | 800ms | 1000ms | BLIP-2 (병목) |
| - | (V2) 정면화 | 3.0s | 3.5s | 4.0s | SD 1.5 (V2 예정) |
| - | **가상 착용** | **6.0s** | **8.0s** | **10.0s** | **VTON Preview (API)** |

### 5.2 전체 처리 시간

| 이미지 유형 | 예상 시간 | 비고 |
|:----------:|:---------:|------|
| `flat_front` | ~1초 | 정면화 Skip |
| `flat_side` / `hanger` | ~4.5초 | 정면화 포함 |
| `worn` | ~5초 | 포즈 + 정면화 |
| `multi_flat` | ~1초 × N | 아이템 수만큼 |

### 5.3 병목 해소 전략

| 병목 | 해결 방법 |
|:---:|----------|
| 정면화 (~3초) | Serverless 자동 확장 (1대 → 3대) |
| 가상 착용 (~8초) | **비동기 알림 (Webhook/Notification)** |
| 캡션 (600ms) | 비동기 처리 (백그라운드 큐) |

---

## 6. LangGraph 파이프라인 구현

### 6.1 전체 파이프라인 구조 (4개 Graph)

AI 옷장 시스템은 **4개의 독립적인 LangGraph**로 구성됩니다:

```mermaid
flowchart LR
    subgraph P1["파이프라인 1: 옷 등록"]
        V["ValidationGraph(동기)"]
        A["AnalysisGraph(비동기)"]
        V --> A
    end
    
    subgraph P2["파이프라인 2: 코디 추천"]
        O["OutfitRecommendGraph"]
    end
    
    subgraph P3["파이프라인 3: 크롤링"]
        C["CrawlerGraph(배치)"]
    end
    
    subgraph P4["파이프라인 4: 쇼핑"]
        S["ShoppingSearchGraph"]
    end
    
    Upload([이미지 업로드]) --> P1
    Query1([자연어 입력]) --> P2
    Scheduler([배치 스케줄러]) --> P3
    Query2([쇼핑 검색]) --> P4
```

| Graph | 트리거 | 처리 방식 | 목적 |
|:---:|:---:|:---:|------|
| **ValidationGraph** | 이미지 업로드 | 동기 (1-2초) | 어뷰징 체크 후 즉시 응답 |
| **AnalysisGraph** | 어뷰징 통과 | 비동기 | 이미지 분석 + 등록 |
| **OutfitRecommendGraph** | 자연어 입력 | 동기 | 내 옷장에서 코디 추천 |
| **ShoppingSearchGraph** | 자연어 입력 | 동기 | 커머스 상품 코디 추천 |

---

### 6.2 Graph 1: ValidationGraph (동기 어뷰징 체크)

```mermaid
flowchart TD
    START([이미지 업로드 최대 10장]) --> META
    
    subgraph Validation["어뷰징 체크 (동기, ~1-2초)"]
        META["Step 1: 메타데이터 체크 포맷/용량/해상도"]
        DUP["Step 2: 중복 체크 L1: pHash + L2: CLIP"]
        YOLO["Step 3: 도메인 체크 YOLO (패션 아이템?)"]
        NSFW["Step 4: NSFW 체크 Falcons.ai"]
        QUALITY["Step 5: 품질 체크 해상도/블러"]
    end
    
    META --> DUP --> YOLO --> NSFW --> QUALITY
    
    QUALITY --> RESULT{"결과 취합"}
    RESULT -->|PASS| PASS["✅ 분석 대기열 등록"]
    RESULT -->|FAIL| FAIL["❌ 에러 코드 반환"]
    
    PASS --> RESPONSE["200 OK validation_results 반환"]
    FAIL --> RESPONSE
```

**특징:**
- GPU 배치 처리로 10장 동시 검증
- 즉시 응답 반환 (어뷰징 결과)
- PASS된 이미지만 AnalysisGraph로 전달

---

### 6.3 Graph 2: AnalysisGraph (비동기 이미지 분석)

```mermaid
flowchart TD
    START([PASS된 이미지]) --> CLASSIFY
    
    subgraph Analysis["이미지 분석 (비동기)"]
        CLASSIFY["Step 1: 유형 분류 CLIP zero-shot"]
        
        CLASSIFY --> BRANCH{"이미지 유형?"}
        
        BRANCH -->|flat_front| SEG
        BRANCH -->|worn| WORN_SEG["세그멘테이션으로 개별 아이템 추출"]
        BRANCH -->|multi_flat| SEPARATE["Step 3: 아이템 분리 YOLOv8"]
        BRANCH -->|flat_side/hanger| FRONT["Step 4: 정면화 SD+ControlNet"]
        

        WORN_SEG --> FRONT
        SEPARATE --> SEG
        FRONT --> SEG
        
        SEG["Step 5: 세그멘테이션 YOLOv8-seg"]
        REMBG["Step 6: 배경 제거 GrabCut"]
        ATTR["Step 7: 속성 분류 Fashion-CLIP"]
        CAPTION["Step 8: 캡션/임베딩 BLIP-2"]
    end
    
    SEG --> REMBG --> ATTR --> CAPTION
    CAPTION --> SAVE["S3 저장 + VectorDB"]
    SAVE --> END([COMPLETED])
```

---

### 6.4 Graph 3: OutfitRecommendGraph (코디 추천)

```mermaid
flowchart TD
    START([자연어 입력 면접용 깔끔한 코디]) --> PARSE
    
    subgraph Recommend[코디 추천]
        PARSE["Step 1: 쿼리 분석 LLM (GPT-4o-mini)"]
        FILTER["Step 2: Pre-filtering RDB에서 후보 조회"]
        SEARCH["Step 3: 벡터 검색 VectorDB 유사도"]
        COMBINE["Step 4: 코디 조합 LLM 기반 매칭"]
        VTON["Step 5: 가상 착용 VTON API"]
    end
    
    PARSE --> FILTER --> SEARCH --> COMBINE --> VTON
    VTON --> END(["3-5개 코디 추천"])
```

---

### 6.5 Graph 4: ShoppingSearchGraph (쇼핑 검색)

```mermaid
flowchart TD
    START([쇼핑 검색 쿼리]) --> PARSE
    
    subgraph Shopping["쇼핑 추천"]
        PARSE["Step 1: 쿼리 분석 LLM"]
        SEARCH["Step 2: 상품 검색 커머스 VectorDB"]
        COMBINE["Step 3: 코디 조합 내 옷 + 상품 매칭"]
        VTON["Step 4: 가상 착용 VTON API"]
    end
    
    PARSE --> SEARCH --> COMBINE --> VTON
    VTON --> END(["코디 + 구매 링크"])
```

---

### 6.6 ⚠️ Edge Case: 착용샷(worn)의 다중 아이템 처리

착용샷(worn)은 하나의 이미지 안에 **여러 개의 아이템(상의, 하의, 아우터 등)**이 포함되어 있습니다. 이를 개별 상품으로 등록하기 위해 다음 전략을 사용합니다.

#### 전략: YOLOv8-seg 기반 개별 추출

1.  **Detection & Masking**: YOLOv8-seg로 이미지 내 모든 패션 아이템을 감지하고 마스크를 생성합니다.
2.  **Item Separation**: 각 마스크 영역을 크롭(Crop)하여 독립적인 이미지로 분리합니다.
3.  **Multi-Registration**: 분리된 각 이미지를 개별 `cloth_id`로 시스템에 등록합니다.

> 💡 **User Flow**: 사용자가 착용샷 1장을 올리면, 시스템이 자동으로 2~3개의 옷을 감지하고 "이 아이템들을 모두 등록하시겠습니까?"라고 확인한 뒤 일괄 등록합니다.

---

## 7. 문서 최종 업데이트

> 📅 **최종 업데이트**: 2026-01-15
>
> - **V1 파이프라인 확정**: YOLOv8(Detection) + GrabCut(Refinement)
> - **V2 계획 수정**: 포즈 추정 단계 삭제, 정면화(SD 1.5) 도입 예정
> - **엣지 케이스 정리**: 착용샷 멀티 아이템 분리 로직 단순화

## 8. 파이프라인 설계 상세 검토 (과제 제출용)

이 섹션은 "멀티스텝 AI 파이프라인 구현 검토" 과제 요구사항에 맞춘 설계 논리 및 상세 분석입니다.

### 8.1 Why Multi-step? (파이프라인 당위성)

| 결정 사항 | 단일 모델 방식 | **멀티스텝 방식 (채택)** | 도입 이유 (Rationale) |
| :--- | :--- | :--- | :--- |
| **분리 vs 정제** | Segmentation 모델 하나로 끝내기 | **Step 1(YOLO) → Step 2(GrabCut)** | • **Coarse-to-Fine 전략**: 딥러닝(YOLO)은 객체의 "의미(Semantics)"를 잘 찾고, CV 알고리즘(GrabCut)은 픽셀 단위의 "경계(Edge)"를 잘 따는 장점을 결합하여 **정확도와 속도(CPU)를 동시에 확보**. |
| **비동기 처리** | 이미지 등록 시 캡션까지 완료 후 응답 | **Step 3(BLIP-2) 분리 (Async)** | • **UX 최적화**: 캡션 생성(Text Generation)은 Auto-regressive하여 느림(0.6s+). 이를 비동기 큐로 분리하여 사용자 대기 시간을 **등록 즉시(0.2s)**로 단축. |
| **V2 생성** | - | **Step 4(SD 1.5) 생성 파이프라인** | • **품질 표준화**: 사용자마다 제각각인 사진(조명, 각도)을 '생성형 모델'을 거쳐 쇼핑몰 표준 포맷(Flat-lay)으로 변환함으로써 검색/추천 품질을 보장. |

### 8.2 모듈 간 데이터 인터페이스 (Interfaces)

각 단계(Step) 사이에서 주고받는 데이터의 명세를 정의하여 모듈 독립성을 보장합니다.

**1. [Detection] YOLOv8 → [Refinement] GrabCut**
```json
// Input (from YOLO)
{
  "source_image": "numpy_array (H, W, 3)",
  "detection_result": {
    "bbox": [x1, y1, x2, y2],        // GrabCut의 초기 사각형(Rect)로 사용
    "mask_contours": [[x, y], ...],  // (Optional) 초기 마스크 힌트로 사용
    "class_id": "upper_body",        // 카테고리 정보
    "confidence": 0.95
  }
}
```

**2. [Refinement] GrabCut → [Feature] CLIP/BLIP-2**
```json
// Output (to Feature Extraction)
{
  "refined_image": "png_binary (RGBA)", // 배경이 투명(Transparent) 처리된 이미지
  "metadata": {
    "specs": "256x256, padding=10px",   // 모델 입력 규격에 맞춘 전처리 정보
    "original_size": [1080, 1920]
  }
}
```

### 8.3 병목 구간 및 해결 전략 (Bottleneck Analysis)

| 단계 | 모델 | Latency | 원인 분석 | 해결 전략 (Architecture) |
| :--- | :--- | :---: | :--- | :--- |
| **V1 Bottleneck** | **BLIP-2** (Captioning) | ~600ms | • **LLM 연산**: 텍스트 토큰을 하나씩 생성하는 과정에서 GPU 연산량 과다 소요. | ✅ **비동기 큐(Celery/Redis)** 도입.<br>• 사용자에게는 `ACK`만 먼저 보내고 백그라운드 처리. |
| **V2 Bottleneck** | **SD 1.5** (Frontalization) | ~3.0s | • **Diffusion Denoising**: 고해상도 이미지를 생성하기 위해 20~30회의 Denoising Step 필요. | ✅ **Serverless GPU (Auto-scaling)**.<br>• 트래픽 폭증 시 GPU 인스턴스를 자동으로 늘려 처리량(Throughput) 방어. |

---

### 8.4 추출 대상 속성 정의 (Feature Extraction Attributes)

파이프라인 Step 3에서 추출할 **주요 속성**은 다음과 같습니다:

| 속성 | 설명 | 예시 값 |
|:---:|------|---------|
| **Category** | 의류 대분류 | `t-shirt`, `pants`, `coat` |
| **Color** | 주요 색상 | `black`, `navy`, `beige` |
| **Material** | 소재 | `cotton`, `denim`, `wool` |
| **Style Tag** | 스타일 키워드 | `casual`, `formal`, `sporty` |

> 📌 **세부 값 리스트**는 따로 작성 예정

---

### 8.5 예외 처리 정책 (Error Handling Policy)

| 단계 | 예외 상황 | 처리 정책 |
|:---:|----------|----------|
| **Step 1 (YOLO)** | 의류 감지 실패 (Confidence < 0.5) | ❌ **에러 반환** (`NO_ITEM_DETECTED`) |
| **Step 2 (GrabCut)** | 배경 제거 후 유효 영역 < 10% | ⚠️ **경고 + YOLO 마스크 사용** |
| **Step 3 (CLIP/BLIP)** | 분류 신뢰도 < 0.3 | ⚠️ **"Unknown" 태그 부여** |

> 💡 **설계 원칙**: 탐지 실패는 치명적(에러 리턴), 정제/분류 실패는 품질 저하(경고 후 진행)

## 2. 코디 추천 파이프라인

### 2.1 V3 최종 구조 (LangGraph 기반)

### 전체 아키텍처

```mermaid
flowchart TD
    START((시작)) --> LOAD[데이터 준비]
    
    subgraph DataPrep[Data Preparation - 병렬]
        LOAD --> L1[옷장 메타 로드]
        L1 --> CACHE[(Context Cache)]
    end
    
    CACHE --> INPUT[사용자 쿼리]
    
    subgraph Orchestrator[Orchestrator Agent]
        INPUT --> INTENT[의도 분석]
        INTENT --> NEED_INFO{정보 충분?}
        NEED_INFO -->|부족| TOOLS[외부 도구 호출]
        TOOLS --> T1[캘린더 조회]
        TOOLS --> T2[날씨 API]
        T1 --> INTENT
        T2 --> INTENT
        NEED_INFO -->|여전히 부족| ASK[사용자에게 질문]
        ASK --> INPUT
        NEED_INFO -->|충분| ROUTE[Agent 라우팅]
    end
    
    subgraph Parse[Phase 1: 의도 파싱 - 병렬]
        ROUTE --> P1[TPO Parser]
        ROUTE --> P2[Constraint Parser]
        P1 --> MERGE1[파싱 결과 병합]
        P2 --> MERGE1
    end
    
    MERGE1 --> CACHE_CHK{캐시 히트?}
    CACHE_CHK -->|Hit| CACHED[캐시 결과]
    CACHE_CHK -->|Miss| CLOSET_AGENT
    
    subgraph ClosetAgent[Closet Agent - 병렬 검색]
        CLOSET_AGENT[검색 시작] --> S1[상의 검색]
        CLOSET_AGENT --> S2[하의 검색]
        CLOSET_AGENT --> S3[신발 검색]
        CLOSET_AGENT --> S4[아우터 검색]
        S1 --> MERGE2[검색 결과 병합]
        S2 --> MERGE2
        S3 --> MERGE2
        S4 --> MERGE2
    end
    
    MERGE2 --> ENOUGH{결과 충분?}
    ENOUGH -->|필수 부족| ERR[아이템 부족 에러]
    ENOUGH -->|선택만 부족| FALLBACK[fallback_notice 설정]
    FALLBACK --> STYLING_AGENT
    ENOUGH -->|충분| STYLING_AGENT
    
    subgraph StylingAgent[Styling Agent]
        subgraph Evaluate[평가 - 병렬 Map]
            STYLING_AGENT --> COMBO[조합 생성]
            COMBO --> E1[Color Scorer]
            COMBO --> E2[Style Scorer]
            COMBO --> E3[TPO Scorer]
            COMBO --> E4[Season Scorer]
            E1 --> REDUCE[점수 종합 - Reduce]
            E2 --> REDUCE
            E3 --> REDUCE
            E4 --> REDUCE
        end
        
        REDUCE --> TOP3[Top 3 선정]
        
        subgraph QA[품질 검증 - 순환]
            TOP3 --> EDITOR[Editor Agent]
            EDITOR --> CRITIC{Critic Agent}
            CRITIC -->|부적합| RETRY{재시도?}
            RETRY -->|Yes| EDITOR
            RETRY -->|No| FORCE[강제 출력]
        end
    end
    
    CRITIC -->|승인| SYNTH
    FORCE --> SYNTH
    CACHED --> SYNTH
    
    subgraph Synthesis[Phase 5: 이미지 합성 - 병렬]
        SYNTH --> IMG1[코디1 합성]
        SYNTH --> IMG2[코디2 합성]
        SYNTH --> IMG3[코디3 합성]
        IMG1 --> FINAL[결과 병합]
        IMG2 --> FINAL
        IMG3 --> FINAL
    end
    
    FINAL --> SESSION{멀티턴?}
    SESSION -->|Yes| SAVE[세션 저장]
    SESSION -->|No| END1
    SAVE --> END1((종료))
    ERR --> END2((종료))
```

### Agent 역할 정의

| Agent | 역할 | 주요 기능 |
| --- | --- | --- |
| **Orchestrator** | 전체 흐름 제어 | 의도 파악, 외부 도구 호출, 질문 생성, Agent 라우팅 |
| **Closet Agent** | 옷장 검색 | 카테고리별 벡터 검색, 필터링, 후보 반환 |
| **Styling Agent** | 조합 평가 | 점수 기반 평가, VLM 시각 평가(검토), 품질 검증 |

### 멀티턴 대화 흐름

```mermaid
flowchart TD
    START((Start)) --> A{session_id 존재?}

    A -->|No| B[새 세션 생성]
    A -->|Yes| C[세션 상태 로드]

    B --> D[의도 파싱]
    C --> E{대화 유형 분석}

    E -->|새 요청| D
    E -->|수정 요청| F[이전 추천 로드]
    E -->|재요청| G[히스토리에서 복원]

    F --> H[부분 수정 처리]
    H --> I[수정된 조합 생성]

    G --> J[이전 결과 반환]

    D --> K[전체 파이프라인 실행]

    I --> L[응답 생성]
    J --> L
    K --> L

    L --> M[세션 상태 업데이트]
    M --> N[히스토리 저장]
    N --> END((End))

```

**멀티턴 시나리오 예시**:

```
[Turn 1]
User: "내일 뭐 입지?"
Orchestrator:
  → 캘린더 확인 → "내일 오후 면접"
  → 날씨 확인 → "맑음, 5°C"
  → 질문: "면접이시네요. 비즈니스 캐주얼과 포멀 중 어떤 느낌을 원하세요?"

[Turn 2]
User: "비즈니스 캐주얼로"
→ 코디 3개 제안
→ State: confirmed_items = {}, outfits = [코디1, 코디2, 코디3]

[Turn 3]
User: "두 번째 거 괜찮은데, 바지만 더 캐주얼하게"
→ 부분 수정: 상의/신발 확정, 하의만 재검색
→ State: confirmed_items = {상의: X, 신발: Y}, pending = ["하의 캐주얼"]

[Turn 4]
User: "이거로 할게. 이 바지랑 어울리는 신발 쇼핑몰에서 찾아줘"
→ 전체 확정 후 Shopping Agent 호출

```

### LangGraph State 스키마

```python
class AgentState(TypedDict):
    # 세션 정보
    user_id: str
    session_id: str
    conversation_history: list[Message]

    # 현재 요청
    current_query: str
    parsed_intent: Optional[ParsedIntent]

    # 컨텍스트 (외부 도구)
    calendar_events: Optional[list[Event]]
    weather_info: Optional[WeatherInfo]

    # 검색 결과
    wardrobe_candidates: dict[str, list[ClothingItem]]

    # 조합 결과
    outfit_combinations: list[OutfitCombination]
    styling_scores: list[StylingScore]

    # 개인화
    user_preferences: UserPreferences

    # 멀티턴 상태
    confirmed_items: dict[str, str]  # 카테고리 → 확정 아이템
    pending_modifications: list[str]

    # 메타
    retry_count: int
    error_message: Optional[str]

```

---

### 2.2 V1 → V2 → V3 진화 과정

### V1: 기본 파이프라인 (LangChain / Python)

```mermaid
flowchart TD
    START((Start)) --> A[의도 파싱]
    A --> B[후보 검색]
    B --> C[조합 생성]
    C --> D[이미지 합성]
    D --> E[응답 생성]
    E --> END((End))

```

**V1 특징**:

- 5단계 **순차** 구조
- 단일턴, 동기 처리
- 에러 시 즉시 실패 응답
- LLM이 직접 조합 선택

**V1 State**:

```python
class OutfitState(TypedDict):
    user_id: str
    raw_query: str
    parsed_intent: ParsedIntent
    candidates: dict[str, list[ClothingItem]]
    outfits: list[OutfitCombination]
    image_urls: list[str]
    error_message: Optional[str]

```

### V3 추가 사항 (V1 대비)

| 기능 | V1 | V3 |
| --- | --- | --- |
| 프레임워크 | LangChain | **LangGraph** |
| 대화 | 단일턴 | **멀티턴** |
| 외부 도구 | - | **캘린더, 날씨** |
| 질문 생성 | - | **Clarification** |
| 병렬 처리 | - | **카테고리별 검색, 이미지 합성** |
| 평가 방식 | LLM 직접 | **점수 기반 + Critic** |
| 개인화 | - | **선호 학습** |

---

## 3. 쇼핑 검색 파이프라인

### 3.1 V3 최종 구조

```mermaid
flowchart TD
    START((Start)) --> ORCH[Orchestrator]

    subgraph Orchestrator[Orchestrator Agent]
        ORCH --> INTENT[의도 분석]
        INTENT --> TYPE{검색 유형?}
        TYPE -->|시각적 유사| VISUAL[이미지 임베딩 검색]
        TYPE -->|스타일 컨셉| SEMANTIC[텍스트 임베딩 검색]
 
    end

    subgraph ShoppingAgent[Shopping Agent]
        VISUAL --> CLIP[CLIP 이미지 검색]
        SEMANTIC --> SBERT[Sentence-BERT 검색]

        CLIP --> FILTER[가격/브랜드 필터]
        SBERT --> FILTER

    end

    FILTER --> ENOUGH{결과 충분?}
    ENOUGH -->|부족| EXTERNAL{외부 API?}
    EXTERNAL -->|활성화| API[외부 API 검색]
    API --> REALTIME[실시간 임베딩]
    REALTIME --> MERGE[결과 병합]
    EXTERNAL -->|비활성화| MSG[부족 메시지]
    ENOUGH -->|충분| STYLING
    MERGE --> STYLING
    MSG --> STYLING

    subgraph StylingAgent[Styling Agent]
        STYLING --> COMBO[조합 생성]
        COMBO --> EVAL[조합 평가]
        EVAL --> TOP3[Top 3 선정]
    end

    TOP3 --> SYNTH{이미지 합성?}
    SYNTH -->|V3 활성화| IMG[이미지 합성]
    SYNTH -->|비활성화| RESP[응답 생성]
    IMG --> RESP

    RESP --> END((End))

```

---

### 3.2 V2 → V3 진화 과정

### V2: 쇼핑 검색 도입

```mermaid
flowchart TD
    START((Start)) --> A[의도 파싱 + 필터 추출]

    A --> B{검색 유형?}
    B -->|스타일| D[텍스트 임베딩 검색]

    D --> E[가격/브랜드 필터]

    E --> F{결과 충분?}
    F -->|부족| G[부족 메시지]
    F -->|충분| H[조합 생성]
    G --> H

    H --> I[응답 생성]
    I --> END((End))

```

**V2 특징**:

- 이미지 합성 **미포함**

### V3 추가 사항 (V2 대비)

| 기능 | V2 | V3 |
| --- | --- | --- |
| 검색 분기 | if문 | **LangGraph 조건부 엣지** |
| 외부 API | - | **fallback 검색** |
| 이미지 합성 | 미포함 | **검토** |
| 옷장 연계 | - | **"내 옷장과 어울려?" 기능** |

---

## 4. 임베딩 파이프라인

### 4.1 코디 추천 vs 쇼핑 검색 임베딩 차이

| 파이프라인 | 버전 | 임베딩 방식 | 이유 |
| --- | --- | --- | --- |
| **코디 추천** | V1~V3 | 텍스트 임베딩만 | TPO 의미 검색이 핵심 |
| **쇼핑 검색** | V2~ | 하이브리드 (텍스트 + 이미지) | "비슷한 옷" + "스타일 컨셉" 둘 다 지원 |

### 4.2 텍스트 임베딩 (코디 추천용)

```mermaid
flowchart LR
    A[이미지] --> B[VLM 캡셔닝]
    B --> C[캡션]
    B --> D
    D[메타데이터] --> E[속성]
    C --> F[결합]
    E --> F
    F --> G[Sentence-BERT]
    G --> H[768차원 벡터]
    H --> I[(Qdrant closet)]

```

**선택 이유**:

| 기준 | CLIP | 텍스트 임베딩 (선택) |
| --- | --- | --- |
| TPO/스타일 이해 | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| 한국어 지원 | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| "면접용" 검색 | 약함 | **강함** |

### 4.3 하이브리드 임베딩 (쇼핑 검색용)

```mermaid
flowchart LR
    subgraph 텍스트 경로
        A1[캡션 + 메타데이터] --> B1[Sentence-BERT]
        B1 --> C1[768차원]
    end

    subgraph 이미지 경로
        A2[상품 이미지] --> B2[FashionCLIP]
        B2 --> C2[512차원]
    end

    C1 --> D[(Qdrant products)]
    C2 --> D

```

**Named Vectors로 저장**:

- `"text"` → 스타일/TPO 검색용
- `"image"` → 시각적 유사도 검색용

---

## 5. 조합 평가 기준

### 5.1 V1 평가 (규칙 기반)

```python
def evaluate_outfit_v1(outfit: OutfitCombination, intent: ParsedIntent) -> float:
    score = 1.0

    # 색상 조화 (3색 초과 시 감점)
    colors = get_unique_colors(outfit)
    if len(colors) > 3:
        score -= 0.2

    # TPO 일관성 (캐주얼 + 포멀 혼합 시 감점)
    styles = get_styles(outfit)
    if has_style_conflict(styles):
        score -= 0.3

    # 계절 적합성
    if has_season_mismatch(outfit, intent.season):
        score -= 0.2

    return max(0, score)

```

| 기준 | 설명 | 검증 방법 |
| --- | --- | --- |
| 색상 조화 | 3색 이내 (무채색 제외) | 메타데이터 색상 카운트 |
| TPO 일관성 | 캐주얼/포멀 혼합 지양 | 스타일 태그 일치율 |
| 계절 적합성 | 계절 부적합 소재 감점 | 소재-계절 매핑 |

### 5.2 V3 평가 (점수 기반 + Critic)

```mermaid
flowchart LR
    A[조합 후보] --> B[Color Scorer]
    A --> C[Style Scorer]
    A --> D[TPO Scorer]
    A --> E[Season Scorer]
    B --> F[점수 종합]
    C --> F
    D --> F
    E --> F
    F --> G[Top 3]
    G --> H{Critic Agent}
    H -->|승인| I[최종 선정]
    H -->|부적합| J[재생성]
    J --> A

```

### 5.3 평가 기준의 한계

| 한계 | 설명 | 대응 방안 |
| --- | --- | --- |
| 주관성 | "좋은 코디"는 개인/트렌드에 따라 다름 | 피드백 수집 → 데이터 기반 개선 |
| 규칙 한계 | 규칙은 맞지만 촌스러운 케이스 | V3에서 VLM 시각 평가 검토 |
| 트렌드 변화 | 패션 유행은 계속 변함 | 주기적 규칙/프롬프트 업데이트 |

---

## 6. 각 단계 상세 설계

### 6.1 의도 파싱 (Stage 1)

### Function Calling 스키마

```python
{
    "name": "parse_intent",
    "parameters": {
        "type": "object",
        "properties": {
            "occasion": {"type": "string"},
            "style": {"type": "string"},
            "constraints": {"type": "array", "items": {"type": "string"}},
            "season": {"type": "string", "enum": ["봄", "여름", "가을", "겨울", null]},
            "optional_categories": {"type": "array", "items": {"type": "string"}},
            # 쇼핑 검색 전용
            "price_max": {"type": "integer"},
            "price_min": {"type": "integer"},
            "brand": {"type": "string"}
        },
        "required": ["occasion", "style"]
    }
}

```

### 카테고리 결정 방식

| 버전 | 방식 |
| --- | --- |
| V1 | required 고정 [상의, 하의] + optional만 LLM 결정 |
| V2 | 로깅하면서 문제 케이스 수집 |
| V3 | 문제 케이스 기반 예시 보강 |

### 6.2 후보 검색 (Stage 2)

### 코디 추천 vs 쇼핑 검색 차이

| 구분 | 코디 추천 | 쇼핑 검색 |
| --- | --- | --- |
| 컬렉션 | closet | products |
| user_id 필터 | ✓ 필수 | ✗ 없음 |
| 가격 필터 | ✗ | ✓ |
| 브랜드 필터 | ✗ | ✓ |
| 임베딩 | 텍스트만 | 하이브리드 |

### 6.3 조합 생성 (Stage 3)

### 조합 방식 선택 근거

| 방식 | 설명 | 채택 |
| --- | --- | --- |
| 코드가 조합 → LLM 평가 | 125개 조합 후 LLM 선택 | ✗ 토큰 비효율 |
| **LLM이 직접 선택** | 후보만 주고 LLM이 조합 | **V1 채택** |
| 점수 기반 → LLM 평가 | 벡터 점수로 조합 → LLM 평가 | V3 검토 |

### 6.4 이미지 합성 (Stage 4)

### 에러 처리

| 상황 | 처리 |
| --- | --- |
| 합성 타임아웃 | 해당 outfit의 image_url = null |
| 합성 서비스 다운 | 전체 image_url null, 텍스트만 응답 |

### 6.5 응답 생성 (Stage 5)

### 코디 추천 응답

```python
{
    "query_summary": "면접에 어울리는 비즈니스 캐주얼 코디입니다",
    "outfits": [
        {
            "outfit_id": "outfit_001",
            "description": "...",
            "fallback_notice": null,
            "items": [...],
            "image_url": "..."
        }
    ],
    "session_id": "..."  # V3 멀티턴용
}

```

### 쇼핑 검색 응답

```python
{
    "query_summary": "Y2K 스타일 코디입니다",
    "outfits": [
        {
            "outfit_id": "outfit_001",
            "items": [
                {
                    "item_id": "...",
                    "name": "...",
                    "price": 29000,
                    "brand": "...",
                    "purchase_url": "..."
                }
            ],
            "total_price": 87000
        }
    ]
}

```

---

## 7. 프레임워크 전략

### 7.1 버전별 선택

| 버전 | 프레임워크 | 선택 이유 |
| --- | --- | --- |
| V1~V2 | LangChain / 순수 Python | 선형 파이프라인, 단일턴으로 충분 |
| V3 | **LangGraph** | 멀티턴, 상태 관리, 조건 분기 필요 |

---

## 8. LangGraph 노드 구조 (V3)

```mermaid
flowchart LR
    subgraph Nodes[노드]
        N1[parse_intent]
        N2[call_tools]
        N3[ask_clarification]
        N4[search_candidates]
        N5[generate_outfit]
        N6[evaluate_outfit]
        N7[synthesize_image]
        N8[build_response]
        N9[handle_error]
        N10[load_session]
        N11[save_session]
    end

    subgraph Edges[조건부 엣지]
        E1{info_sufficient}
        E2{parsing_success}
        E3{candidates_sufficient}
        E4{outfit_valid}
        E5{is_multiturn}
    end

    N1 --> E1
    E1 -->|부족 + 도구로 해결| N2
    E1 -->|부족 + 질문 필요| N3
    E1 -->|충분| E2

    N2 --> N1
    N3 --> END1((사용자 응답 대기))

    E2 -->|성공| N4
    E2 -->|실패| N9

    N4 --> E3
    E3 -->|충분| N5
    E3 -->|부족| N9

    N5 --> N6
    N6 --> E4
    E4 -->|유효| N7
    E4 -->|무효 + 재시도| N5
    E4 -->|무효 + 포기| N9

    N7 --> N8
    N8 --> E5
    E5 -->|멀티턴| N11
    E5 -->|단일턴| END2((End))
    N11 --> END2

```

---

## 8. 멀티스텝 구조의 이점

### 8.1 서비스 요구사항과의 관련성

| 요구사항 | 멀티스텝으로 해결하는 방법 |
| --- | --- |
| 자연어 코디 요청 | 1단계에서 LLM이 의도 파싱 |
| TPO 기반 추천 | 2단계에서 상황에 맞는 아이템 검색 |
| 코디 조합 품질 | 3단계에서 LLM이 조화 고려하여 선택 |
| 시각적 프리뷰 | 4단계에서 이미지 합성 |

### 8.2 단일 LLM 호출 대비 장점

| 기준 | 단일 호출 | 멀티스텝 |
| --- | --- | --- |
| 토큰 효율 | 모든 정보 한번에 전달 | 필요한 정보만 단계별 전달 |
| 디버깅 | 어디서 실패했는지 불명확 | 단계별 추적 가능 |
| 확장성 | 수정 시 전체 프롬프트 변경 | 단계별 독립 수정 |
| 정확도 | 한번에 너무 많은 판단 | 역할 분리로 각 단계 집중 |

### 8.3 단계별 교체 용이성

```python
# 공통 인터페이스
class OutfitGenerator(ABC):
    @abstractmethod
    def generate(
        self,
        intent: ParsedIntent,
        candidates: dict[str, list[Item]]
    ) -> list[OutfitCombination]:
        pass

# V1: LLM 직접 선택
class LLMOutfitGenerator(OutfitGenerator):
    def generate(self, intent, candidates):
        prompt = build_prompt(intent, candidates)
        return llm.call(prompt)

# V2: 점수 기반 (필요시 전환)
class ScoreBasedOutfitGenerator(OutfitGenerator):
    def generate(self, intent, candidates):
        combinations = self.create_combinations(candidates)
        ranked = self.rank_by_score(combinations)
        return llm.evaluate(ranked)

```

---