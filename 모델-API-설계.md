# AI 옷장 - API 명세서

## 개요

| 항목 | 내용 |
|------|------|
| Base URL | `/v1` |
| Content-Type | `application/json` |
| 인증 | Bearer Token (예정) |

---

## API 목록

| API | Method | Path | 설명 |
|-----|:------:|------|------|
| 어뷰징 체크 | POST | `/v1/wardrobe/validate` | 이미지 유효성 검증 (동기) |
| 분석 시작 | POST | `/v1/wardrobe/analyze` | 비동기 분석 시작 |
| 분석 상태 조회 | GET | `/v1/wardrobe/tasks/{taskId}` | Polling |
| 코디 추천 | POST | `/v1/outfit/recommend` | 내 옷장 기반 코디 |
| 쇼핑 검색 | POST | `/v1/shopping/search` | 커머스 상품 검색 |

---

## 1. 어뷰징 체크 API (동기)

### `POST /v1/wardrobe/validate`

이미지 어뷰징 체크 후 통과/실패 결과 즉시 반환 (~1-2초)

#### Request

```json
{
  "user_id": "user_12345",
  "images": [
    "https://example.com/image1.jpg",
    "https://example.com/image2.jpg"
  ]
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| `user_id` | string | ✅ | 사용자 ID |
| `images` | string[] | ✅ | 이미지 URL (최대 10개) |

#### Response (200 OK)

```json
{
  "success": true,
  "taskId": "ULID_12345",
  "processing_time_ms": 1200,
  "validation_summary": {
    "total": 10,
    "passed": 7,
    "failed": 3
  },
  "validation_results": [
    {
      "origin_url": "url1",
      "status": "PASSED",
      "checks": {
        "metadata": "PASS",
        "duplicate_l1": "PASS",
        "duplicate_l2": "PASS",
        "domain": "PASS",
        "nsfw": "PASS",
        "quality": "PASS"
      }
    },
    {
      "origin_url": "url2",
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

#### 어뷰징 에러 코드

| Step | 코드 | 설명 |
|:----:|------|------|
| 1 | `INVALID_FORMAT` | 지원하지 않는 포맷 |
| 1 | `FILE_TOO_LARGE` | 10MB 초과 |
| 2a | `EXACT_DUPLICATE` | 완전 동일 이미지 |
| 2b | `SIMILAR_ITEM` | 유사 옷 (similarity ≥ 0.95) |
| 3 | `NOT_FASHION` | 패션 아이템 아님 |
| 4 | `NSFW_DETECTED` | 부적절한 콘텐츠 |
| 5 | `TOO_BLURRY` | 이미지 흐림 |

---

## 2. 분석 시작 API (비동기)

### `POST /v1/wardrobe/analyze`

어뷰징 통과 이미지의 분석 시작 (백그라운드)

#### Request

```json
{
  "task_id": "ULID_12345",
  "user_id": "user_12345",
  "images": [
    {
      "origin_url": "https://example.com/image1.jpg",
      "upload_url": "https://s3...?X-Amz-Signature=..."
    }
  ]
}
```

#### Response (202 Accepted)

```json
{
  "task_id": "ULID_12345",
  "status": "PROCESSING",
  "queued": 7,
  "message": "Analysis started for 7 images"
}
```

---

## 3. 분석 상태 조회 API (Polling)

### `GET /v1/wardrobe/tasks/{taskId}`

분석 작업 상태 및 결과 조회

#### Response (진행 중)

```json
{
  "taskId": "ULID_12345",
  "status": "PROCESSING",
  "meta": {
    "total": 7,
    "completed": 3,
    "processing": 4,
    "is_finished": false
  },
  "results": [
    {
      "origin_url": "url1",
      "status": "COMPLETED",
      "data": {
        "cloth_id": "cloth_id_1",
        "images": {
          "processed_url": "https://s3.../processed/xxx.png"
        },
        "attributes": {
          "category": "상의",
          "material": ["면", "폴리에스터"],
          "colors": ["빨강", "검정"],
          "style_tags": ["캐주얼", "스트릿"]
        }
      }
    },
    {
      "origin_url": "url5",
      "status": "PROCESSING",
      "progress": {
        "preprocessing": "DONE",
        "analysis": "IN_PROGRESS"
      }
    }
  ]
}
```

#### Response (완료)

```json
{
  "taskId": "ULID_12345",
  "status": "COMPLETED",
  "meta": {
    "total": 7,
    "completed": 7,
    "processing": 0,
    "is_finished": true
  },
  "results": [...]
}
```

---

## 4. 코디 추천 API

### `POST /v1/outfit/recommend`

내 옷장 기반 코디 추천

#### Request

```json
{
  "user_id": "user_12345",
  "query": "오늘 비오는데 출근할 때 입을 옷 추천해줘",
  "options": {
    "include_accessories": false,
    "max_results": 3
  }
}
```

#### Response (200 OK)

```json
{
  "query": "오늘 비오는데 출근할 때 입을 옷 추천해줘",
  "analysis": {
    "tpo": ["출근", "비오는 날"],
    "season": "봄가을",
    "style": ["비즈니스 캐주얼"]
  },
  "outfits": [
    {
      "outfit_id": "outfit_001",
      "items": [
        {
          "cloth_id": "cloth_123",
          "category": "상의",
          "name": "네이비 방수 재킷",
          "image_url": "https://s3.../..."
        },
        {
          "cloth_id": "cloth_456",
          "category": "하의",
          "name": "슬랙스",
          "image_url": "https://s3.../..."
        }
      ],
      "outfit_image_url": "https://s3.../outfit_001.png",
      "style_description": "비오는 날 출근에 적합한 방수 재킷과 슬랙스 조합"
    }
  ]
}
```

---

## 5. 쇼핑 검색 API

### `POST /v1/shopping/search`

커머스 상품 기반 코디 검색

#### Request

```json
{
  "query": "여름 휴가용 시원한 린넨 셋업",
  "filters": {
    "min_price": 30000,
    "max_price": 150000,
    "brands": ["무신사", "유니클로"],
    "categories": ["상의", "하의"]
  }
}
```

#### Response (200 OK)

```json
{
  "query": "여름 휴가용 시원한 린넨 셋업",
  "outfits": [
    {
      "outfit_id": "outfit_001",
      "total_price": 128000,
      "items": [
        {
          "product_id": "naver_12345",
          "name": "린넨 반팔 셔츠",
          "category": "상의",
          "price": 59000,
          "brand": "무인양품",
          "image_url": "https://shopping-phinf.naver.net/...",
          "purchase_url": "https://..."
        },
        {
          "product_id": "naver_67890",
          "name": "린넨 와이드 팬츠",
          "category": "하의",
          "price": 69000,
          "brand": "무신사 스탠다드",
          "image_url": "https://...",
          "purchase_url": "https://..."
        }
      ],
      "mannequin_image_url": null,
      "style_description": "시원한 여름 휴가 룩"
    }
  ],
  "filters_applied": {
    "price_range": [30000, 150000],
    "categories": ["상의", "하의"]
  }
}
```

---

## 에러 응답 형식

모든 API는 에러 시 동일한 형식 반환:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "detail": "상세 설명"
  }
}
```

### 공통 에러 코드

| HTTP | 코드 | 설명 |
|:----:|------|------|
| 400 | `INVALID_REQUEST` | 잘못된 요청 |
| 401 | `UNAUTHORIZED` | 인증 필요 |
| 404 | `NOT_FOUND` | 리소스 없음 |
| 409 | `ALREADY_PROCESSING` | 중복 요청 |
| 422 | `ALL_VALIDATION_FAILED` | 전체 검증 실패 |
| 429 | `RATE_LIMIT_EXCEEDED` | 요청 한도 초과 |
| 500 | `INTERNAL_ERROR` | 서버 에러 |

---

## API 흐름 다이어그램

```mermaid
sequenceDiagram
    participant FE as 프론트엔드
    participant BE as 백엔드
    participant AI as AI 서비스

    %% 옷 등록 플로우
    FE->>BE: 이미지 업로드
    BE->>AI: POST /v1/wardrobe/validate
    AI-->>BE: 어뷰징 체크 결과 (taskId)
    
    alt 통과 이미지가 있으면
        BE->>AI: POST /v1/wardrobe/analyze
        AI-->>BE: 202 Accepted
        
        loop Polling (5초 간격)
            BE->>AI: GET /v1/wardrobe/tasks/{taskId}
            AI-->>BE: 진행률 + 결과
        end
    end
    
    BE-->>FE: 최종 결과
```

```mermaid
sequenceDiagram
    participant FE as 프론트엔드
    participant BE as 백엔드
    participant AI as AI 서비스

    %% 코디 추천 플로우
    FE->>BE: 코디 요청
    BE->>AI: POST /v1/outfit/recommend
    AI->>AI: 쿼리 분석 + 벡터 검색
    AI->>AI: 코디 조합 생성
    AI-->>BE: 코디 결과
    BE-->>FE: 결과 표시
```

---

## Polling 가이드

| 항목 | 권장 값 |
|------|:------:|
| Polling 간격 | 5초 |
| 최대 대기 시간 | 5분 |
| Timeout 처리 | 5분 후 `TIMEOUT` 상태 반환 |

```javascript
// Polling 예시 (프론트엔드)
const pollTask = async (taskId) => {
  const MAX_ATTEMPTS = 60; // 5분 (5초 × 60)
  
  for (let i = 0; i < MAX_ATTEMPTS; i++) {
    const response = await fetch(`/v1/wardrobe/tasks/${taskId}`);
    const data = await response.json();
    
    if (data.status === 'COMPLETED') {
      return data.results;
    }
    
    await new Promise(r => setTimeout(r, 5000)); // 5초 대기
  }
  
  throw new Error('Timeout');
};
```