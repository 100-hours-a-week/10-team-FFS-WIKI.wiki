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
| **Segmentation** | **YOLOv8 + GrabCut** | **YOLOv8 + GrabCut** | YOLOv8 + GrabCut |
| **정면화 모델** | - | **SD 1.5 + ControlNet** | SD 1.5 + ControlNet |
| **P1: 옷 등록** | 정면 플랫레이만 | 착용샷 정면화 추가 | V2와 동일 |
| **P2: 코디 추천** | **내 옷장 기반** (gpt-4o-mini) | **+ 커머스 검색** (Shopping) | V2 동일 |
| **P5: 가상 착용** | **Nano Banana** | **VTON Preview (08-04)** | **VTON Preview (08-04)** |

> 💡 **V3 = V2 모델 스택 유지**: 예산 제약으로 SDXL/OpenPose 도입 보류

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

### 3.2 [PLANNED] V2 파이프라인: Generative Frontalization

**"다양한 형태의 옷을 쇼핑몰 정면 사진처럼 표준화"**

```
┌─────────────────────────────────────────────────────────────────┐
│                    V2 파이프라인 (예정)                          │
├─────────────────────────────────────────────────────────────────┤
│   [다양한 이미지: 착용샷, 측면, 멀티아이템]                       │
│          │                                                      │
│          ▼                                                      │
│   ┌─────────────────────────────────────────────────┐           │
│   │ Step 1: Segmentation & Check (YOLOv8-seg)       │           │
│   │   • 착용샷/다중 아이템 판별                     │           │
│   └─────────────────────────────────────────────────┘           │
│          │                                                      │
│          ▼                                                      │
│   ┌─────────────────────────────────────────────────┐           │
│   │ Step 2: Generative Frontalization               │           │
│   │   • SD 1.5 + ControlNet                         │           │
│   │   • 비정면 의류를 정면 플랫레이로 변환           │           │
│   └─────────────────────────────────────────────────┘           │
│          │                                                      │
│          ▼                                                      │
│   [V1 파이프라인 연결] (Refinement -> Feature Extraction)        │
└─────────────────────────────────────────────────────────────────┘
```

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
        V["ValidationGraph<br/>(동기)"]
        A["AnalysisGraph<br/>(비동기)"]
        V --> A
    end
    
    subgraph P2["파이프라인 2: 코디 추천"]
        O["OutfitRecommendGraph"]
    end
    
    subgraph P3["파이프라인 3: 크롤링"]
        C["CrawlerGraph<br/>(배치)"]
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
    START([이미지 업로드<br/>최대 10장]) --> META
    
    subgraph Validation["어뷰징 체크 (동기, ~1-2초)"]
        META["Step 1: 메타데이터 체크<br/>포맷/용량/해상도"]
        DUP["Step 2: 중복 체크<br/>L1: pHash + L2: CLIP"]
        YOLO["Step 3: 도메인 체크<br/>YOLO (패션 아이템?)"]
        NSFW["Step 4: NSFW 체크<br/>Falcons.ai"]
        QUALITY["Step 5: 품질 체크<br/>해상도/블러"]
    end
    
    META --> DUP --> YOLO --> NSFW --> QUALITY
    
    QUALITY --> RESULT{"결과 취합"}
    RESULT -->|PASS| PASS["✅ 분석 대기열 등록"]
    RESULT -->|FAIL| FAIL["❌ 에러 코드 반환"]
    
    PASS --> RESPONSE["200 OK<br/>validation_results 반환"]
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
        CLASSIFY["Step 1: 유형 분류<br/>CLIP zero-shot"]
        
        CLASSIFY --> BRANCH{"이미지 유형?"}
        
        BRANCH -->|flat_front| SEG
        BRANCH -->|worn| WORN_SEG["세그멘테이션으로<br/>개별 아이템 추출"]
        BRANCH -->|multi_flat| SEPARATE["Step 3: 아이템 분리<br/>YOLOv8"]
        BRANCH -->|flat_side/hanger| FRONT["Step 4: 정면화<br/>SD+ControlNet"]
        

        WORN_SEG --> FRONT
        SEPARATE --> SEG
        FRONT --> SEG
        
        SEG["Step 5: 세그멘테이션<br/>YOLOv8-seg"]
        REMBG["Step 6: 배경 제거<br/>GrabCut"]
        ATTR["Step 7: 속성 분류<br/>Fashion-CLIP"]
        CAPTION["Step 8: 캡션/임베딩<br/>BLIP-2"]
    end
    
    SEG --> REMBG --> ATTR --> CAPTION
    CAPTION --> SAVE["S3 저장 + VectorDB"]
    SAVE --> END([COMPLETED])
```

---

### 6.4 Graph 3: OutfitRecommendGraph (코디 추천)

```mermaid
flowchart TD
    START([자연어 입력<br/>"면접용 깔끔한 코디"]) --> PARSE
    
    subgraph Recommend["코디 추천"]
        PARSE["Step 1: 쿼리 분석<br/>LLM (GPT-4o-mini)"]
        FILTER["Step 2: Pre-filtering<br/>RDB에서 후보 조회"]
        SEARCH["Step 3: 벡터 검색<br/>VectorDB 유사도"]
        COMBINE["Step 4: 코디 조합<br/>LLM 기반 매칭"]
        VTON["Step 5: 가상 착용<br/>VTON API"]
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
        PARSE["Step 1: 쿼리 분석<br/>LLM"]
        SEARCH["Step 2: 상품 검색<br/>커머스 VectorDB"]
        COMBINE["Step 3: 코디 조합<br/>내 옷 + 상품 매칭"]
        VTON["Step 4: 가상 착용<br/>VTON API"]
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