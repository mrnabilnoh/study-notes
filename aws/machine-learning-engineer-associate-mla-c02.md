# AWS Machine Learning Engineer - Associate (MLA-C02) Study Notes

This is a condensed study note for the AWS Certified Machine Learning Engineer - Associate (MLA-C02) exam. It focuses on data preparation, model and foundation model development, deployment and orchestration, and operating and securing ML and AI solutions.

For a deeper write-up, visual diagrams, and scenario-based practice questions, see: https://www.nabilnoh.com/posts/aws-machine-learning-engineer-associate-mla-c02-study-notes/

## Exam overview

| Domain | Topic | Weight |
| :--- | :--- | :---: |
| Domain 1 | Data Preparation for ML and AI | 28% |
| Domain 2 | ML Model and Foundation Model (FM) Development | 24% |
| Domain 3 | Deployment and Orchestration of ML and AI Workflows | 24% |
| Domain 4 | Operating, Monitoring, and Securing ML and AI Solutions | 24% |

The exam has 65 questions, including 50 scored questions and 15 unscored pretest questions. The time limit is 130 minutes, and the passing score is 720 out of 1000 on a scaled score. Question types include multiple choice and multiple response.

## A lifecycle-first scenario method

For each scenario, trace the ML or GenAI workload in this order:

1. Identify data shape, format, freshness, privacy, and quality requirements.
2. Select the preparation, algorithm, foundation-model adaptation, or managed AI boundary.
3. Match inference mode to traffic, payload size, timeout, and cold-start requirements.
4. Choose monitoring signals based on whether ground-truth labels are available.
5. Trace IAM roles, VPC paths, encryption, runtime guardrails, and cost ownership.
6. Eliminate options that violate a hard limit or rely on unnecessary custom infrastructure.

The decision is not only which model to use. It is which end-to-end design meets the data, latency, risk, and operating constraints.

## Domain 1: Data Preparation for ML and AI

This domain covers ingestion, file formats, feature stores, ETL, unstructured RAG data, and pre-training data checks.

### Storage, formats, and ingestion

| Component | Best fit | Important distinction |
| :--- | :--- | :--- |
| Amazon S3 | Durable data lake storage across access tiers | Match lifecycle and retrieval windows; Parquet or ORC can reduce analytical scan volume. |
| FSx for Lustre | Shared high-throughput, low-latency scratch storage for training | Integrates with S3; select Scratch or Persistent based on storage durability needs. |
| EBS | Block storage for one instance/AZ | Not a shared multi-AZ filesystem. |
| EFS | Shared multi-AZ Linux POSIX filesystem | Use for shared file access rather than analytical object storage. |
| Kinesis Data Streams | Custom consumers, replay, and stateful processing | Use when consumer behavior or replay matters. |
| Amazon Data Firehose | Managed delivery to S3, Redshift, OpenSearch, or supported HTTP destinations | Buffers data and does not provide stream replay. |
| Amazon MSK | Managed Kafka-compatible workloads | Useful when existing Kafka clients and protocols should remain. |

Common data formats:

- **CSV/JSON:** Human-readable raw landing formats, but can scan more data for analytics.
- **Avro:** Row-based serialization and schema evolution for streaming.
- **Parquet/ORC:** Columnar analytics formats that efficiently read selected columns.
- **`RecordIO-protobuf`:** Optimized format for SageMaker Pipe mode and required by some built-in algorithms.
- **JSON Lines:** Used by several built-in algorithms, fine-tuning, evaluation, and augmented manifests.

Firehose buffering affects delivery latency. A streaming pipeline is not necessarily a sub-minute pipeline; verify its configured buffering interval against the freshness SLA.

### Transformation engines and Feature Store

| Tool | Best fit |
| :--- | :--- |
| AWS Glue Spark ETL and interactive sessions | Distributed transformations and running existing PySpark code with managed infrastructure |
| Glue Python Shell | Lightweight Python, API calls, and small tasks |
| Glue DataBrew | Visual, no-code data preparation |
| Amazon EMR | Managed Hadoop/Spark when cluster-level control or specific frameworks are required |
| SageMaker Data Wrangler | Visual data preparation, profiling, and ML-oriented transforms |
| Amazon Athena | Serverless SQL over S3; supports Iceberg tables and CTAS conversions |

