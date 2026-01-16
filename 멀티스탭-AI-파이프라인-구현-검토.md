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

## 2. 파이프라인 아키텍처

### 2.1 코디 추천 파이프라인 (V1)

```mermaid
flowchart TD
    START((Start)) --> A[의도 파싱]
    
    A --> B{파싱 성공?}
    B -->|실패| C[재질문 요청]
    C --> D{재시도 횟수?}
    D -->|3회 미만| A
    D -->|3회 이상| ERR1[에러 응답]
    
    B -->|성공| E[후보 검색]
    E --> F{결과 충분?}
    
    F -->|부족| G{필수 카테고리?}
    G -->|필수 부족| ERR2[아이템 부족 에러]
    G -->|선택만 부족| H[fallback_notice 설정]
    H --> I[조합 생성]
    
    F -->|충분| I
    
    I --> J{유효한 조합?}
    J -->|실패| K{재시도?}
    K -->|가능| I
    K -->|불가| ERR3[조합 실패 에러]
    
    J -->|성공| L[이미지 합성 요청]
    L --> M{합성 성공?}
    
    M -->|실패| N[image_url = null]
    M -->|성공| O[image_url 설정]
    
    N --> P[응답 생성]
    O --> P
    
    P --> Q{멀티턴?}
    Q -->|Yes| R[세션 상태 저장]
    Q -->|No| END1
    R --> END1((End))
    
    ERR1 --> END2((End))
    ERR2 --> END2
    ERR3 --> END2
```

**입력 예시**: "면접 비즈니스 캐주얼 추천해줘"

**ParsedIntent 출력**:
- occasion: 면접
- style: 비즈니스 캐주얼
- optional_categories: [신발, 아우터]

### 2.2 쇼핑 검색 파이프라인 (V2)

```mermaid
flowchart TD
    START((Start)) --> A[의도 파싱 + 필터 추출]
    
    A --> B{파싱 성공?}
    B -->|실패| C[재질문 요청]
    C --> D{재시도?}
    D -->|가능| A
    D -->|불가| ERR1[에러 응답]
    
    B -->|성공| E[쇼핑 DB 검색]
    E --> F{결과 충분?}
    
    F -->|부족| G{외부 API fallback?}
    G -->|V3 활성화| H[외부 API 검색]
    H --> I[실시간 임베딩]
    I --> J[결과 병합]
    G -->|비활성화| K[부족 메시지]
    
    F -->|충분| L[조합 생성]
    J --> L
    K --> L
    
    L --> M{유효한 조합?}
    M -->|실패| N{재시도?}
    N -->|가능| L
    N -->|불가| ERR2[조합 실패 에러]
    
    M -->|성공| O{이미지 합성 V3?}
    O -->|Yes| P[이미지 합성]
    O -->|No| Q[이미지 없이 진행]
    
    P --> R{합성 성공?}
    R -->|성공| S[image_url 설정]
    R -->|실패| Q
    
    S --> T[응답 생성]
    Q --> T
    
    T --> END1((End))
    ERR1 --> END2((End))
    ERR2 --> END2
```

**입력 예시**: "3만원 이하 Y2K 크롭탑 코디"

**ParsedIntent 출력**:
- style: Y2K
- price_max: 30000
- required_categories: [상의, 하의]

### 2.3 임베딩 파이프라인

```mermaid
flowchart LR
    subgraph 이미지 파이프라인 일부[이미지 파이프라인 일부]
        A[이미지 업로드] --> B[BLIP-2 캡셔닝]
        B --> C[메타데이터 추출]
    end

    subgraph 임베딩 부분[임베딩 부분]
        D[캡셔닝] --> E[텍스트 임베딩]
        E --> F[Qdrant 저장]
    end

    C --> D
```

---

## 3. 각 단계 상세 설계

### 3.1 의도 파싱 (Stage 1)

#### 역할
사용자의 자연어 요청에서 코디 추천에 필요한 정보를 구조화하여 추출한다.

#### Function Calling 스키마

