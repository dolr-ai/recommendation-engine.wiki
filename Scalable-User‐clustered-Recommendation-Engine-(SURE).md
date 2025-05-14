# Recommendation System Detailed Design

## Problem Statement

Our current recommendation system faces two critical challenges:

1. Bigquery doesn't allow good support over writes, due which we have to scan tables just to remove reported / deleted / watched videos.
    - Our vector index is a flat table indexed on embeddings. We are forced to store metadata fields within this index to avoid joins.
    - We are indexing the entire content library, which we want to avoid using the clustering + candidate_generation process.

2. **Undifferentiated User Treatment**: We apply the same computational resources to all users regardless of activity level.

## Hypothesis

Can we dramatically reduce computational complexity in recommendation systems while maintaining acceptable quality by strategically clustering similar users? We hypothesize that by ranking user-item pairs through a multi-stage approach, we can progressively reduce computational load without significant degradation in recommendation quality.

Some numbers for reference:

| Approach | Users | Items | Possible Pairs | Relative Complexity |
| --- | --- | --- | --- | --- |
| Original | 10^6 | 0.5 x 10^6 | 0.5 x 10^12 | 100% |
| Clustered | 10^3 | 0.5 x 10^6 | 0.5 x 10^9 | 0.1% |
| Candidate Generation | 10^3 | 10^3 per cluster | 10^6 | 0.0002% |

By implementing efficient candidate generation techniques after user clustering, we can further reduce the recommendation system's computational load by pre-filtering irrelevant items, focusing only on potentially relevant item candidates for each user cluster.

![Multi-Stage Filtering Approach](https://github.com/user-attachments/assets/af06ed26-0b00-4776-ae3a-da78780cd82e)

## Proposed Solution

### Key Parameters

- **M**: Last M months' history to consider for recommendations
- **W**: Number of videos watched in last M months

### User Clustering Strategy

1. Generate user embeddings based on watch history
   - Simple average or transformation of latest watched items' embedding history
   - Incorporate base features for better segmentation
   - Update embeddings daily for users who have watched at least W videos

### Candidate Generation Approaches

1. **Apriori Algorithm for Item-to-Next-Item Probability**
   - Calculate P(item_j | item_i, activity_type)
   - Create sequences of high engagement videos (`[[max_engagement] [high_engagement] [high_engagement] [max_engagement]]`)
   - Use percentile rather than topK to favor content diversity

2. **IoU Score for Commonly Watched Content**
   - Divide content into watch activity bins
   - Discard low performing bins
   - Calculate intersection over union scores between items
   - Serve recommendations based on common user activity

3. **Cluster-Based Similarity**
   - Create user buckets based on behavioral patterns (recency, frequency, engagement ratio)
   - Find similar items based on user history

4. **Item-Based Similarity**
   - Apply filtering criteria (engagement probability, platform time)
   - Get similar items for high engagement content

5. **Content Diversity Strategies**
   - Controlled randomization of embeddings
   - Category-based diversification
   - Advanced models like Microsoft's XCLIP

### Candidate Mapping Process

Two primary candidate types:
1. user_id → item_list (mapped to cluster)
2. item_id → item_list (mapped to cluster)

For a query user:
- Get item_list from the user's cluster
- Based on watched items, get item_id → item_list candidates

![Candidate Mapping Process](https://github.com/user-attachments/assets/39b21e35-3ebd-4f4e-97d3-ce3bae7e2ccd)

### Quality Assurance Mechanisms

1. **Watched Item Filtering**
   - Use BLOOM filters to remove previously watched content
   - Industry standard approach for feed freshness

   ![BLOOM Filter for Watched Items](https://github.com/user-attachments/assets/1adb9cec-cbcf-4a73-a2c7-a6887c389c09)

2. **Reported Video Handling**
   - Maintain cache of reported videos and similar ones via batch job
   - Apply negative vectors during retrieval
   - Maintain high number of clusters of video embeddings
   - Remove similar videos to reported videos using thresholded similarity

3. **Deduplication**
   - Use existing framework to ensure diverse recommendations

## System Architecture

The architecture consists of five main components:

![Overall System Architecture](https://github.com/user-attachments/assets/e43f023d-1dd3-4c09-af7a-5c1637e3c216)

1. **Candidate Generation** [Offline]
   - Purpose: Get a subset of catalog items for ranking
   - Frequency: Varies by candidate type
   - Output: user_id → item_list and item_id → item_list
   - Stack: Cloud Composer (Airflow) DAGs

2. **User Clustering** [Offline]
   - Purpose: Cluster users with similar watch patterns
   - Frequency: Weekly
   - Output: cluster_id → user_id list stored in GCP
   - Stack: Fly VM

3. **Processing Candidates** [Offline]
   - Purpose: Map candidates to user clusters
   - Frequency: Daily
   - Stack: Fly VM + GCP tables

4. **Ranker** [Online]
   - Purpose: Determine user cluster and rank candidates
   - Stack: TBD
   - Frequency: TBD
   - Note: Similarity-based ranking works for feed generation (keeping this intact)

5. **Quality Checks** [Online]
   - Purpose: Remove watched/reported/duplicate items
   - Stack: BLOOM filter + BigQuery + Similarity checks
   - Output: Clean recommendation feed


## Architectures Considered

We evaluated several industry-standard approaches:
1. Video description and similarity-based algorithm
2. Video CLIP-based recommendations
3. YouTube's Two Tower architecture
4. TikTok's monolith architecture

Our proposed solution incorporates elements from these approaches while optimizing for our specific challenges.