SageMaker Feature Store separates online and offline access:

- **Online Store:** Low-latency key-value lookups for real-time inference.
- **Offline Store:** S3-backed historical data for batch training and analysis; it can integrate with the Glue Data Catalog.
- **Schema evolution:** Add supported features and backfill historical records when required.

Spark tuning and data checks:

- Combine many small input files with Glue grouping options such as `groupFiles="inPartition"` and `groupSize`.
- Use `coalesce(N)` to reduce partitions without a full shuffle; use `repartition(N)` when data must be redistributed.
- For large partition catalogs, use Data Catalog partition indexes with `catalogPartitionPredicate`; `push_down_predicate` may still involve listing candidate prefixes.
- Use Glue Job Bookmarks to track incremental processing, not to validate business data.
- Use Glue Data Quality rules (DQDL) for completeness, uniqueness, row counts, and allowed values.

### RAG and unstructured data preparation

| Technique | Best fit | Trade-off |
| :--- | :--- | :--- |
| Fixed-size chunking | Uniform documents and a simple baseline | Can split related context or document structure. |
| No chunking | Very short, self-contained documents | Long documents can exceed embedding limits or reduce retrieval relevance. |
| Hierarchical chunking | Manuals and nested documents needing precise matches with surrounding context | Requires managing parent/child chunks and re-ingestion when indexes change. |
| Semantic chunking | Long documents with distinct topics | Adds model calls and ingestion cost. |
| Metadata filtering and reranking | Access scoping and improved relevance among retrieved candidates | Filtering and reranking do not replace good chunk boundaries. |

- Trigger Bedrock Knowledge Bases ingestion when source documents change, then verify ingestion completion and retrieval quality.
- Validate fine-tuning JSONL structure, required fields, prompt-completion consistency, duplicates, and safety.
- Use Aurora or RDS with `pgvector` when relational data and embeddings need to be queried together.
- S3 Vectors can suit lower-cost vector storage; OpenSearch supports low-latency semantic and hybrid search.

### Feature engineering, labels, and bias checks

- **Missing values:** Mean/median imputation is simple; median handles outliers better. KNN, regression, or iterative imputation can model relationships at higher cost.
- **Class imbalance:** Consider over/undersampling, SMOTE, or threshold adjustment. Apply SMOTE only to the training split.
- **Leakage and splitting:** Check for target leakage. Use chronological splits for time-series data.
- **Label vs. annotation:** A label describes an item; an annotation marks internal structure such as a bounding box or named entity.
- **Document PII:** Textract extracts text and tables; Comprehend can detect or redact PII in extracted text. Transcribe supports speech-to-text with PII redaction.

Pre-training bias checks apply before model predictions exist:

| Metric | What it measures | Exam cue |
| :--- | :--- | :--- |
| Class Imbalance (CI) | Difference in training-row counts across groups | Unequal representation |
| Difference in Proportions of Labels (DPL) | Difference in positive-label proportions | Unequal training outcomes |
| Conditional Demographic Disparity (CDD) | Disparity overall and within subgroups | Check both aggregate and subgroup gaps |
| Total Variation Distance (TVD) | L1 distance between distributions | Total absolute distribution gap |
| Kolmogorov-Smirnov (KS) | Maximum divergence between distributions | Largest point-wise separation |
| KL / JS divergence | Distribution divergence | Compare outcome distributions |

## Domain 2: ML Model and Foundation Model Development

This domain covers SageMaker algorithms and training optimization, evaluation and bias metrics, transformers, foundation-model adaptation, and GenAI evaluation.

### SageMaker built-in algorithms and formats

| Algorithm | Problem type | Format or key detail |
| :--- | :--- | :--- |
| Linear Learner | Classification and regression | CSV or `RecordIO-protobuf` |
| XGBoost | Classification, regression, and ranking | LibSVM, CSV, Parquet, or `RecordIO-protobuf`; supports ranking objectives |
| Built-in LightGBM | Classification and regression | CSV input for the built-in container |
| Factorization Machines | Sparse classification or regression | Float32 `RecordIO-protobuf` for training |
| DeepAR | Forecasting across related time series | JSON Lines or Parquet |
| Object2Vec | Embeddings for paired objects | JSON Lines |
| Seq2Seq | Translation and summarization | Integer-token `RecordIO-protobuf` |
| BlazingText | Word2Vec and text classification | Text or supported augmented manifests |
| K-Means, KNN, PCA, RCF | Clustering, nearest neighbors, dimensionality reduction, anomaly detection | CSV or `RecordIO-protobuf` |
| IP Insights | IP login anomaly detection | CSV training input |
| Computer vision built-ins | Image classification, object detection, segmentation | RecordIO, image formats, or augmented manifests as supported |