```python
{
    "name": "parse_intent",
    "description": "사용자 요청에서 코디 추천 의도를 추출",
    "parameters": {
        "type": "object",
        "properties": {
            "occasion": {
                "type": "string",
                "description": "상황 (면접, 데이트, 출근, 여행 등)"
            },
            "style": {
                "type": "string",
                "description": "스타일 (비즈니스 캐주얼, 포멀, 스트릿 등)"
            },
            "constraints": {
                "type": "array",
                "items": {"type": "string"},
                "description": "제약조건 (날씨, 특정 아이템 포함/제외 등)"
            },
            "season": {
                "type": "string",
                "enum": ["봄", "여름", "가을", "겨울", null],
                "description": "계절 (추론 가능하면)"
            },
            "optional_categories": {
                "type": "array",
                "items": {"type": "string"},
                "description": "상황에 맞는 선택 카테고리"
            },
            # 쇼핑 검색 전용
            "price_max": {
                "type": "integer",
                "description": "최대 가격 (원)"
            },
            "price_min": {
                "type": "integer",
                "description": "최소 가격 (원)"
            },
            "brand": {
                "type": "string",
                "description": "브랜드명"
            }
        },
        "required": ["occasion", "style"]
    }
}
```

#### 프롬프트

```
당신은 패션 코디 추천 서비스의 의도 파싱 모듈입니다.
사용자의 자연어 요청에서 코디 추천에 필요한 정보를 추출하세요.

## 추출 항목

1. occasion (필수): 어떤 상황/목적인지
   - 예: 면접, 데이트, 출근, 결혼식 하객, 친구 만남, 여행 등

2. style (필수): 원하는 스타일
   - 예: 비즈니스 캐주얼, 포멀, 캐주얼, 스트릿, 미니멀 등
   - 명시되지 않으면 occasion에서 추론

3. constraints (선택): 추가 제약조건
   - 예: "비 오는 날", "편한 신발", "검정색 위주", "치마 제외"

4. season (선택): 계절
   - 명시되거나 추론 가능하면 포함

5. optional_categories (선택): 상황에 맞는 추가 카테고리
   - 기본 [상의, 하의]는 필수, 이 외에 필요한 것 추가
   - 예: 추우면 아우터, 격식 있으면 신발/액세서리

## 규칙

- occasion과 style은 반드시 추출
- style이 명시되지 않으면 occasion 기반으로 적절히 추론
- 정보가 너무 부족하면 occasion: "일상", style: "캐주얼"로 기본값 사용
- 사용자 표현 그대로 사용 (정규화하지 않음)
```

#### 카테고리 결정 방식

| 버전 | 방식 |
|------|------|
| V1 | required 고정 [상의, 하의] + optional만 LLM 결정 |
| V2 | 로깅하면서 문제 케이스 수집 |
| V3 | 문제 케이스 기반 예시 보강 |

#### 에러 처리

| 상황 | 처리 |
|------|------|
| Function Calling 실패 | 기본값 사용 (일상/캐주얼) |
| LLM 타임아웃 | 에러 응답 |
| 이상한 출력 | 기본값 사용 |

---

### 3.2 후보 검색 (Stage 2)

#### 역할
파싱된 의도를 기반으로 사용자 옷장(또는 쇼핑 DB)에서 관련 아이템을 검색한다.

#### 의사코드

```python
# 코디 추천용 검색
def search_candidates(user_id: str, intent: ParsedIntent) -> dict:
    REQUIRED_CATEGORIES = ["상의", "하의"]
    candidates = {}
    
    # 필수 카테고리 검색
    for category in REQUIRED_CATEGORIES:
        query = f"{intent.occasion} {intent.style} {category}"
        
        results = qdrant.search(
            collection_name="closet",
            query_vector=encode(query),
            query_filter={
                "must": [
                    {"key": "user_id", "match": {"value": user_id}},
                    {"key": "category", "match": {"value": category}}
                ]
            },
            limit=5
        )
        
        if len(results) == 0:
            raise InsufficientItemsError(f"{category} 없음")
        candidates[category] = results
    
    # 선택 카테고리 검색
    for category in intent.optional_categories:
        query = f"{intent.occasion} {intent.style} {category}"
        
        results = qdrant.search(
            collection_name="closet",
            query_vector=encode(query),
            query_filter={
                "must": [
                    {"key": "user_id", "match": {"value": user_id}},
                    {"key": "category", "match": {"value": category}}
                ]
            },
            limit=3
        )
        
        if len(results) > 0:
            candidates[category] = results
    
    return candidates
```

