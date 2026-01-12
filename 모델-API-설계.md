
## 서비스 소개

### 1. 디지털 옷장 등록 (이미지 검증 + AI 분석)

본 서비스는 사용자가 옷 사진을 업로드하면 AI가 자동으로 분석하여 디지털 옷장을 구축합니다. 하지만, 업로드된 이미지가 실제로 패션 아이템인지, 중복된 옷은 아닌지, 품질이 적절한지를 일일이 판단하기는 어렵습니다. 저희는 이를 'AI에게' 맡기기로 했습니다.

AI 모델은 다음과 같은 역할을 수행합니다:
- 업로드된 이미지가 패션 아이템인지 검증 (어뷰징 체크)
- 중복 이미지 및 유사한 옷 감지 (해시 + 벡터 유사도)
- NSFW 콘텐츠 및 품질 불량 이미지 필터링
- 배경 제거 후 카테고리, 색상, 소재, 스타일 자동 분석
- 분석 결과를 BE로 전달 → 사용자가 수정 가능한 UI 제공 (FE)
- 비동기 처리(Callback)로 사용자 경험을 방해하지 않음

[[1️⃣ 이미지 어뷰징 체크 API 설계](#21-이미지-어뷰징-체크-api)]

[[2️⃣ 이미지 분석 API 설계 (Callback)](#22-이미지-분석-api-callback)] 

---

### 2. 자연어 기반 코디 추천

본 서비스의 코디 추천은 단순한 카테고리 매칭이 아닙니다. 저희는 사용자의 자연어 요청을 이해하고, 개인 옷장에서 TPO(시간/장소/상황)에 맞는 코디를 추천하는 AI 시스템을 설계했습니다.

AI 모델은 다음과 같은 방식으로 동작합니다:
- 사용자가 자연어로 코디 요청 입력 (예: "내일 면접인데 깔끔한 코디 추천해줘")
- LLM(Qwen-2.5-14B)이 요청 의도를 파싱하여 TPO, 스타일, 시즌 추출
- 벡터DB(Qdrant)에서 사용자 옷장 내 적합한 아이템 검색
- LLM이 검색된 아이템으로 코디 조합 생성 및 평가
- 상위 3개 코디를 BE로 전달 → 코디 이미지와 함께 UI 표시 (FE)
- 옷이 부족한 경우 대체 아이템으로 구성 후 안내 메시지 제공

**[[4️⃣ 코디 추천 API 설계](#25-코디-추천-api)

---

### 3. 스타일 기반 쇼핑 검색

본 서비스는 단순한 상품 검색을 넘어, 사용자가 원하는 스타일에 맞는 코디 조합을 외부 쇼핑몰 상품으로 추천합니다. 저희는 자연어 검색어를 이해하고, 가격/브랜드 필터를 자동 추출하여 맞춤형 쇼핑 코디를 제안하는 AI 시스템을 설계했습니다.

AI 모델은 다음과 같은 방식으로 동작합니다:
- 사용자가 자연어로 쇼핑 검색 입력 (예: "3만원 이하 Y2K 크롭탑 코디")
- LLM이 검색어에서 스타일 키워드와 필터 조건(가격, 브랜드) 자동 파싱
- 벡터DB에서 사전 크롤링된 상품 중 적합한 아이템 검색
- LLM이 검색된 상품으로 코디 조합 생성
- 상위 3개 코디를 외부 구매 링크와 함께 BE로 전달 → UI 표시 (FE)
- 검색 결과가 없는 경우 빈 배열 반환 (에러가 아닌 정상 응답)

** [[5️⃣ 쇼핑 검색 API 설계](https://claude.ai/chat/2a2ad4c8-3d24-411a-89ba-0e9dec0565d5#26-%EC%87%BC%ED%95%91-%EA%B2%80%EC%83%89-api)](#26-쇼핑-검색-api)

---

### 4. 옷장 벡터 관리 (임베딩 저장/삭제)

본 서비스의 코디 추천과 검색은 벡터 유사도 기반으로 동작합니다. 사용자가 옷을 등록하거나 수정할 때마다 해당 아이템의 임베딩을 생성하여 벡터DB에 저장해야 하며, 삭제 시에는 벡터DB에서도 함께 제거해야 합니다.

AI 모델은 다음과 같은 방식으로 동작합니다:
- 사용자가 옷 정보를 최종 확정하면 BE가 임베딩 저장 API 호출
- 메타데이터(카테고리, 색상, 소재, 스타일)를 조합하여 캡션 텍스트 생성
- sentence-transformers로 캡션을 768차원 벡터로 변환
- Qdrant에 벡터와 메타데이터를 함께 저장 (upsert 방식)
- 사용자가 옷을 삭제하면 BE가 삭제 API 호출 → Qdrant에서 벡터 제거
- RDB와 벡터DB 간 데이터 일관성 유지

**➡️ [[6️⃣ 임베딩 저장 API 설계](https://claude.ai/chat/2a2ad4c8-3d24-411a-89ba-0e9dec0565d5#23-%EC%9E%84%EB%B2%A0%EB%94%A9-%EC%A0%80%EC%9E%A5-api)](#23-임베딩-저장-api)**

**➡️ [[7️⃣ 아이템 삭제 API 설계](https://claude.ai/chat/2a2ad4c8-3d24-411a-89ba-0e9dec0565d5#24-%EC%95%84%EC%9D%B4%ED%85%9C-%EC%82%AD%EC%A0%9C-api)](#24-아이템-삭제-api)**

---

## 1. API 엔드포인트 목록

### 1.1 전체 API 목록

| 분류 | Method | Endpoint | 설명 | 처리 방식 |
|------|:------:|----------|------|:---------:|
| 이미지 검증 | POST | `/v1/wardrobe/validate` | 이미지 어뷰징 체크 | 동기 |
| 이미지 분석 | POST | `/v1/wardrobe/analyze` | 배경 제거 + AI 분석 | 비동기 (Callback) |
| 임베딩 저장 | POST | `/v1/wardrobe/embedding` | 벡터 생성 및 Qdrant 저장 | 동기 |
| 아이템 삭제 | DELETE | `/v1/wardrobe/{itemId}` | Qdrant에서 벡터 삭제 | 동기 |
| 코디 추천 | POST | `/v1/outfit/recommend` | 내 옷장 기반 코디 추천 | 동기 |
| 쇼핑 검색 | POST | `/v1/shopping/search` | 커머스 상품 코디 검색 | 동기 |

### 1.2 설계 목적

AI 모델을 서비스에 통합하려면 외부 또는 다른 모듈에서 모델 기능을 안정적으로 호출할 수 있는 인터페이스가 필요하다. 잘 정의된 API는 서비스 구성 요소 간 경계를 명확히 하고, 모델을 다른 부분과 분리(decouple)하여 개발 및 배포를 용이하게 한다.

| 설계 목적 | 설명 |
|-----------|------|
| **서비스 분리** | Spring Backend와 AI Service(FastAPI)를 독립적으로 개발/배포 |
| **책임 분리** | AI 모델 호출 로직을 AI 서비스에 캡슐화하여 Backend 코드 단순화 |
| **확장성** | 모델 교체, 버전 업그레이드 시 API 인터페이스만 유지하면 클라이언트 영향 최소화 |
| **협업 효율** | 명확한 인터페이스 정의로 프론트엔드, 백엔드, AI 팀 간 병렬 개발 가능 |

### 1.3 기본 설정

| 항목 | 값 |
|------|-----|
| Base URL | `https://api-ai.{domain}.com/v1` |
| 프로토콜 | HTTPS |
| 데이터 형식 | JSON |
| 인코딩 | UTF-8 |
| 인증 | API Key (Header: `X-API-Key`) |

---

## 2. API 상세 설명

---

### 2.1 이미지 어뷰징 체크 API

#### 개요

| 항목 | 내용 |
|------|------|
| Endpoint | `/v1/wardrobe/validate` |
| Method | `POST` |
| 설명 | 업로드된 이미지의 유효성 검증 (포맷, 중복, NSFW, 품질 등) |
| 처리 방식 | 동기 (~1-2초) |

#### 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Spring Backend
    participant AI as AI Service
    participant S3 as S3 Storage
    participant Qdrant as Qdrant

    FE->>BE: 이미지 업로드 요청
    BE->>S3: 원본 이미지 임시 저장
    S3-->>BE: 이미지 URL 반환
    BE->>AI: POST /v1/wardrobe/validate
    
    AI->>AI: 1. 메타데이터 검증 (포맷, 크기)
    AI->>Qdrant: 2a. L1 해시 중복 체크
    Qdrant-->>AI: 중복 여부
    AI->>Qdrant: 2b. L2 벡터 유사도 체크
    Qdrant-->>AI: 유사 아이템 여부
    AI->>AI: 3. 패션 아이템 분류
    AI->>AI: 4. NSFW 검사
    AI->>AI: 5. 이미지 품질 검사
    
    AI-->>BE: 검증 결과 (taskId + 통과/실패 목록)
    BE-->>FE: 결과 표시
```

#### URL 호출 예시

```bash
curl -X POST https://api-ai.example.com/v1/wardrobe/validate \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "user_id": "user_12345",
    "images": [
      "https://s3.example.com/temp/image1.jpg",
      "https://s3.example.com/temp/image2.jpg"
    ]
  }'
```

#### Request

```json
{
  "user_id": "user_12345",
  "images": [
    "https://s3.example.com/temp/image1.jpg",
    "https://s3.example.com/temp/image2.jpg"
  ]
}
```

| 필드 | 타입 | 필수 | 설명 | 제약조건 |
|------|------|:----:|------|----------|
| `user_id` | string | ✅ | 사용자 고유 식별자 | UUID 형식 |
| `images` | string[] | ✅ | 검증할 이미지 URL 목록 | 최대 10개 |

#### Response (200 OK)

```json
{
  "success": true,
  "task_id": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
  "processing_time_ms": 1200,
  "validation_summary": {
    "total": 10,
    "passed": 7,
    "failed": 3
  },
  "validation_results": [
    {
      "origin_url": "https://s3.example.com/temp/image1.jpg",
      "status": "PASSED",
      "checks": {
        "metadata": "PASS",
        "duplicate_l1": "PASS",
        "duplicate_l2": "PASS",
        "fashion_item": "PASS",
        "nsfw": "PASS",
        "quality": "PASS"
      }
    },
    {
      "origin_url": "https://s3.example.com/temp/image2.jpg",
      "status": "FAILED",
      "failed_at": "duplicate_l2",
      "error": {
        "code": "SIMILAR_ITEM",
        "detail": "Similar clothing item already exists",
        "similar_to": "cloth_abc123",
        "similarity": 0.97
      }
    }
  ]
}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| `success` | boolean | 요청 처리 성공 여부 |
| `task_id` | string | 작업 식별자 (ULID), 후속 분석에 사용 |
| `processing_time_ms` | number | 처리 소요 시간 (밀리초) |
| `validation_summary.total` | number | 전체 이미지 수 |
| `validation_summary.passed` | number | 통과한 이미지 수 |
| `validation_summary.failed` | number | 실패한 이미지 수 |
| `validation_results[].origin_url` | string | 원본 이미지 URL |
| `validation_results[].status` | string | `PASSED` 또는 `FAILED` |
| `validation_results[].checks` | object | 각 검증 단계 결과 |
| `validation_results[].failed_at` | string | 실패한 검증 단계 (실패 시) |
| `validation_results[].error` | object | 에러 상세 정보 (실패 시) |

#### 에러 코드

| Step | 코드 | HTTP | 설명 |
|:----:|------|:----:|------|
| 1 | `INVALID_FORMAT` | 400 | 지원하지 않는 이미지 포맷 |
| 1 | `FILE_TOO_LARGE` | 400 | 파일 크기 10MB 초과 |
| 2a | `EXACT_DUPLICATE` | 422 | 완전 동일한 이미지 존재 |
| 2b | `SIMILAR_ITEM` | 422 | 유사한 옷 존재 (similarity ≥ 0.95) |
| 3 | `NOT_FASHION` | 422 | 패션 아이템이 아님 |
| 4 | `NSFW_DETECTED` | 422 | 부적절한 콘텐츠 감지 |
| 5 | `TOO_BLURRY` | 422 | 이미지 품질 불량 (흐림) |
| - | `ALL_VALIDATION_FAILED` | 422 | 모든 이미지 검증 실패 |

---

### 2.2 이미지 분석 API (Callback)

#### 개요

| 항목 | 내용 |
|------|------|
| Endpoint | `/v1/wardrobe/analyze` |
| Method | `POST` |
| 설명 | 어뷰징 통과 이미지의 배경 제거 및 AI 분석, 완료 시 Callback |
| 처리 방식 | 비동기 (Callback) |

#### 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant BE as Spring Backend
    participant AI as AI Service
    participant GPU as GPU Worker (RunPod)
    participant S3 as S3 Storage

    BE->>AI: POST /v1/wardrobe/analyze (callback_url 포함)
    AI-->>BE: 202 Accepted (task_id)
    
    Note over AI,GPU: 백그라운드 처리 시작
    
    loop 각 이미지에 대해
        AI->>GPU: 배경 제거 요청 (rembg)
        GPU-->>AI: 배경 제거된 이미지
        AI->>S3: 처리된 이미지 저장
        
        AI->>GPU: BLIP-2 이미지 분석
        GPU-->>AI: 카테고리, 색상, 소재, 스타일태그, 캡션
    end
    
    AI->>BE: POST callback_url (분석 결과)
    BE-->>AI: 200 OK
```

#### URL 호출 예시

```bash
curl -X POST https://api-ai.example.com/v1/wardrobe/analyze \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "task_id": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
    "user_id": "user_12345",
    "callback_url": "https://api.example.com/callback/wardrobe/analyze",
    "images": [
      {
        "origin_url": "https://s3.example.com/temp/image1.jpg",
        "upload_url": "https://s3.example.com/uploads/user_12345/image1.jpg"
      }
    ]
  }'
```

#### Request

```json
{
  "task_id": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
  "user_id": "user_12345",
  "callback_url": "https://api.example.com/callback/wardrobe/analyze",
  "images": [
    {
      "origin_url": "https://s3.example.com/temp/image1.jpg",
      "upload_url": "https://s3.example.com/uploads/user_12345/image1.jpg"
    },
    {
      "origin_url": "https://s3.example.com/temp/image2.jpg",
      "upload_url": "https://s3.example.com/uploads/user_12345/image2.jpg"
    }
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| `task_id` | string | ✅ | validate에서 반환된 작업 ID |
| `user_id` | string | ✅ | 사용자 고유 식별자 |
| `callback_url` | string | ✅ | 분석 완료 시 결과를 전달받을 URL |
| `images` | array | ✅ | 분석할 이미지 목록 (통과된 것만) |
| `images[].origin_url` | string | ✅ | 원본 이미지 URL |
| `images[].upload_url` | string | ✅ | S3 업로드된 이미지 URL |

#### Response (202 Accepted)

```json
{
  "task_id": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
  "status": "PROCESSING",
  "queued": 7,
  "message": "Analysis started for 7 images"
}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| `task_id` | string | 작업 식별자 |
| `status` | string | 작업 상태 (`PROCESSING`) |
| `queued` | number | 대기 중인 이미지 수 |
| `message` | string | 상태 메시지 |

#### Callback Request (AI → Spring Backend)

분석이 완료되면 AI 서비스가 `callback_url`로 POST 요청을 보냅니다.

**성공 시:**

```json
{
  "task_id": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
  "status": "COMPLETED",
  "results": [
    {
      "origin_url": "https://s3.example.com/temp/image1.jpg",
      "status": "COMPLETED",
      "data": {
        "cloth_id": "cloth_a1b2c3",
        "images": {
          "processed_url": "https://s3.example.com/processed/user_12345/cloth_a1b2c3.png"
        },
        "attributes": {
          "category": "상의",
          "color": "빨강",
          "material": "니트",
          "style_tags": ["캐주얼", "따뜻한"]
        },
        "caption": "빨간색 라운드넥 니트 스웨터, 캐주얼한 느낌"
      }
    }
  ]
}
```

**실패 시:**

```json
{
  "task_id": "01ARZ3NDEKTSV4RRFFQ69G5FAV",
  "status": "FAILED",
  "error": {
    "code": "ANALYSIS_FAILED",
    "detail": "이미지 분석 중 오류가 발생했습니다"
  },
  "results": [
    {
      "origin_url": "https://s3.example.com/temp/image1.jpg",
      "status": "FAILED",
      "error": {
        "code": "BACKGROUND_REMOVAL_FAILED",
        "detail": "배경 제거 처리 중 오류가 발생했습니다"
      }
    }
  ]
}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| `task_id` | string | 작업 식별자 |
| `status` | string | `COMPLETED`, `PARTIAL`, `FAILED` |
| `results` | array | 각 이미지별 분석 결과 |
| `results[].status` | string | 개별 이미지 상태 |
| `results[].data.cloth_id` | string | 생성된 옷 ID |
| `results[].data.images.processed_url` | string | 배경 제거된 이미지 URL |
| `results[].data.attributes` | object | AI 분석 결과 (카테고리, 색상 등) |
| `results[].data.caption` | string | AI 생성 캡션 |

#### 에러 코드

| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_TASK_ID` | 400 | 유효하지 않은 task_id |
| `INVALID_CALLBACK_URL` | 400 | 유효하지 않은 callback_url |
| `TASK_NOT_FOUND` | 404 | 존재하지 않는 task_id |
| `ALREADY_PROCESSING` | 409 | 이미 처리 중인 작업 |
| `NO_VALID_IMAGES` | 422 | 분석할 이미지 없음 |

---

### 2.3 임베딩 저장 API

#### 개요

| 항목 | 내용 |
|------|------|
| Endpoint | `/v1/wardrobe/embedding` |
| Method | `POST` |
| 설명 | 최종 메타데이터로 캡션 생성 → 임베딩 → Qdrant 저장 |
| 처리 방식 | 동기 (~200ms) |

#### 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant BE as Spring Backend
    participant AI as AI Service
    participant EMB as Embedding Model
    participant Qdrant as Qdrant

    BE->>AI: POST /v1/wardrobe/embedding
    
    AI->>AI: 메타데이터 → 캡션 조합
    Note over AI: "빨강 니트 상의 캐주얼 따뜻한"
    
    AI->>EMB: 캡션 텍스트 임베딩 요청
    EMB-->>AI: 768차원 벡터 반환
    
    AI->>Qdrant: upsert (item_id, vector, payload)
    Qdrant-->>AI: 저장 완료
    
    AI-->>BE: 200 OK (caption, indexed: true)
```

#### URL 호출 예시

```bash
curl -X POST https://api-ai.example.com/v1/wardrobe/embedding \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "user_id": "user_12345",
    "item_id": "cloth_a1b2c3",
    "image_url": "https://s3.example.com/processed/user_12345/cloth_a1b2c3.png",
    "metadata": {
      "category": "상의",
      "color": "빨강",
      "material": "니트",
      "style_tags": ["캐주얼", "따뜻한"]
    }
  }'
```

#### Request

```json
{
  "user_id": "user_12345",
  "item_id": "cloth_a1b2c3",
  "image_url": "https://s3.example.com/processed/user_12345/cloth_a1b2c3.png",
  "metadata": {
    "category": "상의",
    "color": "빨강",
    "material": "니트",
    "style_tags": ["캐주얼", "따뜻한"]
  }
}
```

| 필드 | 타입 | 필수 | 설명 | 제약조건 |
|------|------|:----:|------|----------|
| `user_id` | string | ✅ | 사용자 고유 식별자 | UUID 형식 |
| `item_id` | string | ✅ | 아이템 고유 식별자 | RDB에서 생성된 ID |
| `image_url` | string | ✅ | 처리된 이미지 URL | S3 URL |
| `metadata` | object | ✅ | 옷 메타데이터 | - |
| `metadata.category` | string | ✅ | 카테고리 | 상의, 하의, 아우터, 원피스, 신발, 악세사리 |
| `metadata.color` | string | ✅ | 주요 색상 | - |
| `metadata.material` | string | ✅ | 소재 | - |
| `metadata.style_tags` | string[] | ✅ | 스타일 태그 | 최대 5개 |

#### Response (200 OK)

```json
{
  "item_id": "cloth_a1b2c3",
  "caption": "빨강 니트 상의 캐주얼 따뜻한",
  "indexed": true
}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| `item_id` | string | 저장된 아이템 ID |
| `caption` | string | 생성된 캡션 텍스트 |
| `indexed` | boolean | Qdrant 저장 성공 여부 |

#### 에러 코드

| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | 필수 필드 누락, JSON 파싱 실패 |
| `INVALID_METADATA` | 400 | 메타데이터 형식 오류 |
| `INVALID_CATEGORY` | 400 | 지원하지 않는 카테고리 |
| `USER_NOT_FOUND` | 404 | 존재하지 않는 user_id |
| `EMBEDDING_ERROR` | 500 | 임베딩 생성 실패 |
| `VECTOR_STORE_ERROR` | 500 | Qdrant 저장 실패 |
| `SERVICE_UNAVAILABLE` | 503 | Qdrant 장애 |

---

### 2.4 아이템 삭제 API

#### 개요

| 항목 | 내용 |
|------|------|
| Endpoint | `/v1/wardrobe/{itemId}` |
| Method | `DELETE` |
| 설명 | Qdrant 벡터DB에서 아이템 삭제 |
| 처리 방식 | 동기 (~50ms) |

#### 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant BE as Spring Backend
    participant AI as AI Service
    participant Qdrant as Qdrant

    BE->>AI: DELETE /v1/wardrobe/{itemId}?user_id=xxx
    
    AI->>Qdrant: 소유권 확인 (user_id 매칭)
    Qdrant-->>AI: 아이템 정보
    
    alt 소유권 확인 성공
        AI->>Qdrant: delete point (item_id)
        Qdrant-->>AI: 삭제 완료
        AI-->>BE: 200 OK (deleted: true)
    else 소유권 없음
        AI-->>BE: 403 Forbidden
    else 아이템 없음
        AI-->>BE: 404 Not Found
    end
```

#### URL 호출 예시

```bash
curl -X DELETE "https://api-ai.example.com/v1/wardrobe/cloth_a1b2c3?user_id=user_12345" \
  -H "X-API-Key: your-api-key"
```

#### Request

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:----:|------|
| `itemId` | path | string | ✅ | 삭제할 아이템 ID |
| `user_id` | query | string | ✅ | 사용자 식별자 (소유권 확인) |

#### Response (200 OK)

```json
{
  "item_id": "cloth_a1b2c3",
  "deleted": true
}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| `item_id` | string | 삭제된 아이템 ID |
| `deleted` | boolean | 삭제 성공 여부 |

#### 에러 코드

| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | user_id 누락 |
| `FORBIDDEN` | 403 | 다른 사용자의 아이템 삭제 시도 |
| `ITEM_NOT_FOUND` | 404 | 존재하지 않는 item_id |
| `VECTOR_DELETE_ERROR` | 500 | Qdrant 삭제 실패 |
| `SERVICE_UNAVAILABLE` | 503 | Qdrant 장애 |

---

### 2.5 코디 추천 API

#### 개요

| 항목 | 내용 |
|------|------|
| Endpoint | `/v1/outfit/recommend` |
| Method | `POST` |
| 설명 | 자연어 요청 분석 → 내 옷장에서 코디 조합 추천 |
| 처리 방식 | 동기 (5~15초) |

#### 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Spring Backend
    participant AI as AI Service
    participant LLM as Qwen-2.5-14B
    participant EMB as Embedding Model
    participant Qdrant as Qdrant

    FE->>BE: 코디 추천 요청
    BE->>AI: POST /v1/outfit/recommend
    
    AI->>LLM: 1. 의도 파싱 (query → search_queries)
    LLM-->>AI: TPO, 스타일, 카테고리별 검색어
    
    loop 카테고리별 검색
        AI->>EMB: 2. 검색어 임베딩
        EMB-->>AI: 768차원 벡터
        AI->>Qdrant: 3. 벡터 유사도 검색 (user_id 필터)
        Qdrant-->>AI: 후보 아이템 목록
    end
    
    AI->>LLM: 4. 코디 조합 생성 및 평가
    LLM-->>AI: 상위 3개 코디 선정
    
    AI->>AI: 5. 코디 이미지 합성 (선택적)
    
    AI-->>BE: 코디 결과 반환
    BE->>BE: item_id로 RDB 조회 (상세 정보)
    BE-->>FE: 최종 결과 표시
```

#### URL 호출 예시

```bash
curl -X POST https://api-ai.example.com/v1/outfit/recommend \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "user_id": "user_12345",
    "query": "내일 면접인데 깔끔하면서 너무 딱딱하지 않은 코디 추천해줘",
    "session_id": null,
    "weather": null
  }'
```

#### Request

```json
{
  "user_id": "user_12345",
  "query": "내일 면접인데 깔끔하면서 너무 딱딱하지 않은 코디 추천해줘",
  "session_id": null,
  "weather": {
    "temperature": 15,
    "condition": "sunny"
  }
}
```

| 필드 | 타입 | 필수 | 설명 | 제약조건 |
|------|------|:----:|------|----------|
| `user_id` | string | ✅ | 사용자 고유 식별자 | UUID 형식 |
| `query` | string | ✅ | 자연어 코디 요청 | 최소 2자, 최대 500자 |
| `session_id` | string \| null | ❌ | 멀티턴 대화 세션 ID | V2에서 활성화 |
| `weather` | object \| null | ❌ | 날씨 정보 | V2에서 활성화 |
| `weather.temperature` | number | ❌ | 기온 (섭씨) | -50 ~ 50 |
| `weather.condition` | string | ❌ | 날씨 상태 | sunny, cloudy, rainy, snowy |

#### Response (200 OK)

```json
{
  "query_summary": "면접에 어울리는 세미포멀 코디입니다",
  "result_message": null,
  "outfits": [
    {
      "outfit_id": "outfit_001",
      "items": [
        { "item_id": "cloth_123" },
        { "item_id": "cloth_456" },
        { "item_id": "cloth_789" }
      ],
      "image_url": "https://s3.example.com/outfits/outfit_001.png"
    },
    {
      "outfit_id": "outfit_002",
      "items": [
        { "item_id": "cloth_234" },
        { "item_id": "cloth_567" }
      ],
      "image_url": "https://s3.example.com/outfits/outfit_002.png"
    },
    {
      "outfit_id": "outfit_003",
      "items": [
        { "item_id": "cloth_345" },
        { "item_id": "cloth_678" },
        { "item_id": "cloth_901" }
      ],
      "image_url": "https://s3.example.com/outfits/outfit_003.png"
    }
  ],
  "session_id": null
}
```

#### Response - 부족 알림 (200 OK)

```json
{
  "query_summary": "면접에 어울리는 세미포멀 코디입니다",
  "result_message": "정장 바지가 없어서 캐주얼 슬랙스로 대체했어요",
  "outfits": [
    {
      "outfit_id": "outfit_001",
      "items": [
        { "item_id": "cloth_123" },
        { "item_id": "cloth_456" }
      ],
      "image_url": "https://s3.example.com/outfits/outfit_001.png"
    }
  ],
  "session_id": null
}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| `query_summary` | string | 사용자 요청 요약 (프론트엔드 표시용) |
| `result_message` | string \| null | 부족/대체 알림 메시지 (해당 시에만) |
| `outfits` | array | 추천 코디 목록 (최대 3개) |
| `outfits[].outfit_id` | string | 코디 고유 식별자 |
| `outfits[].items` | array | 코디 구성 아이템 (최대 8개) |
| `outfits[].items[].item_id` | string | 아이템 ID (RDB 참조용) |
| `outfits[].image_url` | string \| null | 코디 합성 이미지 URL |
| `session_id` | string \| null | 멀티턴 세션 ID (V1은 null) |

#### 에러 코드

| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | 필수 필드 누락, JSON 파싱 실패 |
| `INVALID_QUERY` | 400 | query가 비어있거나 너무 짧음 |
| `USER_NOT_FOUND` | 404 | 존재하지 않는 user_id |
| `EMPTY_WARDROBE` | 422 | 옷장에 등록된 옷 없음 |
| `INSUFFICIENT_ITEMS` | 422 | 코디 구성 불가 (아이템 부족) |
| `NO_MATCHING_ITEMS` | 422 | 조건에 맞는 옷 없음 |
| `LLM_ERROR` | 500 | Qwen 호출 실패 |
| `EMBEDDING_ERROR` | 500 | 임베딩 생성 실패 |
| `VECTOR_SEARCH_ERROR` | 500 | Qdrant 검색 실패 |
| `IMAGE_GENERATION_ERROR` | 500 | 코디 이미지 합성 실패 |
| `SERVICE_UNAVAILABLE` | 503 | 외부 의존성 장애 |

---

### 2.6 쇼핑 검색 API

#### 개요

| 항목 | 내용 |
|------|------|
| Endpoint | `/v1/shopping/search` |
| Method | `POST` |
| 설명 | 자연어 검색어 분석 → 커머스 상품으로 코디 조합 추천 |
| 처리 방식 | 동기 (3~10초) |

#### 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Spring Backend
    participant AI as AI Service
    participant LLM as Qwen-2.5-14B
    participant EMB as Embedding Model
    participant Qdrant as Qdrant

    FE->>BE: 쇼핑 검색 요청
    BE->>AI: POST /v1/shopping/search
    
    AI->>LLM: 1. 쿼리 파싱 (자연어 → 필터 추출)
    Note over LLM: "3만원 이하 무신사 크롭탑"<br/>→ price_max: 30000, brand: 무신사
    LLM-->>AI: 검색 쿼리 + 필터 조건
    
    AI->>EMB: 2. 검색어 임베딩
    EMB-->>AI: 768차원 벡터
    
    AI->>Qdrant: 3. 상품 벡터 검색 (products 컬렉션)
    Qdrant-->>AI: 후보 상품 목록
    
    AI->>LLM: 4. 코디 조합 생성
    LLM-->>AI: 상위 3개 코디 선정
    
    AI-->>BE: 코디 결과 반환 (상품 정보 + 링크)
    BE-->>FE: 결과 표시
```

#### URL 호출 예시

```bash
curl -X POST https://api-ai.example.com/v1/shopping/search \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "user_id": "user_12345",
    "query": "3만원 이하 Y2K 감성 크롭탑 코디",
    "session_id": null
  }'
```

#### Request

```json
{
  "user_id": "user_12345",
  "query": "3만원 이하 Y2K 감성 크롭탑 코디",
  "session_id": null
}
```

| 필드 | 타입 | 필수 | 설명 | 제약조건 |
|------|------|:----:|------|----------|
| `user_id` | string | ✅ | 사용자 고유 식별자 | UUID 형식 |
| `query` | string | ✅ | 자연어 검색어 (필터 포함 가능) | 최소 2자, 최대 500자 |
| `session_id` | string \| null | ❌ | 멀티턴 대화 세션 ID | V2에서 활성화 |

**참고**: 가격, 브랜드, 카테고리 등의 필터는 자연어 쿼리에서 LLM이 자동 파싱한다.

#### Response (200 OK)

```json
{
  "query_summary": "Y2K 감성의 크롭탑 코디입니다 (3만원 이하)",
  "outfits": [
    {
      "outfit_id": "outfit_s001",
      "items": [
        {
          "product_id": "prod_001",
          "title": "Y2K 빈티지 크롭탑",
          "brand": "무신사스탠다드",
          "price": 29000,
          "image_url": "https://image.musinsa.com/images/goods_img/001.jpg",
          "link": "https://www.musinsa.com/app/goods/001",
          "source": "musinsa",
          "category": "상의"
        },
        {
          "product_id": "prod_002",
          "title": "로우라이즈 와이드 데님",
          "brand": "무신사스탠다드",
          "price": 45000,
          "image_url": "https://image.musinsa.com/images/goods_img/002.jpg",
          "link": "https://www.musinsa.com/app/goods/002",
          "source": "musinsa",
          "category": "하의"
        },
        {
          "product_id": "prod_003",
          "title": "청키 스니커즈",
          "brand": "FILA",
          "price": 89000,
          "image_url": "https://image.musinsa.com/images/goods_img/003.jpg",
          "link": "https://www.musinsa.com/app/goods/003",
          "source": "musinsa",
          "category": "신발"
        }
      ]
    },
    {
      "outfit_id": "outfit_s002",
      "items": [
        {
          "product_id": "prod_004",
          "title": "레트로 프린팅 크롭티",
          "brand": null,
          "price": 19000,
          "image_url": "https://shop-phinf.pstatic.net/004.jpg",
          "link": "https://smartstore.naver.com/store/products/004",
          "source": "naver",
          "category": "상의"
        },
        {
          "product_id": "prod_005",
          "title": "카고 미니스커트",
          "brand": "ZARA",
          "price": 59000,
          "image_url": "https://shop-phinf.pstatic.net/005.jpg",
          "link": "https://smartstore.naver.com/store/products/005",
          "source": "naver",
          "category": "하의"
        }
      ]
    }
  ],
  "session_id": null
}
```

#### Response - 검색 결과 없음 (200 OK)

```json
{
  "query_summary": "검색 결과가 없습니다",
  "outfits": [],
  "session_id": null
}
```

| 필드 | 타입 | 설명 |
|------|------|------|
| `query_summary` | string | 검색 요약 (프론트엔드 표시용) |
| `outfits` | array | 추천 코디 목록 (최대 3개, 코디당 최대 8개 아이템) |
| `outfits[].outfit_id` | string | 코디 고유 식별자 |
| `outfits[].items` | array | 코디 구성 상품 |
| `outfits[].items[].product_id` | string | 상품 고유 식별자 |
| `outfits[].items[].title` | string | 상품명 |
| `outfits[].items[].brand` | string \| null | 브랜드명 |
| `outfits[].items[].price` | number | 가격 (원) |
| `outfits[].items[].image_url` | string | 상품 이미지 URL |
| `outfits[].items[].link` | string | 외부 쇼핑몰 구매 링크 |
| `outfits[].items[].source` | string | 출처 (musinsa, naver 등) |
| `outfits[].items[].category` | string | 카테고리 |
| `session_id` | string \| null | 멀티턴 세션 ID (V1은 null) |

#### 에러 코드

| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | 필수 필드 누락, JSON 파싱 실패 |
| `INVALID_QUERY` | 400 | query가 비어있거나 너무 짧음 |
| `USER_NOT_FOUND` | 404 | 존재하지 않는 user_id |
| `INSUFFICIENT_PRODUCTS` | 422 | 코디 구성할 상품 부족 |
| `LLM_ERROR` | 500 | Qwen 호출 실패 |
| `EMBEDDING_ERROR` | 500 | 임베딩 생성 실패 |
| `VECTOR_SEARCH_ERROR` | 500 | Qdrant 검색 실패 |
| `SERVICE_UNAVAILABLE` | 503 | 외부 의존성 장애 |

---

## 3. 통신 방식별 API 설계 비교

### 3.1 개요

AI 모델 추론은 수 초에서 수십 초가 소요될 수 있어, 통신 방식 선택이 중요하다.

| 방식 | 설명 | 적합한 경우 |
|------|------|-------------|
| **동기 (Sync)** | 요청 후 응답까지 대기 | 짧은 처리 시간 (~수 초) |
| **Polling** | 클라이언트가 주기적으로 상태 조회 | 긴 처리 시간, 단순 구현 |
| **Webhook (Callback)** | 서버가 완료 시 클라이언트에 알림 | 긴 처리 시간, 실시간성 필요 |
| **하이브리드** | 상황에 따라 혼합 사용 | 다양한 처리 시간 |

### 3.2 Polling 방식

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Worker

    Client->>Server: POST /start-task
    Server->>Worker: 작업 큐에 추가
    Server-->>Client: 202 Accepted (task_id)
    
    loop 5초 간격
        Client->>Server: GET /tasks/{task_id}
        alt 처리 중
            Server-->>Client: status: PROCESSING
        else 완료
            Server-->>Client: status: COMPLETED + result
        end
    end
```

#### 장점

| 장점 | 설명 |
|------|------|
| 구현 단순 | 클라이언트가 HTTP GET만 반복 |
| 방화벽 친화적 | 단방향 통신 (Client → Server) |
| 상태 확인 용이 | 언제든 진행률 조회 가능 |
| 연결 유지 불필요 | 네트워크 끊김에 강함 |

#### 단점

| 단점 | 설명 |
|------|------|
| 불필요한 요청 | 완료 전까지 반복 호출 |
| 지연 발생 | Polling 간격만큼 지연 |
| 서버 부하 | 다수 클라이언트 시 부하 증가 |

#### 적용 API

현재 V1에서는 Polling 방식 미적용. Callback 방식으로 대체.

### 3.3 Webhook (Callback) 방식

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Worker

    Client->>Server: POST /start-task (callback_url 포함)
    Server->>Worker: 작업 큐에 추가
    Server-->>Client: 202 Accepted (task_id)
    
    Note over Worker: 백그라운드 처리 중...
    
    Worker->>Client: POST callback_url (result)
    Client-->>Worker: 200 OK
```

#### 장점

| 장점 | 설명 |
|------|------|
| 즉시 알림 | 완료 즉시 결과 전달 |
| 효율적 | 불필요한 Polling 없음 |
| 실시간성 | 최소 지연 |

#### 단점

| 단점 | 설명 |
|------|------|
| 클라이언트 엔드포인트 필요 | 콜백 받을 서버 필요 |
| 방화벽 이슈 | 역방향 호출 필요 |
| 실패 처리 복잡 | 콜백 실패 시 재시도 로직 필요 |

#### 적용 API

- `POST /v1/wardrobe/analyze` (이미지 분석)

### 3.4 하이브리드 방식

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Worker

    Client->>Server: POST /start-task
    Server->>Worker: 작업 큐에 추가
    Server-->>Client: 202 Accepted (task_id)
    
    par Polling (백업)
        loop 10초 간격
            Client->>Server: GET /tasks/{task_id}
            Server-->>Client: status
        end
    and Webhook (우선)
        Worker->>Client: POST callback_url (result)
        Client-->>Worker: 200 OK
    end
```

#### 장점

| 장점 | 설명 |
|------|------|
| 안정성 | Webhook 실패 시 Polling으로 백업 |
| 실시간성 | Webhook으로 즉시 알림 |
| 유연성 | 클라이언트 환경에 따라 선택 |

### 3.5 본 프로젝트 적용

| API | 방식 | 이유 |
|-----|------|------|
| `/v1/wardrobe/validate` | 동기 | 1~2초 소요, 즉시 결과 필요 |
| `/v1/wardrobe/analyze` | Callback | 수십 초~수 분 소요, 완료 시 즉시 알림 필요 |
| `/v1/wardrobe/embedding` | 동기 | ~200ms 소요 |
| `/v1/wardrobe/{itemId}` | 동기 | ~50ms 소요 |
| `/v1/outfit/recommend` | 동기 | 5~15초 소요, HTTP 타임아웃 내 처리 가능 |
| `/v1/shopping/search` | 동기 | 3~10초 소요, HTTP 타임아웃 내 처리 가능 |

---

## 4. 시스템 내 AI 서버의 위치와 역할

### 4.1 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Client (Mobile/Web)                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API Gateway / Load Balancer                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                    ┌──────────────────┴──────────────────┐
                    ▼                                      ▼
┌──────────────────────────────────┐    ┌──────────────────────────────────┐
│      Spring Backend              │    │      AI Service (FastAPI)        │
│      api.{domain}.com            │    │      api-ai.{domain}.com         │
│                                  │    │                                  │
│  • 사용자 인증/인가              │    │  • 이미지 검증 (어뷰징 체크)     │
│  • 비즈니스 로직                 │◀──▶│  • 이미지 분석 (배경제거, 캡셔닝)│
│  • RDB CRUD                      │    │  • 임베딩 생성/저장/삭제         │
│  • API 조율 (Orchestration)      │    │  • 코디 추천 (LLM + 벡터검색)    │
│                                  │    │  • 쇼핑 검색 (LLM + 벡터검색)    │
└──────────────────────────────────┘    └──────────────────────────────────┘
          │                                          │
          ▼                                          ▼
┌──────────────────────────────────┐    ┌──────────────────────────────────┐
│         PostgreSQL (RDB)         │    │           Qdrant (VectorDB)      │
│                                  │    │                                  │
│  • 사용자 정보                   │    │  • wardrobe 컬렉션 (개인 옷장)   │
│  • 옷 메타데이터                 │    │  • products 컬렉션 (상품 DB)     │
│  • 코디 히스토리                 │    │                                  │
└──────────────────────────────────┘    └──────────────────────────────────┘
                                                     │
                                                     ▼
                                        ┌──────────────────────────────────┐
                                        │       AI Models (RunPod GPU)     │
                                        │                                  │
                                        │  • Qwen-2.5-14B (의도파싱, 평가) │
                                        │  • BLIP-2 (이미지분석, 캡셔닝)   │
                                        │  • sentence-transformers (임베딩)│
                                        │  • rembg (배경제거)              │
                                        └──────────────────────────────────┘
```

### 4.2 AI 서버의 역할

| 역할 | 설명 | 관련 API |
|------|------|----------|
| **이미지 품질 게이트** | 부적절한 이미지 필터링 | `/v1/wardrobe/validate` |
| **이미지 프로세싱** | 배경 제거, AI 분석, 캡셔닝 | `/v1/wardrobe/analyze` |
| **벡터 관리** | 임베딩 생성, Qdrant CRUD | `/v1/wardrobe/embedding`, `DELETE` |
| **지능형 검색** | 자연어 → 벡터 검색 | `/v1/outfit/recommend`, `/v1/shopping/search` |
| **코디 추론** | LLM 기반 코디 조합/평가 | `/v1/outfit/recommend`, `/v1/shopping/search` |

### 4.3 책임 분리

| 구분 | Spring Backend | AI Service |
|------|----------------|------------|
| 데이터 저장 | RDB (PostgreSQL) | VectorDB (Qdrant) |
| 비즈니스 로직 | 사용자 관리, 주문, 결제 | AI 추론, 벡터 연산 |
| 인증/인가 | JWT, OAuth | API Key |
| 확장 전략 | 수평 확장 (Stateless) | GPU 스케일링 (RunPod) |

---

## 5. 연동 구조 요약 흐름

### 5.1 옷 등록 전체 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant FE as Frontend
    participant BE as Spring Backend
    participant AI as AI Service
    participant S3 as S3
    participant RDB as PostgreSQL
    participant VDB as Qdrant

    User->>FE: 옷 사진 업로드
    FE->>BE: 이미지 전송
    BE->>S3: 원본 이미지 저장
    S3-->>BE: 이미지 URL
    
    BE->>AI: POST /v1/wardrobe/validate
    AI-->>BE: 검증 결과 (task_id)
    
    alt 검증 통과
        BE->>AI: POST /v1/wardrobe/analyze (callback_url 포함)
        AI-->>BE: 202 Accepted
        
        Note over AI: 백그라운드 분석 처리...
        
        AI->>BE: POST callback_url (분석 완료)
        BE-->>AI: 200 OK
        
        BE->>FE: 분석 결과 (수정 가능)
        User->>FE: 메타데이터 확인/수정
        FE->>BE: 저장 요청
        
        BE->>RDB: 옷 정보 저장 (item_id 생성)
        BE->>AI: POST /v1/wardrobe/embedding
        AI->>VDB: 벡터 저장
        AI-->>BE: indexed: true
        
        BE-->>FE: 등록 완료
    else 검증 실패
        BE-->>FE: 에러 메시지
    end
```

### 5.2 코디 추천 전체 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant FE as Frontend
    participant BE as Spring Backend
    participant AI as AI Service
    participant RDB as PostgreSQL
    participant VDB as Qdrant

    User->>FE: "면접 코디 추천해줘"
    FE->>BE: 코디 요청
    BE->>AI: POST /v1/outfit/recommend
    
    AI->>AI: 의도 파싱 (Qwen)
    AI->>VDB: 벡터 검색 (user_id 필터)
    VDB-->>AI: 후보 아이템
    AI->>AI: 코디 조합/평가 (Qwen)
    AI-->>BE: 코디 결과 (item_id 목록)
    
    BE->>RDB: item_id로 상세 정보 조회
    RDB-->>BE: 옷 상세 정보
    
    BE-->>FE: 코디 + 옷 상세 정보
    FE-->>User: 코디 표시
```

### 5.3 쇼핑 검색 전체 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant FE as Frontend
    participant BE as Spring Backend
    participant AI as AI Service
    participant VDB as Qdrant

    User->>FE: "Y2K 크롭탑 코디"
    FE->>BE: 검색 요청
    BE->>AI: POST /v1/shopping/search
    
    AI->>AI: 쿼리 파싱 (Qwen)
    AI->>VDB: 상품 벡터 검색 (products)
    VDB-->>AI: 후보 상품
    AI->>AI: 코디 조합 (Qwen)
    AI-->>BE: 코디 결과 (상품 정보 + 링크)
    
    BE-->>FE: 코디 + 구매 링크
    FE-->>User: 결과 표시
```

---

## 6. AI API 설계 시 고려해야 할 사항

| 항목 | 고려 사항 | 개선 방향 및 대응 전략 |
|------|-----------|------------------------|
| **서비스 내 역할** | AI 서버는 추론 전용 마이크로서비스로, Spring Backend가 전체 요청 흐름을 제어함 | - AI 서비스 직접 호출 불가 (Backend 경유) ✅ <br> - 입력/출력 JSON 스키마 명확히 정의 ✅ <br> - 엔드포인트별 역할 분리 (검증/분석/추천) ✅ |
| **LLM 추론 지연** | Qwen-2.5-14B 의도 파싱 및 코디 평가 시 평균 3~10초 소요 | - 이미지 분석은 비동기 + Callback 처리 ✅ <br> - 코디 추천/쇼핑 검색은 동기 처리 (15초 내 응답) ✅ <br> - 단계별 타임아웃 설정 (LLM 10초, Qdrant 5초) ✅ |
| **동시 요청 처리** | RunPod GPU 리소스 제한으로 병렬 추론에 한계 있음 | - Uvicorn worker 수 조정 <br> - 이미지 분석은 큐 기반 순차 처리 ✅ <br> - Callback 재시도 로직 구현 ✅ <br> - 동일 쿼리 임베딩 캐시 적용 (V2) |
| **모델 로딩 시간** | RunPod 서버리스 GPU 콜드스타트 시 10~30초 지연 발생 | - 모델 preload (서버 시작 시 로딩) ✅ <br> - sentence-transformers CPU 상시 로딩 ✅ <br> - warm-up 엔드포인트 도입 (V2) |
| **API 경량화 및 표준화** | 추론 요청은 경량화하고, 응답 포맷은 일관되게 유지 필요 | - 입력 필드 최소화 (user_id, query 중심) ✅ <br> - 응답 JSON 스키마 표준화 ✅ <br> - 공통 에러 응답 포맷 정의 ✅ |
| **에러 처리 전략** | LLM/GPU/VectorDB 등 외부 의존성 장애 대응 필요 | - Graceful Degradation (이미지 합성 실패 → null) ✅ <br> - Retry with Backoff (RunPod 호출) <br> - 명확한 에러 코드 분류 (400/422/500/503) ✅ |
| **비용 최적화** | RunPod GPU 비용 + 학교 지원금 제약 | - sentence-transformers CPU 처리 (무료) ✅ <br> - BLIP-2, Qwen은 RunPod GPU (지원금) ✅ <br> - 불필요한 LLM 호출 최소화 ✅ |
| **보안** | 사용자 데이터 보호 및 무단 접근 방지 | - API Key 인증 (X-API-Key 헤더) ✅ <br> - user_id 기반 데이터 격리 ✅ <br> - Pydantic 입력 검증 ✅ |
| **확장성** | 사용자 증가 및 데이터 증가 대응 | - FastAPI Stateless 설계 (수평 확장 가능) ✅ <br> - Qdrant 샤딩 지원 (V2) <br> - 모듈별 독립 배포 가능 구조 ✅ |
| **모니터링** | 서비스 상태 및 성능 추적 필요 | - 응답 시간 로깅 (P50, P95) <br> - 에러율 추적 <br> - Qdrant 검색 성능 모니터링 |

---

## 7. 부록

### 7.1 공통 에러 응답 형식

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "detail": "상세 에러 메시지"
  }
}
```

### 7.2 공통 에러 코드

| HTTP | 코드 | 설명 |
|:----:|------|------|
| 400 | `INVALID_REQUEST` | 잘못된 요청 형식 |
| 401 | `UNAUTHORIZED` | 인증 필요 |
| 403 | `FORBIDDEN` | 권한 없음 |
| 404 | `NOT_FOUND` | 리소스 없음 |
| 409 | `ALREADY_PROCESSING` | 중복 요청 |
| 422 | `UNPROCESSABLE_ENTITY` | 처리 불가 (비즈니스 로직) |
| 429 | `RATE_LIMIT_EXCEEDED` | 요청 한도 초과 |
| 500 | `INTERNAL_ERROR` | 서버 내부 에러 |
| 503 | `SERVICE_UNAVAILABLE` | 서비스 불가 |

### 7.3 Callback 처리 가이드

#### Spring Backend Callback 엔드포인트 예시

```java
@RestController
@RequestMapping("/callback/wardrobe")
public class WardrobeCallbackController {

    @PostMapping("/analyze")
    public ResponseEntity<Void> handleAnalyzeCallback(
            @RequestBody AnalyzeCallbackRequest request) {
        
        if ("COMPLETED".equals(request.getStatus())) {
            // 분석 완료 처리
            wardrobeService.processAnalyzeResult(request.getTaskId(), request.getResults());
        } else if ("FAILED".equals(request.getStatus())) {
            // 실패 처리
            wardrobeService.handleAnalyzeFailure(request.getTaskId(), request.getError());
        }
        
        return ResponseEntity.ok().build();
    }
}
```

#### Callback 실패 대응

| 상황 | 대응 |
|------|------|
| Callback 타임아웃 | AI 서비스에서 최대 3회 재시도 (exponential backoff) |
| Callback 5xx 응답 | 재시도 후에도 실패 시 작업 상태를 CALLBACK_FAILED로 변경 |
| Callback URL 오류 | 즉시 실패 처리, 재시도 없음 |

### 7.4 지원 카테고리 목록

| 카테고리 | 설명 |
|----------|------|
| 상의 | 티셔츠, 셔츠, 니트, 블라우스 등 |
| 하의 | 바지, 스커트, 청바지 등 |
| 아우터 | 자켓, 코트, 패딩 등 |
| 원피스 | 원피스, 점프수트 등 |
| 신발 | 운동화, 구두, 샌들 등 |
| 악세사리 | 가방, 모자, 목걸이 등 |

### 7.5 변경 이력

| 날짜 | 버전 | 변경 내용 |
|------|------|-----------|
| 2026-01-09 | V1.0 | 초안 작성 |