- **File mode:** Downloads the dataset to EBS before training.
- **Pipe mode:** Streams data from S3, reducing startup time and local storage needs. Check the algorithm's required input format.
- For vision and supported supervised tasks, augmented manifests can enable Pipe mode without repacking the data into RecordIO.

### Training and optimization

- **Script Mode:** Runs user scripts in AWS-managed framework containers for supported frameworks, avoiding maintenance of a custom Docker image.
- **Managed Spot Training with checkpoints:** Reduces compute cost when interruption is acceptable; save checkpoints to S3 to resume.
- **Warm Pools:** Keep compute warm for rapid follow-up training jobs.
- **Data parallelism:** Replicates the model across workers, shards data, and synchronizes gradients.
- **Model parallelism:** Splits large model layers or weights across devices.
- **Hyperparameter optimization:** Grid is exhaustive; random works well in high-dimensional spaces; Bayesian is sequential; Hyperband stops weak trials early.
- **Regularization:** L1 encourages sparsity; L2 smoothly shrinks weights.
- **Bagging** (for example, Random Forest) tends to reduce variance; **boosting** (for example, XGBoost) tends to reduce bias.
- Use MLflow, TensorBoard, and SageMaker Model Registry for experiment tracking and model lifecycle needs.

### Evaluation, bias, and explainability

- **Recall:** Useful when false negatives are costly.
- **Precision:** Useful when false positives are costly.
- **F1:** Balances precision and recall.
- **AUC-PR:** Often more informative than ROC-AUC for rare positive classes.
- **Regression/forecasting:** RMSE, MAE, R², weighted quantile loss, MASE, WAPE, and MAPE, chosen for the problem.
- **SHAP:** Explains feature contributions to an individual prediction.
- **Partial Dependence Plot (PDP):** Shows how a feature affects predictions while averaging over other features.

Post-training bias metrics use model predictions or errors:

| Metric family | Examples | What to look for |
| :--- | :--- | :--- |
| Predicted outcomes | DPPL, DI, CDDPL | Differences or ratios in predicted positive outcomes |
| Error gaps | Accuracy, recall, and specificity difference | Unequal model errors across groups |
| Acceptance/rejection | DAR, DRR, DCA, DCR | Differences or ratios in acceptance and rejection behavior |
| Counterfactual / inequality | Flip Test, Generalized Entropy | Prediction flips for similar individuals or unequal benefits |

Disparate Impact (DI) is a ratio: **1.0 indicates parity**. Many difference-based metrics use zero to indicate no gap.

### Foundation models, prompts, and GenAI

- **Transformer basics:** Self-attention uses queries, keys, and values. GPT is decoder-only, BERT is encoder-only, and T5 is encoder-decoder.
- **Generation controls:** Temperature, Top-P, and Top-K affect randomness; `maxTokens` limits output; the context window limits total tokens.
- **Adaptation ladder:** Prompting for behavior; RAG for fresh/private knowledge; LoRA or fine-tuning for task/style changes; continued pre-training for domain language; distillation to produce a smaller student model.
- Avoid catastrophic forgetting during fine-tuning by preserving general examples and using appropriate learning rates and epochs.
- **Bedrock Prompt Caching:** Cache a stable prompt prefix. Put static content before `cachePoint` and dynamic values after it; cached-prefix content must match and satisfy model-specific minimums. Check supported model and TTL behavior.
- **GenAI evaluation:** ROUGE measures n-gram overlap for summarization; BLEU is commonly used for translation; BERTScore compares semantic similarity.
- Bedrock Evaluations assess behavior; Guardrails apply runtime controls. Evaluation does not replace runtime enforcement.

## Domain 3: Deployment and Orchestration of ML and AI Workflows

This domain covers inference choices, model hosting, scaling and rollout, CI/CD, and workflow and agent orchestration.

### Match SageMaker inference to workload shape