```python
# 쇼핑 검색용 (가격/브랜드 필터 추가)
def search_products(intent: ParsedIntent) -> dict:
    candidates = {}
    all_categories = REQUIRED_CATEGORIES + intent.optional_categories
    
    for category in all_categories:
        query = f"{intent.occasion} {intent.style} {category}"
        
        filters = [{"key": "category", "match": {"value": category}}]
        
        # 가격 필터
        if intent.price_max:
            filters.append({"key": "price", "range": {"lte": intent.price_max}})
        if intent.price_min:
            filters.append({"key": "price", "range": {"gte": intent.price_min}})
        
        # 브랜드 필터
        if intent.brand:
            filters.append({"key": "brand", "match": {"value": intent.brand}})
        
        results = qdrant.search(
            collection_name="products",
            query_vector=encode(query),
            query_filter={"must": filters},
            limit=5
        )
        candidates[category] = results
    
    return candidates
```

#### 코디 추천 vs 쇼핑 검색 차이

| 구분 | 코디 추천 | 쇼핑 검색 |
|------|----------|----------|
| 컬렉션 | closet | products |
| user_id 필터 | ✓ 필수 | ✗ 없음 |
| 가격 필터 | ✗ | ✓ |
| 브랜드 필터 | ✗ | ✓ |

#### 에러 처리

| 상황 | 처리 |
|------|------|
| 특정 카테고리 결과 0개 | fallback_notice에 표시, 해당 카테고리 없이 진행 |
| 전체 결과 부족 (3개 미만) | 에러 응답 "옷장에 아이템을 더 등록해주세요" |
| Qdrant 타임아웃 | 에러 응답 |

---

### 3.3 조합 생성 + 설명 (Stage 3)

#### 역할
후보 아이템들 중에서 최적의 코디 조합 3개를 선택하고 추천 이유를 생성한다.

#### Function Calling 스키마

```python
{
    "name": "create_outfits",
    "description": "후보 아이템으로 코디 조합 3개 생성",
    "parameters": {
        "type": "object",
        "properties": {
            "outfits": {
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "top_id": {"type": "string"},
                        "bottom_id": {"type": "string"},
                        "shoes_id": {"type": "string"},
                        "outer_id": {"type": "string"},
                        "reason": {"type": "string"},
                        "fallback_notice": {"type": "string", "nullable": true}
                    },
                    "required": ["top_id", "bottom_id", "reason"]
                },
                "minItems": 3,
                "maxItems": 3
            }
        },
        "required": ["outfits"]
    }
}
```

#### 프롬프트

```
당신은 패션 코디 전문가입니다.
사용자의 옷장에서 상황에 맞는 코디 조합 3개를 추천하세요.

## 상황
- occasion: {occasion}
- style: {style}
- constraints: {constraints}

## 후보 아이템

상의:
- A (item_1): 흰색 면 셔츠, 비즈니스 캐주얼
- B (item_2): 네이비 니트, 캐주얼
- C (item_3): 검정 블라우스, 포멀
...

하의:
- D (item_6): 검정 슬랙스, 포멀
- E (item_7): 카키 치노, 캐주얼
...

신발:
- G (item_11): 브라운 로퍼, 비즈니스
- H (item_12): 흰 스니커즈, 캐주얼
...

## 규칙

1. 반드시 위 아이템 ID만 사용
2. 색상, 스타일 조화를 고려
3. 각 조합이 서로 다른 느낌이 되도록
4. reason은 왜 이 조합이 상황에 적합한지 설명
5. 특정 카테고리가 부족해서 대체했다면 fallback_notice에 표시
```

#### 조합 방식 선택 근거

| 방식 | 설명 | 채택 여부 |
|------|------|----------|
| 코드가 조합 → LLM 평가 | 125개 조합 생성 후 LLM이 선택 | ✗ 토큰 비효율 |
| **LLM이 직접 선택** | 후보만 주고 LLM이 조합 생성 | **✓ V1 채택** |
| 점수 기반 → LLM 평가 | 벡터 점수로 조합 → LLM 평가 | V2 이후 검토 |

