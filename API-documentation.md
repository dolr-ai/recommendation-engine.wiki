**This document only documents new feed architecture endpoints.**

This document provides cURL commands to test both V1 (post_id as int) and V2 (post_id as string) API endpoints.

**NOTE**:
- 19 Aug 2025: As of now post_id is still a number v1 sends it as integer, whereas v2 sends it as a string(int). We have prepared our apis for future changes that would occur, currently web ml feed uses v1 i.e integer post_id.

## `BASE_URL` and `USER_ID`

BASE_URL refers to service url. 
Please ask owner for service for BASE_URL.

```bash
BASE_URL="add_base_url_here"
# please find and replace USER_ID as required in curl requests
```
## V1 API Endpoints (post_id as int)

### 1. Get Recommendations (V1)
Core recommendation API with IP address

```bash
curl -X POST "$BASE_URL/recommendations" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "ip_address": "203.0.113.1",
    "exclude_watched_items": [],
    "exclude_reported_items": [],
    "exclude_items": []
  }'
```

Core recommendation API with X-Forwarded-For
```bash
curl -X POST "$BASE_URL/recommendations" \
  -H "Content-Type: application/json" \
  -H "X-Forwarded-For: d390b5e5-0a89-4572-a7a5-de6f0d6420ff" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "exclude_watched_items": [],
    "exclude_reported_items": [],
    "exclude_items": []
  }'
```

### 2. Get Cache Recommendations (V1)

With IP address

```bash
curl -X POST "$BASE_URL/recommendations/cache" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "ip_address": "203.0.113.1"
  }'
```

With X-Forwarded-For header

```bash
curl -X POST "$BASE_URL/recommendations/cache" \
  -H "Content-Type: application/json" \
  -H "X-Forwarded-For: d390b5e5-0a89-4572-a7a5-de6f0d6420ff" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
  }'
```


## V2 API Endpoints (post_id as string)
### 1. Get Recommendations (V2)
Core recommendation API with IP address

```bash
curl -X POST "$BASE_URL/v2/recommendations" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "ip_address": "203.0.113.1",
    "exclude_watched_items": [],
    "exclude_reported_items": [],
    "exclude_items": []
  }'
```

Core recommendation API with X-Forwarded-For
```bash
curl -X POST "$BASE_URL/v2/recommendations" \
  -H "Content-Type: application/json" \
  -H "X-Forwarded-For: d390b5e5-0a89-4572-a7a5-de6f0d6420ff" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "exclude_watched_items": [],
    "exclude_reported_items": [],
    "exclude_items": []
  }'
```

### 2. Get Cache Recommendations (V2)

With IP address
```bash
curl -X POST "$BASE_URL/v2/recommendations/cache" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "ip_address": "203.0.113.1"
  }'
```

With X-Forwarded-For header

```bash
curl -X POST "$BASE_URL/recommendations/cache" \
  -H "Content-Type: application/json" \
  -H "X-Forwarded-For: d390b5e5-0a89-4572-a7a5-de6f0d6420ff" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
  }'
```

## Expected Response Differences

### V1 Response (post_id as integer)
```json
{
  "posts": [
    {
      "video_id": "4db8c24e19154623a57922b2f3524108",
      "canister_id": "5jdmx-ciaaa-aaaag-aowxq-cai",
      "post_id": 506,
      "publisher_user_id": "user123",
      "nsfw_probability": 0.39
    }
  ],
  "processing_time_ms": 1250.5,
  "error": "",
  "debug": {...}
}
```

### V2 Response (post_id as string)
```json
{
  "posts": [
    {
      "video_id": "4db8c24e19154623a57922b2f3524108",
      "canister_id": "5jdmx-ciaaa-aaaag-aowxq-cai",
      "post_id": "506",
      "publisher_user_id": "user123",
      "nsfw_probability": 0.39
    }
  ],
  "processing_time_ms": 1250.5,
  "error": "",
  "debug": {...}
}
```

## V3 API Endpoints (post_id as string)
### 1. Get Recommendations (V3)
Core recommendation API with IP address

```bash
curl -X POST "$BASE_URL/v3/recommendations" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "ip_address": "203.0.113.1",
    "exclude_watched_items": [],
    "exclude_reported_items": [],
    "exclude_items": []
  }'
```

Core recommendation API with X-Forwarded-For
```bash
curl -X POST "$BASE_URL/v3/recommendations" \
  -H "Content-Type: application/json" \
  -H "X-Forwarded-For: d390b5e5-0a89-4572-a7a5-de6f0d6420ff" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "exclude_watched_items": [],
    "exclude_reported_items": [],
    "exclude_items": []
  }'
```

### 2. Get Cache Recommendations (V3)

With IP address
```bash
curl -X POST "$BASE_URL/v3/recommendations/cache" \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
    "ip_address": "203.0.113.1"
  }'
```

With X-Forwarded-For header

```bash
curl -X POST "$BASE_URL/v3/recommendations/cache" \
  -H "Content-Type: application/json" \
  -H "X-Forwarded-For: d390b5e5-0a89-4572-a7a5-de6f0d6420ff" \
  -d '{
    "user_id": "USER_ID",
    "nsfw_label": false,
    "num_results": 10,
  }'
```

## Expected Response Differences

### V3 Response (post_id as string)
```json
{
  "posts": [
    {
            "video_id": "c60b4ba02e5b42f3adfe8e5d981a9783",
            "canister_id": "vp7uq-jaaaa-aaaak-ags4q-cai",
            "post_id": "494",
            "publisher_user_id": "jqto5-vg2vg-cckmi-gnhr4-gzoy6-ubwok-ppgob-ii7f3-sij3m-gewiq-qqe",
            "nsfw_probability": 0.28,
            "num_views_loggedin": 0,
            "num_views_all": 1
    }
  ],
  "processing_time_ms": 1250.5,
  "error": "",
  "debug": {...}
}
```

### V2 Response (post_id as string)
```json
{
  "posts": [
    {
            "video_id": "c60b4ba02e5b42f3adfe8e5d981a9783",
            "canister_id": "vp7uq-jaaaa-aaaak-ags4q-cai",
            "post_id": "494",
            "publisher_user_id": "jqto5-vg2vg-cckmi-gnhr4-gzoy6-ubwok-ppgob-ii7f3-sij3m-gewiq-qqe",
            "nsfw_probability": 0.28,
            "num_views_loggedin": 0,
            "num_views_all": 1
    }
  ],
  "processing_time_ms": 1250.5,
  "error": "",
  "debug": {...}
}
```

## Health Check

First, verify the service is running:

```bash
curl -X GET "$BASE_URL/"
```

Check debug info:

```bash
curl -X GET "$BASE_URL/debug"
```

----
Please NOTE these parameters. 

These parameters are to be kept empty as it filtering of watched items and reported items are now being handled internally:
```
    "exclude_watched_items": [],
    "exclude_reported_items": [],
```


This parameter is used by Komal to filter out some videos on the go, and can be used if needed.
```
    "exclude_items": []
```

----

updated model validators: error will be empty string instead of null now