| Option | Payload / processing guide | Best fit |
| :--- | :--- | :--- |
| Real-Time Inference | Up to 25 MB; regular processing up to 60 seconds, streaming up to 8 minutes | Persistent low-latency interactive traffic |
| Serverless Inference | Up to 4 MB; up to 60 seconds | Intermittent traffic where cold starts are acceptable |
| Asynchronous Inference | Up to 1 GB; up to 1 hour | Large payloads or longer queued requests |
| Batch Transform | Up to 100 MB per invocation; bulk jobs can run much longer | Scheduled or one-off offline scoring without a persistent endpoint |

Check current service limits and model-specific constraints before designing to a numeric cap. Match the hosting mode to traffic and latency, not just model size.

### Hosting patterns and deployment

- **Multi-Model Endpoint (MME):** Shares a serving container across many models using the same framework; models load and evict from S3.
- **Multi-Container Endpoint (MCE):** Runs multiple containers on one endpoint, useful for mixed frameworks or inference pipelines.
- **SageMaker Inference Components:** Can share base model weights across LoRA adapters; scaling from zero may take several minutes.
- **Bring Your Own Container (BYOC):** Use when the runtime or dependencies are unsupported by managed containers. Store images in ECR and follow SageMaker container paths and contracts.
- **Bedrock Custom Model Import:** Hosts supported externally trained open-weight models on Bedrock infrastructure without managing EC2 endpoints.
- **Bedrock Provisioned Throughput:** Consider for sustained high-volume use; on-demand is more suitable for variable workloads.
- **Inference Recommender:** Default recommendations give baseline sizing; advanced recommendations load-test endpoint configurations against latency and throughput targets.
- **Hardware:** Trainium targets training; Inferentia targets inference. SageMaker Neo compiles models for supported target hardware.

Rollout and scaling:

| Strategy | Behavior | Typical use |
| :--- | :--- | :--- |
| Scheduled scaling | Scales at known times | Predictable shift or batch peaks |
| Target tracking | Keeps a metric near a target | Variable demand; choose an appropriate leading metric |
| Step scaling | Changes capacity based on alarm thresholds | Fine-grained response to metric breaches |
| Shadow testing | Copies production requests without changing user responses | Validate a candidate safely against real traffic |
| Canary / linear | Gradually shifts traffic | Risk-sensitive promotion with observation time |
| Rolling | Updates batches in place | Cost-sensitive large fleets; allow time for alarms between batches |

Version models, prompts, agent configs, and retrieval settings. Test updates against held-out evaluation data before promotion. Use CloudWatch alarms and deployment guardrails where supported.

### Orchestration and agents

- **Step Functions:** Stateful workflows with retries, waits, branching, and Map states; useful for train, tune, evaluate, and deploy sequences.
- **EventBridge:** Scheduled and event-based triggers.
- **MWAA:** Managed Apache Airflow for existing Airflow DAGs and Python operators.
- **SageMaker Pipelines:** Native ML workflow DAGs with managed pipeline steps.
- **Bedrock AgentCore:** Framework-agnostic platform for agents, with runtime, gateway, identity, memory, policy, and evaluation capabilities.
- AgentCore Gateway can expose APIs or Lambda functions as tools; AgentCore Policy uses Cedar-based authorization controls.
- Common multi-agent patterns include orchestrator-workers, routing, parallelization, prompt chaining, and evaluator-optimizer.
- MCP is a JSON-RPC-based protocol for connecting AI applications and tools. Choose Lambda for stateless tool servers and ECS/Fargate when persistent state or runtime needs justify it.

## Domain 4: Operating, Monitoring, and Securing ML and AI Solutions

This domain covers drift, agent observability, security and networking, responsible AI, cost management, and service lifecycle awareness.

### Monitoring and drift

- **Feature/data drift:** Live input distributions diverge from the training baseline. It can be monitored before labels arrive, but it does not prove that model quality has declined.
- **Model quality drift:** Compare predictions with delayed ground-truth labels to calculate accuracy, precision, recall, or regression metrics.
- **Bias/explainability drift:** Track fairness metrics and explanation changes against a baseline.
- Retraining should consider original and recent data to preserve useful baseline patterns and adapt to new behavior.
- For agents, monitor coordination loops, truncated streaming, tool timeouts, schema mismatches, and authorization failures, in addition to latency and token usage.