**V1에서 LLM 직접 선택을 채택한 이유:**
- 구현이 단순함
- 토큰 효율적 (아이템 15개 vs 조합 20개)
- 색상/스타일 조화까지 LLM이 판단
- Function Calling으로 유효한 ID만 선택하도록 제한

**V2 이후 전환 조건:**
- LLM 판단이 자주 이상하면 → 점수 기반으로 전환
- 로깅으로 검증 데이터 수집 후 판단

#### 에러 처리

| 상황 | 처리 |
|------|------|
| 잘못된 ID 반환 | 검증 후 재시도 1회, 실패 시 에러 |
| 3개 미만 반환 | 재시도 1회, 실패 시 있는 만큼 반환 |
| Function Calling 실패 | 에러 응답 |

---

### 3.4 이미지 합성 (Stage 4)

#### 역할
선택된 코디 조합의 아이템들을 합성하여 가상 코디 이미지를 생성한다.

#### 의사코드

```python
async def request_image_synthesis(outfit: dict) -> str:
    item_ids = [outfit["top_id"], outfit["bottom_id"]]
    
    if outfit.get("shoes_id"):
        item_ids.append(outfit["shoes_id"])
    if outfit.get("outer_id"):
        item_ids.append(outfit["outer_id"])
    
    response = await image_service.post(
        "/v1/synthesis",
        json={"item_ids": item_ids},
        timeout=30
    )
    return response["image_url"]
```

#### 에러 처리

| 상황 | 처리 |
|------|------|
| 합성 타임아웃 | 해당 outfit의 image_url을 null로 |
| 합성 서비스 다운 | 전체 image_url null, 텍스트만 응답 |
| 일부 실패 | 성공한 것만 URL 포함 |

---

### 3.5 응답 반환 (Stage 5)

#### 코디 추천 응답

```python
def to_closet_response(intent, outfits, image_urls) -> dict:
    return {
        "query_summary": f"{intent.occasion}에 어울리는 {intent.style} 코디입니다",
        "outfits": [
            {
                "outfit_id": f"outfit_{i+1:03d}",
                "description": outfit["reason"],
                "fallback_notice": outfit["fallback_notice"],
                "items": [
                    {"item_id": outfit["top_id"]},
                    {"item_id": outfit["bottom_id"]},
                    {"item_id": outfit.get("shoes_id")},
                    {"item_id": outfit.get("outer_id")}
                ],
                "image_url": image_urls[i]
            }
            for i, outfit in enumerate(outfits)
        ],
        "session_id": None  # V3에서 멀티턴용
    }
```

#### 쇼핑 검색 응답

```python
def to_shop_response(intent, outfits, candidates) -> dict:
    return {
        "query_summary": f"{intent.style} 코디입니다",
        "outfits": [
            {
                "outfit_id": f"outfit_{i+1:03d}",
                # description 없음 (reason 내부 사용)
                "items": [
                    {
                        "item_id": item_id,
                        "name": candidates[item_id].name,
                        "price": candidates[item_id].price,
                        "brand": candidates[item_id].brand,
                        "purchase_url": candidates[item_id].url,
                        "image_url": candidates[item_id].image
                    }
                    for item_id in outfit["items"]
                ],
                "total_price": sum(candidates[id].price for id in outfit["items"])
            }
            for i, outfit in enumerate(outfits)
        ],
        "session_id": None
    }
```

#### 에러 응답

| 상황 | HTTP 상태 | 응답 |
|------|-----------|------|
| 옷장 아이템 부족 | 400 | `{"error": "옷장에 아이템을 더 등록해주세요"}` |
| LLM 실패 | 500 | `{"error": "추천 생성에 실패했습니다"}` |
| 이미지 합성 전체 실패 | 200 | 정상 응답, image_url만 null |

---

## 4. 사용 모델·도구·프레임워크

### 4.1 모델 목록

| 용도 | 모델 | 선택 이유 |
|------|------|----------|
| 의도 파싱 | Qwen 2.5-14B 또는 GPT-4o-mini | Function Calling 지원, 비용 효율 |
| 조합 생성 | Qwen 2.5-14B 또는 GPT-4o-mini | 패션 지식 + 구조화 출력 |
| 캡셔닝 | BLIP-2 | 이미지 설명 품질 우수 |
| 텍스트 임베딩 | Sentence-BERT (multilingual) | 한국어 지원, 의미 검색 강점 |

