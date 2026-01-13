# 단계 4: 멀티스텝 AI/파이프라인 구현

---

## 목차

1. [개요 및 멀티스텝 도입 이유](#1-개요-및-멀티스텝-도입-이유)
2. [버전별 기능 범위 (V1/V2/V3)](#2-버전별-기능-범위)
3. [파이프라인 다이어그램](#3-파이프라인-다이어그램)
   - 3.1 LLM 서비스 (코디 추천)
   - 3.2 비전 서비스 (옷 등록 및 분석)
   - 3.3 이미지 생성 서비스 (정면화, 가상 착용)
4. [모델·도구·프레임워크 목록](#4-모델도구프레임워크-목록)
5. [구현 의사코드 (V1/V2/V3)](#5-구현-의사코드)
6. [병목 식별 및 최적화 전략](#6-병목-식별-및-최적화-전략)
7. [멀티스텝 도입 이점 및 서비스 관련성](#7-멀티스텝-도입-이점-및-서비스-관련성)

---

## 1. 개요 및 멀티스텝 도입 이유

### 1.1 서비스 개요

AI 옷장은 사용자의 옷을 등록·분석하고, 자연어로 코디를 추천받으며, 가상으로 착용해볼 수 있는 서비스입니다.

### 1.2 멀티스텝 도입 이유

단일 모놀리식 AI 호출 대신 **멀티스텝 파이프라인**을 도입한 이유:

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
| **GPU** | A10 (24GB) | A40 (48GB) | A40 (48GB) |
| **양자화** | ✅ 4bit 적용 | ❌ 미적용 | ❌ 미적용 |
| **P1: 옷 등록** | 정면 플랫레이만 | 착용샷 정면화 추가 | OpenPose, SDXL |
| **P2: 코디 추천** | GPT-4o-mini (API) | GPT-4o-mini (API) | Qwen-2.5-14B (로컬) |
| **P3: 커머스 사전구축** | ❌ | ✅ | ✅ |
| **P4: 쇼핑 검색** | ❌ | ✅ | ✅ |
| **P5: 가상 착용** | ❌ | Nano Banana Pro API | 로컬 VTON 검토 |

> 💡 **V1**: MVP 출시 최소 기능 / **V2**: 핵심 기능 완성 / **V3**: 성능 고도화 및 비용 최적화

---

## 3. 파이프라인 다이어그램

### 3.1 LLM 서비스: 코디 추천 (Pipeline 2)

**설계 과제 1번: LangChain을 활용한 질의 처리 흐름**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     Pipeline 2: LLM 기반 코디 추천                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   [입력: API 요청 (query, userId) - From Backend]                            │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 0: 쿼리 분석 및 구조화 (LangChain) ~200ms                        ║  │
│   ║  • PromptTemplate으로 프롬프트 구성                                   ║  │
│   ║  • PydanticOutputParser로 JSON 출력 파싱                              ║  │
│   ║  • 결과: {tpo: "면접", style: "비즈니스"}                              ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 1: 검색어 임베딩 (~100ms)                                        ║  │
│   ║  • BLIP-2 Text Encoder → 768차원 벡터                                 ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 2: VectorDB 검색 (~20ms)                                         ║  │
│   ║  • Qdrant에서 유사도 높은 아이템 50개 검색                            ║  │
│   ║  • userId 필터 적용 (내 옷장에서만)                                   ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 3: 코디 조합 생성 (LangChain) ~500ms                             ║  │
│   ║  • LLMChain으로 코디 조합 요청                                        ║  │
│   ║  • V1/V2: GPT-4o-mini / V3: Qwen-2.5-14B 로컬                         ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   [출력: JSON 응답 (코디 조합 3개 + 추천 이유) - To Client]                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**단계별 역할 설명:**

| Step | 역할 | 입력 | 출력 |
|:----:|------|------|------|
| 0 | 자연어 → 구조화된 쿼리 변환 | "면접용 코디" | {tpo, style, season} |
| 1 | 검색 쿼리를 벡터로 변환 | 텍스트 | 768차원 벡터 |
| 2 | 유사한 옷 검색 | 벡터 + 필터 | 아이템 목록 |
| 3 | 최적의 조합 생성 | 아이템 목록 | 코디 3개 + 이유 |

---

### 3.2 비전 서비스: 옷 등록 및 분석 (Pipeline 1)

**설계 과제 2번: 객체 검출, 특징 추출, 분류, 자세추정 파이프라인**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     Pipeline 1: 비전 기반 옷 등록                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   [입력: 이미지 URL 리스트 - From Backend]                                   │
│        │                                                                     │
│   ═══════════════════════════════════════════════════════════════════════   │
│   ║           API 1: /v1/wardrobe/validate (동기, ~75ms)                 ║   │
│   ═══════════════════════════════════════════════════════════════════════   │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 1: 메타데이터 체크 (CPU) ~10ms                                   ║  │
│   ║  • 파일 형식, 크기, 해상도 검증                                       ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 2: L1 중복 체크 (dHash) ~4ms                                     ║  │
│   ║  • 해시 기반 완전 동일 이미지 검출                                    ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 3: L2 중복 체크 (Fashion-CLIP) ~7ms                              ║  │
│   ║  • 임베딩 기반 유사 이미지 검출 (similarity ≥ 0.95)                   ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 4: 도메인 체크 (CLIP zero-shot) ~16ms                            ║  │
│   ║  • "옷 이미지" vs "기타" 분류                                         ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 5: NSFW 체크 + 품질 체크 ~48ms                                   ║  │
│   ║  • NudeNet으로 부적절 콘텐츠 검출                                     ║  │
│   ║  • Laplacian Variance로 블러 감지                                     ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        │ 200 OK 즉시 반환: {success, summary, results[taskId, status]}     │
│        │                                                                     │
│   ═══════════════════════════════════════════════════════════════════════   │
│   ║       API 2: /v1/wardrobe/analyze (비동기, 백그라운드)               ║   │
│   ═══════════════════════════════════════════════════════════════════════   │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 6.1: 이미지 유형 분류 (CLIP) ~16ms                               ║  │
│   ║  • flat_front / flat_side / worn / hanger / multi 분류                ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 6.2: [V2] 착용샷 정면화 (SD + ControlNet) ~3000ms               ║  │
│   ║  • Pose 추정: YOLO-Pose (V2) / OpenPose (V3)                          ║  │
│   ║  • 마스킹: SCHP 또는 FastSAM                                          ║  │
│   ║  • 이미지 생성: Stable Diffusion + ControlNet                        ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 6.3: Segmentation (SAM ViT-B) ~50ms                              ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 6.4: 배경 제거 (U2-Net) ~100ms                                   ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 7.1: 속성 분류 (Fashion-CLIP) ~17ms                              ║  │
│   ║  • category, color, material, style 추출                              ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 7.2: 캡션 생성 (BLIP-2 4bit) ~564ms                              ║  │
│   ║  • "흰색 린넨 소재 반팔 셔츠"                                         ║  │
│   ╠══════════════════════════════════════════════════════════════════════╣  │
│   ║ STEP 8: 임베딩 생성 + 저장 ~120ms                                     ║  │
│   ║  • BLIP-2 ITM → 768차원 멀티모달 임베딩                               ║  │
│   ║  • Qdrant VectorDB 저장                                               ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   [Redis 상태 업데이트: status=COMPLETED] (Polling으로 조회)               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**단계별 역할 설명:**

| Step | 역할 | 모델/도구 | Latency |
|:----:|------|----------|:-------:|
| 1-5 | 어뷰징/품질 필터링 | dHash, CLIP, NudeNet | 75ms |
| 6.1 | 이미지 유형 분류 | CLIP zero-shot | 16ms |
| 6.2 | 착용샷→정면화 변환 (V2) | SD + ControlNet | 3000ms |
| 6.3-6.4 | 배경 분리 및 제거 | SAM, U2-Net | 150ms |
| 7.1-7.2 | 특징 추출 | Fashion-CLIP, BLIP-2 | 580ms |
| 8 | 벡터 생성 및 저장 | BLIP-2 ITM, Qdrant | 120ms |

**모듈 간 인터페이스 (JSON):**

```json
{
  "taskId": "ULID_abc123",
  "imageType": "worn",
  "category": "top",
  "processedUrl": "s3://bucket/processed/abc.png"
}
```

---

### 3.3 커머스 서비스: 상품 데이터 사전 구축 (Pipeline 3)

**V2부터 적용 - 배치 작업 (사용자 요청 시 실행 X)**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│               Pipeline 3: 커머스 상품 임베딩 사전 구축 (배치)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   [입력: 커머스 상품 DB (상품명, 이미지 URL, 메타데이터)]                     │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 1: 상품 데이터 로드 (일괄)                                       ║  │
│   ║  • DB에서 신규/변경 상품 조회                                         ║  │
│   ║  • 이미지 URL + 상품명 + 카테고리/색상/소재 메타데이터                ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 2: 멀티모달 임베딩 생성 (BLIP-2 ITM)                             ║  │
│   ║  • 이미지 + 텍스트 조합 → 768차원 벡터                                ║  │
│   ║  • 배치 처리 (GPU 효율화)                                             ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 3: VectorDB 저장 (Qdrant)                                        ║  │
│   ║  • commerce_vectors 컬렉션에 upsert                                   ║  │
│   ║  • 메타데이터: productId, price, brand, category 등                   ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   [완료: 커머스 VectorDB 구축 완료]                                         │
│                                                                              │
│   ※ 실행 시점: 배포 전 1회 + 매일 새벽 스케줄링                             │
│   ※ 비용: $0 (GPU 시간 외 추가 비용 없음)                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**단계별 역할 설명:**

| Step | 역할 | 처리량 | 비고 |
|:----:|------|:------:|------|
| 1 | 상품 데이터 조회 | ~10,000건 | 신규/변경분만 |
| 2 | 임베딩 생성 | ~50ms/건 (배치) | GPU 배치 처리 |
| 3 | VectorDB 저장 | ~5ms/건 | upsert |

---

### 3.4 커머스 서비스: 쇼핑 검색 (Pipeline 4)

**V2부터 적용 - Pipeline 2와 유사한 구조**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   Pipeline 4: 커머스 상품 검색 (쇼핑)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   [입력: API 요청 (query, filters) - From Backend]                           │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 0: 쿼리 분석 (GPT-4o-mini) ~200ms                                ║  │
│   ║  • "겨울용 따뜻한 코트 추천해줘"                                      ║  │
│   ║  → {category: "coat", season: "winter", style: "warm"}                ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 1: 검색어 임베딩 (BLIP-2 Text Encoder) ~100ms                    ║  │
│   ║  • "겨울 따뜻한 코트" → 768차원 벡터                                  ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 2: VectorDB 검색 (Qdrant) ~20ms                                  ║  │
│   ║  • commerce_vectors 컬렉션에서 유사도 검색                            ║  │
│   ║  • 필터: category, price_range, brand 등                              ║  │
│   ║  • Top-K: 20개                                                        ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   [출력: JSON 응답 (상품 20개 + 메타데이터) - To Client]                    │
│                                                                              │
│   ※ Pipeline 2와 차이점: clothes_vectors 대신 commerce_vectors 검색        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**단계별 역할 설명:**

| Step | 역할 | 입력 | 출력 |
|:----:|------|------|------|
| 0 | 자연어 → 구조화 | "겨울용 코트" | {category, season} |
| 1 | 텍스트 → 벡터 | 검색어 | 768차원 벡터 |
| 2 | 유사 상품 검색 | 벡터 + 필터 | 상품 목록 20개 |

---

### 3.5 이미지 생성 서비스: 정면화 및 가상 착용

**설계 과제 4번: Text-to-Image 생성 흐름 체계화**

#### 3.3.1 정면화 생성 (Step 6.2)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     이미지 생성: 착용샷 → 정면화                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [입력: 착용샷 이미지]                                                          │
│        │                                                                    │
│        ▼                                                                    │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 1: 참고 이미지 분석 (ControlNet 조건 추출)                            ║  │
│   ║  • Canny Edge 추출                                                    ║  │
│   ║  • Pose 추정: YOLO-Pose (V2) / OpenPose (V3)                          ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                    │
│        ▼                                                                    │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 2: 동적 프롬프트 생성                                                ║  │
│   ║  Positive: "flat lay photo of {clothing_type}, front view, ..."      ║  │
│   ║  Negative: "person, mannequin, wrinkled, blurry, ..."                ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                    │
│        ▼                                                                    │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 3: 이미지 생성 모델 호출                                             ║  │
│   ║  • V2: Stable Diffusion 1.5 + ControlNet (~3초)                       ║  │
│   ║  • V3: SDXL + ControlNet (~5초)                                       ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                    │
│        ▼                                                                    │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 4: 후처리                                                         ║  │
│   ║  • 배경 정리 (순수 흰색)                                                  ║  │
│   ║  • 리사이징 (1024x1024)                                                 ║  │
│   ║  • 선명도 향상                                                          ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   [출력: 정면 플랫레이 이미지]                                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 3.5.2 가상 착용 (Pipeline 5)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     이미지 생성: 가상 착용 (VTON)                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   [입력: 코디 이미지 URL - From Pipeline 2 또는 4 (AI 내부 호출)]            │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 1: 리소스 로드 (~200ms)                                          ║  │
│   ║  • S3에서 이미지 다운로드                                             ║  │
│   ║  • 마네킹 베이스 이미지 로드                                          ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 2: VTON 생성 (~10초)                                             ║  │
│   ║  • V2: Nano Banana Pro API                                            ║  │
│   ║  • V3: 로컬 VTON 모델 검토 예정                                       ║  │
│   ║  • 동적 프롬프트: "{color} {material} {category}, perfect fit, ..."   ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│        │                                                                     │
│        ▼                                                                     │
│   ╔══════════════════════════════════════════════════════════════════════╗  │
│   ║ STEP 3: 후처리 + 저장 (~500ms)                                        ║  │
│   ║  • 결과 이미지 S3 업로드                                              ║  │
│   ║  • [출력: 결과 URL 반환 - To Client]                                  ║  │
│   ╚══════════════════════════════════════════════════════════════════════╝  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. 모델·도구·프레임워크 목록

### 4.1 LLM 서비스

| 모델/도구 | 역할 | 선택 이유 | 기대 효과 |
|----------|------|----------|----------|
| **LangChain** | 체인/프롬프트 관리 | 프롬프트 재사용, 출력 파싱, 모델 교체 용이 | 개발 생산성 향상 |
| **GPT-4o-mini** | 쿼리 분석/코디 생성 (V1/V2) | 빠른 응답, 저렴한 비용 | API 비용 $0.001/요청 |
| **Qwen-2.5-14B** | 코디 생성 (V3) | 로컬 추론, 비용 절감 | 10배 비용 절감 |
| **PydanticOutputParser** | JSON 출력 강제 | 구조화된 응답 보장 | 파싱 오류 방지 |

### 4.2 비전 서비스

| 모델/도구 | 역할 | 선택 이유 | 기대 효과 |
|----------|------|----------|----------|
| **CLIP zero-shot** | 도메인/유형 분류 | 파인튜닝 불필요, 유연함 | ~90% 정확도, 16ms |
| **Fashion-CLIP** | 패션 속성 분류 | 패션 도메인 특화 | 색상/소재 정확도 향상 |
| **BLIP-2 4bit** | 캡션 생성 | V1: 양자화로 VRAM 절감 | V1: 2.5GB / V2+: Full Precision |
| **SAM ViT-B** | 범용 세그멘테이션 | 높은 정확도 | 옷 영역 정밀 분리 |
| **U2-Net** | 배경 제거 | 경량, 빠름 | 100ms 처리 |
| **NudeNet** | NSFW 검출 | 높은 정밀도 | 부적절 콘텐츠 차단 |
| **YOLO-Pose** (V2) | 경량 포즈 추정 | GPU 효율적 | 30ms, 0.5GB |
| **OpenPose** (V3) | 고정밀 포즈 추정 | 90% 정확도 | 착용샷 분석 정밀도 향상 |

### 4.3 이미지 생성 서비스

| 모델/도구 | 역할 | 선택 이유 | 기대 효과 |
|----------|------|----------|----------|
| **SD 1.5 + ControlNet** (V2) | 정면화 생성 | 빠른 생성 속도 | ~3초/장 |
| **SDXL + ControlNet** (V3) | 고품질 정면화 | 1024px 고해상도 | 품질 향상 |
| **Nano Banana Pro API** (V2) | 가상 착용 | 안정적 API, 빠른 도입 | $0.02/장 |
| **SCHP** | 의류 파싱 마스킹 | 의류 전용 분할 | 정확한 옷 영역 추출 |

### 4.4 인프라 및 저장소

| 도구 | 역할 | 선택 이유 |
|------|------|----------|
| **Qdrant** | VectorDB | 고성능 유사도 검색, 필터링 지원 |
| **Redis** | 비동기 작업 상태 | 빠른 상태 조회, Polling 지원 |
| **Celery** | 작업 큐 | 비동기 파이프라인 체이닝 |
| **Runpod** | GPU 서버 | 시간당 과금, 유연한 스케일링 |

---

## 5. 구현 의사코드

### 5.1 LLM 서비스 (LangChain 기반)

> V1/V2/V3 공통 (모델만 교체)

```python
from langchain.chat_models import ChatOpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain
from langchain.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

# ========== 출력 스키마 정의 ==========
class QueryAnalysis(BaseModel):
    tpo: str = Field(description="상황/장소 (예: 데이트, 면접)")
    style: str = Field(description="스타일 (예: 캐주얼, 포멀)")
    season: str = Field(description="계절 (예: 봄, 여름)")

class OutfitRecommendation(BaseModel):
    items: list = Field(description="추천 아이템 ID 목록")
    reason: str = Field(description="추천 이유")

# ========== 프롬프트 템플릿 ==========
query_prompt = PromptTemplate(
    template="""
    사용자의 입력을 분석하여 TPO, 스타일, 계절을 추출하세요.
    입력: {user_query}
    {format_instructions}
    """,
    input_variables=["user_query"],
    partial_variables={"format_instructions": PydanticOutputParser(
        pydantic_object=QueryAnalysis
    ).get_format_instructions()}
)

# ========== LLM 초기화 (버전별) ==========
def get_llm(version: str):
    if version in ["V1", "V2"]:
        return ChatOpenAI(model="gpt-4o-mini", temperature=0.7)
    else:  # V3
        return ChatOpenAI(
            base_url="http://localhost:8000/v1",  # 로컬 Qwen
            model="qwen-2.5-14b"
        )

# ========== 오케스트레이터 ==========
async def recommend_outfit(user_query: str, user_id: int, version: str = "V1"):
    llm = get_llm(version)
    
    # Step 0: 쿼리 분석
    query_chain = LLMChain(llm=llm, prompt=query_prompt)
    query_result = await query_chain.arun(user_query=user_query)
    query_struct = PydanticOutputParser(pydantic_object=QueryAnalysis).parse(query_result)

    # Step 1: 검색어 임베딩 (LangChain 외부)
    search_text = f"{query_struct.season} {query_struct.tpo} {query_struct.style} 코디"
    query_vector = await blip2_encoder.encode_text(search_text)

    # Step 2: VectorDB 검색 (LangChain 외부)
    top_items = await qdrant.search(
        collection="clothesVectors",
        query_vector=query_vector,
        filter={"userId": user_id},
        top_k=50
    )

    # Step 3: 코디 조합 생성
    outfit_chain = LLMChain(llm=llm, prompt=outfit_prompt)
    result = await outfit_chain.arun(user_query=user_query, items=str(top_items))
    
    return PydanticOutputParser(pydantic_object=OutfitRecommendation).parse(result)
```

---

### 5.2 어뷰징 체크 (검증 API)

```python
from typing import List
import imagehash

def validate_images(images: List[str], user_id: int) -> dict:
    """/v1/wardrobe/validate - 동기 처리"""
    results = []
    
    for image_url in images:
        image = download_image(image_url)
        
        # Step 1: L1 중복 체크 (dHash - 자신의 옷장 내)
        dhash = imagehash.dhash(image)
        if is_duplicate_in_closet(dhash, user_id):
            results.append({"url": image_url, "status": "FAILED", "reason": "duplicate_l1"})
            continue
        
        # Step 2: L2 중복 체크 (VectorDB - 유사 이미지)
        embedding = blip2.encode_image(image)
        if qdrant.exists_similar(embedding, threshold=0.95, user_id=user_id):
            results.append({"url": image_url, "status": "FAILED", "reason": "duplicate_l2"})
            continue
        
        # Step 3: 품질 체크 (Laplacian Variance)
        if laplacian_variance(image) < 100:  # 흐림 감지
            results.append({"url": image_url, "status": "FAILED", "reason": "blurry"})
            continue
        
        # Step 4: NSFW 체크 (NudeNet)
        if nudenet.is_nsfw(image):
            results.append({"url": image_url, "status": "FAILED", "reason": "nsfw"})
            continue
        
        # Step 5: 도메인 체크 (CLIP zero-shot)
        domain = clip.classify(image, labels=["clothing", "food", "landscape", "person"])
        if domain != "clothing":
            results.append({"url": image_url, "status": "FAILED", "reason": "not_clothing"})
            continue
        
        results.append({"url": image_url, "status": "PASSED"})
    
    return {"validationResults": results}
```

---

### 5.3 커머스 사전구축 (Pipeline 3 - 배치)

```python
from celery import shared_task

@shared_task
def build_commerce_vectors():
    """Pipeline 3: 커머스 상품 임베딩 사전 구축 (배치 작업)
    ※ 배포 전 1회 + 매일 새벽 스케줄링
    """
    # Step 1: 상품 데이터 로드
    products = db.query("SELECT * FROM commerce_products WHERE updated_at > last_sync")
    
    # Step 2: 배치 임베딩 생성
    batch_size = 32
    for i in range(0, len(products), batch_size):
        batch = products[i:i+batch_size]
        
        # 이미지 + 텍스트 멀티모달 임베딩
        embeddings = []
        for product in batch:
            text = f"{product['name']}, {product['category']}, {product['color']}"
            image = download_image(product['image_url'])
            embedding = blip2.encode_multimodal(image, text)
            embeddings.append({
                "id": product['id'],
                "vector": embedding,
                "payload": {"productId": product['id'], "price": product['price']}
            })
        
        # Step 3: VectorDB 저장
        qdrant.upsert(collection="commerce_vectors", points=embeddings)
    
    return {"processed": len(products)}
```

---

### 5.4 쇼핑 검색 (Pipeline 4)

```python
async def search_commerce(query: str, filters: dict = None) -> dict:
    """Pipeline 4: 커머스 상품 검색"""
    
    # Step 0: 쿼리 분석 (GPT-4o-mini)
    query_struct = await analyze_query(query)  # {category, season, style}
    
    # Step 1: 검색어 임베딩
    search_text = f"{query_struct['season']} {query_struct['style']} {query_struct['category']}"
    query_vector = await blip2.encode_text(search_text)
    
    # Step 2: VectorDB 검색
    results = await qdrant.search(
        collection="commerce_vectors",
        vector=query_vector,
        filter=filters,  # {category, price_range, brand}
        limit=20
    )
    
    return {"products": results}
```

---

### 5.5 비전 서비스 (버전별)

#### V1: 정면 플랫레이 전용

```python
@celery.task
def process_clothing_v1(image_url: str):
    """V1: 정면 플랫레이 이미지만 처리 (A10, BLIP-2 4bit 양자화)"""
    image = download_image(image_url)
    
    # Step 6.3: Segmentation
    mask = sam_model.segment(image)
    
    # Step 6.4: 배경 제거
    clean_image = u2net.remove_background(image, mask)
    
    # Step 7.1: 속성 분류
    attributes = fashion_clip.predict_attributes(clean_image)
    
    # Step 7.2: 캡션 생성
    caption = blip2.generate_caption(clean_image)
    
    # Step 8: 임베딩 생성 및 저장
    combined_text = f"{attributes['category']}, {attributes['color']}, {caption}"
    embedding = blip2.encode_multimodal(clean_image, combined_text)
    qdrant.upsert(embedding, metadata={**attributes, "caption": caption})
    
    return {"status": "COMPLETED", "attributes": attributes}
```

#### V2: 착용샷 정면화 추가

```python
@celery.task
def process_clothing_v2(image_url: str):
    """V2: 착용샷 정면화 포함"""
    image = download_image(image_url)
    
    # Step 6.1: 이미지 유형 분류
    img_type = clip_classifier.classify(image, 
        labels=["flat_front", "flat_side", "worn", "hanger"])
    
    if img_type == "worn":
        # Step 6.2: 착용샷 → 정면화 생성
        # 6.2.1 Pose 추정 (YOLO-Pose)
        pose = yolo_pose.estimate(image)
        # 6.2.2 마스킹 (SCHP)
        clothing_mask = schp.parse(image)
        # 6.2.3 정면화 생성 (SD + ControlNet)
        image = frontalize_clothing(image, pose, clothing_mask)
    
    # 이후 V1과 동일...
    return process_clothing_v1.apply(image)
```

#### V3: 고도화 모델 적용

```python
@celery.task
def process_clothing_v3(image_url: str):
    """V3: OpenPose, SDXL 적용"""
    image = download_image(image_url)
    
    img_type = clip_classifier.classify(image, ...)
    
    if img_type == "worn":
        # V3: OpenPose 사용 (더 정밀)
        pose = openpose.estimate(image)
        clothing_mask = schp.parse(image)
        # V3: SDXL + ControlNet (고해상도)
        image = frontalize_clothing_sdxl(image, pose, clothing_mask)
    
    # 이후 동일...
```

---

### 5.3 이미지 생성 서비스

#### 정면화 생성

```python
from diffusers import StableDiffusionControlNetPipeline, ControlNetModel

# 모델 초기화 (V2: SD1.5, V3: SDXL)
def get_generation_pipeline(version: str):
    if version == "V2":
        controlnet = ControlNetModel.from_pretrained("lllyasviel/control_v11p_sd15_canny")
        return StableDiffusionControlNetPipeline.from_pretrained(
            "runwayml/stable-diffusion-v1-5", controlnet=controlnet
        )
    else:  # V3
        # SDXL ControlNet 사용
        return SDXLControlNetPipeline.from_pretrained(...)

def frontalize_clothing(worn_image, clothing_type: str, version: str = "V2"):
    pipe = get_generation_pipeline(version)
    
    # Step 1: ControlNet 조건 추출
    canny_edge = extract_canny_edge(worn_image)
    
    # Step 2: 동적 프롬프트 생성
    positive = f"flat lay photo of a {clothing_type}, front view, white background, 8k"
    negative = "person, mannequin, hanger, wrinkled, blurry"
    
    # Step 3: 이미지 생성
    result = pipe(prompt=positive, negative_prompt=negative, image=canny_edge)
    
    # Step 4: 후처리
    final = post_process(result.images[0])
    return final
```

#### 가상 착용 (VTON)

```python
import aiohttp

async def virtual_try_on(top_url: str, bottom_url: str, version: str = "V2"):
    """V2: Nano Banana Pro API 사용
    ※ Pipeline 2 (코디 추천) 또는 Pipeline 4 (쇼핑 검색) 에서 AI 내부 호출
    """
    
    # Step 1: 리소스 로드
    top_image = await download_image(top_url)
    bottom_image = await download_image(bottom_url)
    
    # Step 2: 동적 프롬프트 생성
    prompt = f"model wearing outfit, perfect fit, studio lighting, detailed texture"
    
    # Step 3: API 호출
    async with aiohttp.ClientSession() as session:
        response = await session.post(
            "https://api.nano-banana.com/v1/try-on",
            json={
                "top": base64_encode(top_image),
                "bottom": base64_encode(bottom_image),
                "prompt": prompt,
                "negative_prompt": "deformed, blurred, bad anatomy"
            }
        )
        result = await response.json()
    
    # Step 4: 결과 저장 및 반환
    result_url = await upload_to_s3(result["output"])
    return {"vtonUrl": result_url}
```

---

## 6. 병목 식별 및 최적화 전략

| 파이프라인 | 병목 지점 | 현재 Latency | 문제 | 최적화 방안 |
|-----------|----------|:------------:|------|------------|
| **P1 V2** | 정면화 생성 (Step 6.2) | 3초 | 전체 시간의 77% | LCM 적용 → 1초 |
| **P1 V1** | 캡션 생성 (Step 7.2) | 564ms | VRAM 소비 | V1: 4bit 양자화 적용 / V2+: Full Precision |
| **P2 V1/V2** | LLM 호출 (Step 3) | 500ms | API 비용 | V3: Qwen 로컬 전환 |
| **P5** | VTON 생성 | 10-15초 | 생성 시간 | API 사용으로 안정성 확보 |

---

## 7. 멀티스텝 도입 이점 및 서비스 관련성

### 7.1 멀티스텝 도입으로 기대되는 이점

| 이점 | 상세 설명 | 실제 적용 사례 |
|------|----------|--------------|
| **Early Exit** | 어뷰징 이미지는 Step 5에서 차단 → 이후 GPU 작업 불필요 | 부적절 이미지 5%가 즉시 필터링되어 GPU 비용 5% 절감 |
| **비동기 UX** | 무거운 작업(정면화 3초)을 백그라운드로 분리 | 사용자는 "업로드 성공" 즉시 확인, 결과는 알림으로 |
| **단계별 최적화** | 각 Step에 가장 적합한 모델 선택 | NSFW에는 경량 NudeNet, 캡션에는 강력한 BLIP-2 |
| **모델 교체 용이** | V1→V2 전환 시 VTON Step만 추가 | 기존 Pipeline 수정 최소화 |
| **디버깅 용이** | 어느 Step에서 오류 발생했는지 추적 가능 | 로그에 Step별 결과 기록 |

### 7.2 서비스 요구와의 관련성

| 서비스 요구 | 멀티스텝 적용 방식 |
|------------|------------------|
| **빠른 응답 (UX)** | 어뷰징 체크(75ms)만 동기, 나머지는 비동기 |
| **비용 효율** | Step별 과금 → 불필요한 작업 조기 중단 |
| **다양한 이미지 지원** | Step 6.1에서 분류 후 유형별 분기 처리 |
| **정확한 검색** | 멀티모달 임베딩(이미지+텍스트) 조합 |
| **가상 착용 제공** | Pipeline 5를 독립 모듈로 추가 |

### 7.3 결론

본 서비스는 **복잡한 이미지 처리 + 자연어 기반 추천 + 이미지 생성**이 결합된 서비스로, **멀티스텝 파이프라인 도입이 필수적**입니다.

단일 모델 호출로는:
- ❌ 어뷰징 이미지 필터링 불가
- ❌ 착용샷→정면화 변환 불가
- ❌ 벡터 검색 + LLM 조합의 분리 불가
- ❌ 비동기 UX 제공 불가

멀티스텝 도입으로:
- ✅ 8단계 파이프라인으로 복잡한 작업 체계화
- ✅ 각 단계별 최적 모델/도구 적용
- ✅ 비용 최적화 및 Early Exit 구현
- ✅ 버전별(V1/V2/V3) 점진적 기능 확장 용이

---