| Service | Question it answers |
| :--- | :--- |
| CloudWatch | How is the workload performing now? Metrics, logs, alarms, and dashboards. |
| CloudTrail | Who called which AWS API, and when? |
| AWS Config | How did resource configuration or compliance change? |
| X-Ray | Where is latency or failure occurring across service calls? |
| QuickSight | How can stakeholders visualize trends? SPICE and scheduled refresh can reduce repeated query scans. |

### Security, networking, and responsible AI

- Set SageMaker notebook `RootAccess=Disabled` when users must not obtain OS-level root privileges.
- Use VPC-only configurations and VPC endpoints/PrivateLink to keep supported service traffic off the public internet. Check that endpoints are in the required VPC and that route, DNS, endpoint, and IAM policies allow access.
- `EnableNetworkIsolation=True` restricts container network access; ensure required data paths use supported mechanisms.
- Security groups are stateful and allow-only; NACLs are stateless and can allow or deny at the subnet boundary.
- Encrypt data at rest with appropriate KMS keys and use TLS for data in transit.
- Attach least-privilege execution roles to the specific job, notebook, pipeline, or runtime that needs the permissions.
- Responsible AI dimensions include fairness, explainability, privacy and security, safety, controllability, veracity and robustness, governance, and transparency.
- Bedrock Guardrails can apply content filters, denied topics, word filters, PII handling, and contextual grounding checks. Use offline evaluation before deployment as well.

### Cost and service lifecycle

- Apply project tags to SageMaker, S3, and Glue resources; activate user-defined cost allocation tags in Billing and Cost Management, then filter costs in Cost Explorer.
- Use AWS Budgets for threshold alerts.
- GenAI cost controls include selecting the smallest capable model, routing prompts appropriately, counting tokens, trimming context, setting output caps, and monitoring agent tool loops.
- Check current AWS service lifecycle status before starting new designs. When a service is in maintenance mode or no longer accepts new customers, prefer supported current alternatives while retaining the underlying concepts for exam questions.

## High-value distinctions

| Almost-right answer | Missing detail |
| :--- | :--- |
| “Firehose delivers streaming data immediately.” | Buffering affects end-to-end freshness; verify its interval against the SLA. |
| “Kinesis Data Streams writes directly to S3.” | Add Firehose or a consumer such as KCL, Lambda, or Flink. |
| “Use SMOTE before splitting the data.” | Apply oversampling only to the training split to avoid leakage. |
| “Glue Job Bookmarks validate records.” | Bookmarks track incremental processing; Data Quality rules validate data. |
| “PCA is an anomaly detector.” | PCA reduces dimensions; Random Cut Forest is an unsupervised anomaly-detection option. |
| “DI = 1.0 means maximum bias.” | DI is a ratio; 1.0 indicates parity. |
| “SHAP explains the whole model globally.” | SHAP can explain individual predictions; PDP shows an averaged feature relationship. |
| “Every SageMaker endpoint is suitable for large offline jobs.” | Choose Async or Batch Transform when payloads, duration, or traffic shape exceed real-time needs. |
| “Feature drift proves model accuracy fell.” | Quality drift needs predictions and ground-truth labels. |
| “EBS encryption blocks notebook root access.” | Encryption protects data at rest; use `RootAccess=Disabled` for local privileges. |
| “IAM allows S3 access because it allows `ListBucket`.” | Reading objects also requires `s3:GetObject` on the object ARNs. |
| “A user-defined cost tag appears immediately in Cost Explorer.” | Activate the tag for cost allocation before filtering reports. |

## Final review strategy

At 130 minutes for 65 questions, the average budget is about 2 minutes per question. For longer scenarios:

1. Identify the hard constraint: cost, privacy, payload, timeout, cold-start tolerance, or latency.
2. Check data readiness: format, split strategy, leakage, PII, and RAG chunking.
3. Select the modeling layer: managed AI API, Bedrock FM, SageMaker built-in algorithm, Script Mode, or BYOC.
4. Match hosting to traffic, payload, and processing-time limits.
5. Trace monitoring, IAM, VPC endpoints, KMS, and runtime guardrails.
6. Check service lifecycle status and eliminate choices that violate a limit or add unnecessary operations.

Ask: **What constraint would make this otherwise plausible design fail?**