### 4.2 도구 목록

| 용도 | 도구 | 선택 이유 |
|------|------|----------|
| 벡터 DB | Qdrant | 필터링 지원, 클라우드/셀프호스팅 유연 |
| GPU 호스팅 | RunPod | 비용 효율, 서버리스 옵션 |
| API 프레임워크 | FastAPI | 비동기 지원, Python 생태계 |

### 4.3 프레임워크 전략

| 버전 | 프레임워크 | 선택 이유 |
|------|------------|----------|
| V1~V2 | LangChain / 순수 Python | 선형 파이프라인, 단일턴으로 충분 |
| V3 | LangGraph | 멀티턴 대화, 상태 관리, 조건 분기 필요 |

**LangGraph를 V3까지 미룬 이유:**
- V1 파이프라인은 선형 구조 (분기/재시도 없이도 동작)
- 멀티턴 없이 LangGraph 도입은 오버엔지니어링
- 면접에서 "왜 LangGraph?"에 대한 명확한 근거 필요

---

## 5. 멀티스텝 구조의 이점

### 5.1 서비스 요구사항과의 관련성

| 요구사항 | 멀티스텝으로 해결하는 방법 |
|----------|--------------------------|
| 자연어 코디 요청 | 1단계에서 LLM이 의도 파싱 |
| TPO 기반 추천 | 2단계에서 상황에 맞는 아이템 검색 |
| 코디 조합 품질 | 3단계에서 LLM이 조화 고려하여 선택 |
| 시각적 프리뷰 | 4단계에서 이미지 합성 |

### 5.2 단일 LLM 호출 대비 장점

| 기준 | 단일 호출 | 멀티스텝 |
|------|----------|----------|
| 토큰 효율 | 모든 정보 한번에 전달 | 필요한 정보만 단계별 전달 |
| 디버깅 | 어디서 실패했는지 불명확 | 단계별 추적 가능 |
| 확장성 | 수정 시 전체 프롬프트 변경 | 단계별 독립 수정 |
| 정확도 | 한번에 너무 많은 판단 | 역할 분리로 각 단계 집중 |

### 5.3 단계별 교체 용이성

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

## 6. 버전별 로드맵

### 6.1 파이프라인 버전 비교

| 단계 | V1 | V2 | V3 |
|------|----|----|-----|
| 의도 파싱 | LLM | + 가격/브랜드 필터 | + 검증 강화 |
| 후보 검색 | 벡터 검색 | + 쇼핑 DB | + 하이브리드 검색 |
| 조합 생성 | LLM 직접 | 점수 기반 검토 | + 개인화 |
| 이미지 합성 | 동기 | 비동기 | 비동기 |
| 대화 | 단일턴 | 단일턴 | 멀티턴 (LangGraph) |

### 6.2 V3 추가 예정 기능

| 기능 | 설명 |
|------|------|
| 멀티턴 대화 | "바지만 바꿔줘" 같은 부분 수정 |
| 외부 API fallback | 쇼핑 DB 부족 시 실시간 검색 |
| 세션 관리 | 대화 히스토리, 이전 추천 참조 |

---

## 7. 임베딩 파이프라인 상세

### 7.1 방식: 캡셔닝 기반 텍스트 임베딩

```mermaid
flowchart LR
    A[이미지] --> B[BLIP-2]
    B --> C[캡션]
    D[메타데이터] --> E[속성]
    C --> F[결합]
    E --> F
    F --> G[결합 텍스트]
    G --> H[Sentence-BERT]
    H --> I[벡터]
    I --> J[Qdrant 저장]
```

**상세 흐름**:
1. 이미지 → BLIP-2 → 캡션: "red knit sweater with round neck"
2. 메타데이터 → 속성: "상의, 빨강, 니트"
3. 결합: "red knit sweater with round neck. 상의 빨강 니트"
4. Sentence-BERT → 768차원 벡터
5. Qdrant 저장

### 7.2 CLIP 대신 텍스트 임베딩 선택 이유

