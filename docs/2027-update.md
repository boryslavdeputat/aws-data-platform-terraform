# 2027 update: Terraform for AI data platforms

The base modules in this repo (Aurora PostgreSQL, MSK, ElastiCache Redis, OpenSearch, tags) were built for a classic streaming and serving platform. In 2027 the same four services are also the default building blocks under most AI workloads: embeddings live in OpenSearch or Aurora, features stream through MSK, online features are read from Redis, and inference endpoints need the same tagging and cost discipline as any other production resource. This update maps the existing modules onto those AI use cases and names the gaps to close before calling the platform AI-ready.

## 1. Vector stores from the modules you already have

You do not need a new database to start with vectors. Two existing modules cover the first two tiers:

- `modules/opensearch` already provisions a multi-AZ domain with zone awareness and gp3 storage. For retrieval workloads, enable the k-NN plugin settings on the domain, use a dedicated index per embedding model, and record the embedding model name and dimension in the index metadata. Rule of thumb: one index per model version, never mix dimensions in one index, and plan a full reindex as part of every embedding model upgrade.
- `modules/aurora_postgres` is the right home for pgvector when the vector data is small, transactional, and already joined against relational data. Enable the `vector` extension in a parameter group, keep embedding columns in a separate table keyed by the source row id, and index with HNSW only after you have measured recall on a representative query set.

Decision guide: OpenSearch when vectors are a search product (hybrid keyword plus vector ranking, filtering at query time). Aurora pgvector when vectors are an attribute of business records and the corpus is in the low millions. A dedicated vector database only when neither meets recall or latency targets in a load test, not by default.

## 2. Feature store pattern: MSK in, Aurora offline, Redis online

The classic feature store split maps cleanly onto the existing modules:

- Ingestion: producers write raw events to `modules/msk`. Keep one topic per event family, schema-versioned, with retention sized for replay (see the MSK storage versus retention tradeoff in `docs/DESIGN.md`).
- Offline store: land curated features in `modules/aurora_postgres`, one table per feature group, with an event timestamp and a write timestamp on every row. Point-in-time correctness for training depends on those two columns, not on the feature framework you pick later.
- Online store: publish the latest feature values to `modules/elasticache_redis` from the same stream processor that writes Aurora. If the two writes can diverge, Redis wins at serving time and Aurora wins at training time, and you must be able to explain the difference in an incident review.

Tag all three with the same `Project` and `Environment` values from `modules/tags` and add the feature group name through the module's `extra` map, so cost and ownership stay traceable per feature group.

## 3. GPU and ML landing zone resources

The current example (`examples/full-data-platform`) covers data services only. An ML landing zone adds a second layer next to it, in the same VPC and tag scheme:

- Private subnets only for training and inference, same rule as the existing modules: no public endpoints. Reach model APIs through VPC interface endpoints (Bedrock, SageMaker runtime) so prompts and results never leave the VPC.
- A separate EKS or ECS GPU node group per environment, with instance families pinned in variables, not chosen at apply time. GPU quota is a lead-time item: request limit increases in the same change window as the Terraform, not after the first failed apply.
- One S3 bucket per data class (raw, curated, model artifacts) with versioning on the artifact bucket, so a model version maps to an immutable artifact path. Model registry entries should point at those paths, not at mutable prefixes.
- IAM roles per workload with IRSA, following the repo principle of explicit inputs: the training role can read raw data, the inference role cannot. If one role can do both, the landing zone is not finished.

## 4. Data governance for training data

Training data is the asset regulators and customers ask about first. Extend the baseline in `docs/DESIGN.md` as follows:

- Extend `modules/tags` usage with three mandatory extra tags on every data resource: `DataClass` (public, internal, confidential, regulated), `TrainingUse` (allowed, prohibited, review), and `Owner` stays a team, never a person. A resource without `TrainingUse` is treated as prohibited by policy checks in CI.
- Turn on S3 Object Lock or bucket versioning plus delete protection on raw data buckets that feed training, so a training set can be reconstructed exactly after an incident or an audit request.
- Run Macie (or an equivalent scanner) over raw buckets on a schedule and alert on new sensitive data types. Findings go to the data owner named in the `Owner` tag.
- Keep a lineage record per training run: source snapshot ids, transformation code version, embedding or feature versions. Store it as a small JSON object next to the model artifact (section 3), so any model in production can be traced back to the data it was trained on.

## 5. Cost controls for inference endpoints

Inference is the first AI cost that scales with success, so it gets explicit controls, not a monthly surprise:

- Every endpoint carries the standard tags plus `ModelName` and `ModelVersion` through the `extra` map of `modules/tags`. Cost reporting groups by those two tags; an untagged endpoint is a finding, not a style issue.
- Prefer autoscaling with a floor of zero for dev and low-traffic endpoints. For production endpoints that cannot scale to zero, set min and max instance counts in variables and review them monthly against actual request volume.
- Put an AWS Budget alarm per `Project` tag at 80 percent and 100 percent of the monthly inference budget, delivered to the owning team. GPU training budgets are separate from inference budgets; they fail differently and are owned differently.
- Cache before you scale: repeated prompts and retrieval results belong in `modules/elasticache_redis` with explicit TTLs. Measure cache hit rate next to endpoint cost; if hit rate drops, cost rises within hours, and the alarm should fire on the pair, not on cost alone.

## Checklist

- [ ] Vector tier chosen per workload (OpenSearch k-NN or Aurora pgvector), one index per embedding model version
- [ ] Feature groups defined across MSK, Aurora, and Redis with event and write timestamps
- [ ] ML landing zone in private subnets, VPC endpoints for model APIs, separate training and inference roles
- [ ] `DataClass` and `TrainingUse` tags enforced in CI for all data resources
- [ ] Lineage record stored with every model artifact
- [ ] Per-model cost tags, budget alarms, and cache hit rate reviewed monthly