| 기준 | CLIP | 텍스트 임베딩 |
|------|------|--------------|
| 시각적 유사도 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| TPO/스타일 이해 | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| 한국어 지원 | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| "면접용" 검색 | 약함 | 강함 |

**우리 서비스는 "시각적으로 비슷한 옷"보다 "상황에 맞는 옷"을 찾는 게 중요하므로 텍스트 임베딩 선택**

### 7.3 Qdrant 저장 구조

```python
{
    "id": "item_123",
    "vector": [0.1, 0.2, ...],  # 768차원
    "payload": {
        "user_id": "user_456",
        "ai_caption": "red knit sweater with round neck",
        "category": "상의",
        "color": "빨강",
        "material": "니트",
        "style": "캐주얼",
        "created_at": "2025-01-15T10:00:00Z"
    }
}
```

---

## 8. 이미지 처리 파이프라인

### 8.1 전체 구조

```mermaid
flowchart TD
    A[이미지 업로드] --> B[1단계: 어뷰징 처리]
    B --> C[2단계: 전처리 + 특징 추출]
    C --> D[3단계: 임베딩 생성]
```

**API 매핑**:
- 1단계: /v1/closet/validate (동기)
- 2단계: /v1/closet/analyze (비동기)
- 3단계: /v1/closet/embedding (동기)

### 8.2 각 단계 기능

| 단계 | 기능 | V1 | V2 |
|------|------|:--:|:--:|
| 1단계 | L1/L2 중복, 도메인, NSFW, 품질 체크 | ✓ | ✓ |
| 2단계 | 마스킹, 배경 제거, 속성 분류, 캡션 생성 | ✓ | ✓ |
| 2단계 | 유형 분류, 포즈 추정, 아이템 분리, 정면화 | - | ✓ |
| 3단계 | 임베딩 생성 + Qdrant 저장 | ✓ | ✓ |

### 8.3 받을 데이터

| 항목 | 내용 |
|------|------|
| 캡션 | BLIP-2가 생성한 이미지 설명 |
| 메타데이터 | 카테고리, 색상, 소재, 스타일 등 |

---
# V3 파이프라인 다이어그램 (LangGraph 기반)

## 코디 추천 파이프라인

```mermaid
flowchart TD
    START((Start)) --> A[의도 파싱]
    
    A --> B{파싱 성공?}
    B -->|실패| C[재질문 요청]
    C --> D{재시도 횟수?}
    D -->|3회 미만| A
    D -->|3회 이상| ERR1[에러 응답]
    
    B -->|성공| E[후보 검색]
    E --> F{결과 충분?}
    
    F -->|부족| G{필수 카테고리?}
    G -->|필수 부족| ERR2[아이템 부족 에러]
    G -->|선택만 부족| H[fallback_notice 설정]
    H --> I[조합 생성]
    
    F -->|충분| I
    
    I --> J{유효한 조합?}
    J -->|실패| K{재시도?}
    K -->|가능| I
    K -->|불가| ERR3[조합 실패 에러]
    
    J -->|성공| L[이미지 합성 요청]
    L --> M{합성 성공?}
    
    M -->|실패| N[image_url = null]
    M -->|성공| O[image_url 설정]
    
    N --> P[응답 생성]
    O --> P
    
    P --> Q{멀티턴?}
    Q -->|Yes| R[세션 상태 저장]
    Q -->|No| END1
    R --> END1((End))
    
    ERR1 --> END2((End))
    ERR2 --> END2
    ERR3 --> END2
```

## 쇼핑 검색 파이프라인

```mermaid
flowchart TD
    START((Start)) --> A[의도 파싱 + 필터 추출]
    
    A --> B{파싱 성공?}
    B -->|실패| C[재질문 요청]
    C --> D{재시도?}
    D -->|가능| A
    D -->|불가| ERR1[에러 응답]
    
    B -->|성공| E[쇼핑 DB 검색]
    E --> F{결과 충분?}
    
    F -->|부족| G{외부 API fallback?}
    G -->|V3 활성화| H[외부 API 검색]
    H --> I[실시간 임베딩]
    I --> J[결과 병합]
    G -->|비활성화| K[부족 메시지]
    
    F -->|충분| L[조합 생성]
    J --> L
    K --> L
    
    L --> M{유효한 조합?}
    M -->|실패| N{재시도?}
    N -->|가능| L
    N -->|불가| ERR2[조합 실패 에러]
    
    M -->|성공| O{이미지 합성 V3?}
    O -->|Yes| P[이미지 합성]
    O -->|No| Q[이미지 없이 진행]
    
    P --> R{합성 성공?}
    R -->|성공| S[image_url 설정]
    R -->|실패| Q
    
    S --> T[응답 생성]
    Q --> T
    
    T --> END1((End))
    ERR1 --> END2((End))
    ERR2 --> END2
```

## 멀티턴 대화 상태 관리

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

## LangGraph 노드 구조

```mermaid
flowchart LR
    subgraph Nodes[노드]
        N1[parse_intent]
        N2[search_candidates]
        N3[generate_outfit]
        N4[synthesize_image]
        N5[build_response]
        N6[handle_error]
        N7[request_clarification]
        N8[load_session]
        N9[save_session]
    end
    
    subgraph ConditionalEdges[조건부 엣지]
        E1{parsing_success}
        E2{candidates_sufficient}
        E3{outfit_valid}
        E4{image_success}
        E5{is_multiturn}
    end
    
    N1 --> E1
    E1 -->|True| N2
    E1 -->|False| N7
    
    N2 --> E2
    E2 -->|True| N3
    E2 -->|False| N6
    
    N3 --> E3
    E3 -->|True| N4
    E3 -->|False| N6
    
    N4 --> E4
    E4 -->|True| N5
    E4 -->|False| N5
    
    N5 --> E5
    E5 -->|True| N9
    E5 -->|False| END((End))
```
---

```mermaid
flowchart TD
    START((시작)) --> LOAD[데이터 준비]
    
    subgraph DataPrep[Data Preparation]
        LOAD --> L1[옷장 메타 로드]
        LOAD --> L2[선호도 로드]
        LOAD --> L3[히스토리 로드]
        L1 --> CACHE[(Context Cache)]
        L2 --> CACHE
        L3 --> CACHE
    end
    
    CACHE --> INPUT[사용자 쿼리]
    
    subgraph Parse[Phase 1: 의도 파싱 - 병렬]
        INPUT --> P1[TPO Parser]
        INPUT --> P2[Constraint Parser]
        INPUT --> P3[Filter Parser]
        P1 --> MERGE1[파싱 결과 병합]
        P2 --> MERGE1
        P3 --> MERGE1
    end
    
    MERGE1 --> CACHE_CHK{캐시 히트?}
    CACHE_CHK -->|Hit| CACHED[캐시 결과]
    CACHE_CHK -->|Miss| SEARCH
    
    subgraph Search[Phase 2: 검색 - 병렬]
        SEARCH --> S1[상의 검색]
        SEARCH --> S2[하의 검색]
        SEARCH --> S3[신발 검색]
        SEARCH --> S4[아우터 검색]
        S1 --> MERGE2[검색 결과 병합]
        S2 --> MERGE2
        S3 --> MERGE2
        S4 --> MERGE2
    end
    
    MERGE2 --> ENOUGH{결과 충분?}
    ENOUGH -->|No| EXTERNAL[외부 API Fallback]
    EXTERNAL --> MERGE2
    ENOUGH -->|Yes| COMBO
    
    subgraph Evaluate[Phase 3: 평가 - 병렬 Map]
        COMBO[조합 생성] --> E1[Color Scorer]
        COMBO --> E2[Style Scorer]
        COMBO --> E3[TPO Scorer]
        COMBO --> E4[Season Scorer]
        E1 --> REDUCE[점수 종합 - Reduce]
        E2 --> REDUCE
        E3 --> REDUCE
        E4 --> REDUCE
    end
    
    REDUCE --> TOP3[Top 3 선정]
    
    subgraph QA[Phase 4: 품질 검증 - 순환]
        TOP3 --> EDITOR[Editor Agent]
        EDITOR --> CRITIC{Critic Agent}
        CRITIC -->|부적합| RETRY{재시도?}
        RETRY -->|Yes| EDITOR
        RETRY -->|No| FORCE[강제 출력]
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
```