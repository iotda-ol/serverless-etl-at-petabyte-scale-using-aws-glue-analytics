# Cloud-Agnostic Architecture Guide

## Overview

This document describes the universal, cloud-agnostic architecture for a serverless ETL system capable of processing petabytes of data. The architecture is designed to be portable across AWS, GCP, and Azure while maintaining consistent patterns and practices.

## Architecture Principles

### 1. Serverless-First
- **Minimize operational overhead**: Use managed services that auto-scale
- **Pay-per-use pricing**: Only pay for actual consumption
- **No infrastructure management**: Focus on business logic, not servers

### 2. Separation of Concerns
- **Storage Layer**: Decoupled from compute
- **Processing Layer**: Independent transformation logic
- **Orchestration Layer**: Centralized workflow management
- **Metadata Layer**: Separate catalog and schema management

### 3. Security by Design
- **Encryption everywhere**: At rest and in transit
- **Least privilege access**: Fine-grained permissions
- **Audit everything**: Comprehensive logging
- **Network isolation**: Private endpoints and VPCs

### 4. Cost Optimization
- **Lifecycle policies**: Automatic data tiering
- **Resource right-sizing**: Match capacity to demand
- **Compression**: Reduce storage footprint
- **Partitioning**: Improve query performance and reduce costs

### 5. Observability
- **Comprehensive logging**: All operations logged
- **Metrics collection**: Performance and business metrics
- **Distributed tracing**: End-to-end visibility
- **Alerting**: Proactive issue detection

## Logical Architecture Layers

### Layer 1: Data Ingestion

#### Purpose
Collect data from various sources and land it in the raw storage zone.

#### Components
- **Batch Ingestion Service**: For bulk data transfers
- **Streaming Ingestion Service**: For real-time data
- **API Gateway**: For programmatic data submission

#### Responsibilities
- Protocol translation (FTP, HTTP, Kafka, etc.)
- Data validation (basic format checks)
- Deduplication (optional)
- Initial metadata capture

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| DataSync, Transfer Family, Kinesis | Transfer Service, Pub/Sub | Data Box, Event Hubs |

### Layer 2: Raw Storage

#### Purpose
Store ingested data in its original format without transformation.

#### Components
- **Object Storage**: Scalable, durable storage
- **Versioning**: Track data changes
- **Lifecycle Management**: Automatic tiering

#### Responsibilities
- High durability (99.999999999%)
- Immutable storage
- Audit logging
- Encryption at rest

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| Amazon S3 | Cloud Storage | Azure Blob Storage / ADLS Gen2 |

### Layer 3: Data Cataloging

#### Purpose
Discover, catalog, and classify data assets automatically.

#### Components
- **Schema Discovery Service**: Automatic schema detection
- **Data Catalog**: Centralized metadata repository
- **Classification Service**: Identify sensitive data

#### Responsibilities
- Schema inference
- Metadata indexing
- Data lineage tracking
- Sensitivity classification

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| Glue Data Catalog, Glue Crawlers | Data Catalog, Dataplex | Azure Purview |

### Layer 4: ETL Processing

#### Purpose
Transform raw data into curated, analytics-ready datasets.

#### Components
- **ETL Engine**: Serverless data processing
- **Data Quality Service**: Validation and quality checks
- **Transformation Scripts**: Business logic implementation

#### Responsibilities
- Data transformation
- Format conversion (CSV to Parquet)
- Aggregation and enrichment
- Data quality validation
- Error handling and logging

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| AWS Glue (Spark), Glue Data Quality | Cloud Dataflow, Dataproc Serverless | Data Factory, Synapse Spark |

#### Common Transformation Patterns

**Pattern 1: CSV to Parquet Conversion**
```python
# Pseudo-code - works across all platforms
def transform_csv_to_parquet(input_path, output_path):
    # Read CSV
    df = read_csv(input_path)
    
    # Apply schema
    df = apply_schema(df, inferred_schema)
    
    # Add metadata columns
    df = add_column(df, "ingestion_timestamp", current_timestamp())
    df = add_column(df, "source_file", input_path)
    
    # Write as Parquet with partitioning
    write_parquet(df, output_path, 
                  partition_by=["year", "month", "day"],
                  compression="snappy")
```

**Pattern 2: Data Deduplication**
```python
def deduplicate_data(input_df, key_columns):
    # Sort by timestamp descending
    df = input_df.sort_values(by="timestamp", ascending=False)
    
    # Keep first occurrence (most recent)
    df = df.drop_duplicates(subset=key_columns, keep="first")
    
    return df
```

**Pattern 3: Data Quality Checks**
```python
def validate_data_quality(df, rules):
    results = {}
    
    # Completeness check
    for col in rules.required_columns:
        null_count = df[col].isnull().sum()
        results[f"{col}_completeness"] = 1 - (null_count / len(df))
    
    # Uniqueness check
    for col in rules.unique_columns:
        unique_ratio = df[col].nunique() / len(df)
        results[f"{col}_uniqueness"] = unique_ratio
    
    # Range validation
    for col, (min_val, max_val) in rules.ranges.items():
        valid_count = df[(df[col] >= min_val) & (df[col] <= max_val)].shape[0]
        results[f"{col}_validity"] = valid_count / len(df)
    
    return results
```

### Layer 5: Curated Storage

#### Purpose
Store processed, analytics-ready data in optimized formats.

#### Components
- **Data Lake Storage**: Organized by domain/subject
- **Partitioning Strategy**: Time and attribute-based
- **File Format**: Columnar (Parquet/ORC)

#### Responsibilities
- Optimized storage layout
- Partition management
- Data retention policies
- Query optimization

#### Storage Organization Pattern
```
/curated/
  /domain=sales/
    /year=2024/
      /month=01/
        /day=01/
          part-00000.parquet
          part-00001.parquet
  /domain=marketing/
    /year=2024/
      /month=01/
        /day=01/
          part-00000.parquet
```

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| Amazon S3 | Cloud Storage | Azure Data Lake Storage Gen2 |

### Layer 6: Analytics & Query

#### Purpose
Enable interactive and batch analytics on processed data.

#### Components
- **Interactive Query Engine**: Ad-hoc SQL queries
- **Data Warehouse**: Enterprise analytics
- **Materialized Views**: Pre-aggregated data

#### Responsibilities
- SQL query processing
- Query optimization
- Result caching
- Concurrency management

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| Athena, Redshift Serverless | BigQuery | Synapse Analytics |

### Layer 7: Workflow Orchestration

#### Purpose
Coordinate and schedule ETL pipeline execution.

#### Components
- **Workflow Engine**: DAG-based orchestration
- **Scheduler**: Time-based triggers
- **Event System**: Event-driven triggers

#### Responsibilities
- Job scheduling
- Dependency management
- Error handling and retries
- State management

#### Sample DAG Pattern
```python
# Universal DAG pattern
dag = {
    "dag_id": "daily_etl_pipeline",
    "schedule": "0 2 * * *",  # Daily at 2 AM
    "tasks": [
        {
            "task_id": "ingest_raw_data",
            "type": "batch_ingestion",
            "dependencies": []
        },
        {
            "task_id": "catalog_discovery",
            "type": "schema_discovery",
            "dependencies": ["ingest_raw_data"]
        },
        {
            "task_id": "transform_data",
            "type": "etl_job",
            "dependencies": ["catalog_discovery"]
        },
        {
            "task_id": "quality_check",
            "type": "data_quality",
            "dependencies": ["transform_data"]
        },
        {
            "task_id": "load_warehouse",
            "type": "data_load",
            "dependencies": ["quality_check"]
        }
    ]
}
```

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| Step Functions, EventBridge | Cloud Composer, Cloud Scheduler | Logic Apps, Data Factory |

### Layer 8: Monitoring & Observability

#### Purpose
Provide visibility into system health, performance, and costs.

#### Components
- **Logging Service**: Centralized log aggregation
- **Metrics Service**: Performance monitoring
- **Tracing Service**: Request flow tracking
- **Alerting Service**: Automated notifications

#### Responsibilities
- Log collection and indexing
- Metric aggregation
- Alert generation
- Dashboard visualization

#### Key Metrics to Monitor

**Data Metrics**
- Volume ingested (GB/day)
- Processing throughput (records/second)
- Data quality score
- Schema drift events

**Performance Metrics**
- Job duration
- Query latency
- Resource utilization
- Concurrency levels

**Cost Metrics**
- Storage costs
- Compute costs
- Data transfer costs
- Total cost per GB processed

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| CloudWatch, X-Ray | Cloud Monitoring, Cloud Logging | Azure Monitor, Application Insights |

### Layer 9: Security & Governance

#### Purpose
Ensure data security, compliance, and governance.

#### Components
- **Identity & Access Management**: Authentication/authorization
- **Encryption Service**: Key management
- **Audit Service**: Compliance logging
- **Policy Engine**: Governance rules

#### Responsibilities
- Access control
- Encryption management
- Audit trail maintenance
- Compliance reporting

#### Security Best Practices

**1. Least Privilege Access**
```yaml
# Universal IAM pattern
roles:
  - name: ETL_Developer
    permissions:
      - read: raw_storage
      - read_write: curated_storage
      - execute: etl_jobs
      - read: data_catalog
      
  - name: Data_Analyst
    permissions:
      - read: curated_storage
      - execute: queries
      - read: data_catalog
      
  - name: Admin
    permissions:
      - all: "*"
```

**2. Encryption**
- All data encrypted at rest using customer-managed keys
- TLS 1.2+ for data in transit
- Key rotation every 90 days

**3. Network Security**
- Private endpoints for all services
- No public internet access to data
- VPC/VNet isolation

#### Cloud Provider Implementations
| AWS | GCP | Azure |
|-----|-----|-------|
| IAM, KMS, CloudTrail | Cloud IAM, Cloud KMS, Audit Logs | Azure AD, Key Vault, Activity Log |

## Data Flow Patterns

### Pattern 1: Batch ETL
```
Source System → Batch Ingestion → Raw Storage → 
Schema Discovery → ETL Processing → Data Quality → 
Curated Storage → Data Warehouse → Analytics
```

**Use Cases**: Daily/weekly data loads, historical data migration

### Pattern 2: Streaming ETL
```
Event Source → Stream Ingestion → Raw Storage →
Real-time ETL → Curated Storage → 
Real-time Analytics
```

**Use Cases**: IoT data, clickstream analytics, real-time dashboards

### Pattern 3: Lambda Architecture
```
Source → Batch Layer → Batch Storage → Batch Views
       → Speed Layer → Real-time Storage → Real-time Views
       → Serving Layer (merge batch + real-time)
```

**Use Cases**: Systems requiring both historical and real-time analytics

### Pattern 4: Change Data Capture (CDC)
```
Database → CDC Capture → Stream → 
Incremental ETL → Delta Merge → Curated Storage
```

**Use Cases**: Database replication, incremental updates

## Performance Optimization Strategies

### 1. Partitioning
```python
# Partition by date for time-series data
partition_columns = ["year", "month", "day"]

# Partition by high-cardinality attributes
partition_columns = ["country", "product_category"]

# Multi-level partitioning
partition_columns = ["year", "month", "region"]
```

### 2. File Format Selection
| Format | Use Case | Compression | Query Performance |
|--------|----------|-------------|-------------------|
| Parquet | Analytics, columnar queries | Excellent | Excellent |
| ORC | Analytics, Hive compatibility | Excellent | Excellent |
| Avro | Schema evolution, streaming | Good | Fair |
| JSON | Schema flexibility, debugging | Fair | Poor |

### 3. Compression
| Algorithm | Compression Ratio | Speed | Use Case |
|-----------|-------------------|-------|----------|
| Snappy | Medium | Fast | Hot data, frequent access |
| Gzip | High | Slow | Cold data, archival |
| Zstd | High | Medium | Balance of speed and ratio |

### 4. Query Optimization
- Use predicate pushdown
- Enable column pruning
- Leverage partition elimination
- Create materialized views for common queries
- Use appropriate data types (INT vs STRING)

## Disaster Recovery Strategy

### Backup Strategy
```yaml
backup_policy:
  raw_storage:
    replication: cross_region
    versioning: enabled
    retention: 7_years
    
  curated_storage:
    replication: cross_region
    versioning: enabled
    retention: 5_years
    
  metadata:
    backup_frequency: hourly
    retention: 90_days
```

### Recovery Objectives
- **Recovery Time Objective (RTO)**: 4 hours
- **Recovery Point Objective (RPO)**: 1 hour

### Recovery Procedures
1. Detect failure via monitoring alerts
2. Assess impact and scope
3. Activate DR plan
4. Restore from backups or failover to DR region
5. Validate data integrity
6. Resume normal operations

## Cost Optimization

### Storage Optimization
- Use lifecycle policies to tier data (Hot → Cool → Archive)
- Compress all data (Parquet with Snappy)
- Delete unnecessary intermediate files
- Implement data retention policies

### Compute Optimization
- Right-size worker nodes
- Use auto-scaling
- Leverage spot/preemptible instances for non-critical jobs
- Schedule jobs during off-peak hours
- Use query result caching

### Data Transfer Optimization
- Minimize cross-region transfers
- Use compression for transfers
- Leverage CDN for frequently accessed data
- Use private connectivity when possible

## Migration Path from On-Premises

### Phase 1: Assessment (Weeks 1-2)
- Inventory current data volumes
- Map data sources and consumers
- Document ETL logic
- Identify dependencies

### Phase 2: Proof of Concept (Weeks 3-6)
- Select pilot use case
- Build MVP on cloud platform
- Validate performance and cost
- Train team on new tools

### Phase 3: Incremental Migration (Months 2-6)
- Migrate use cases by priority
- Parallel run old and new systems
- Validate data consistency
- Cutover incrementally

### Phase 4: Optimization (Months 6-12)
- Optimize costs
- Tune performance
- Implement advanced features
- Full decommission of on-prem

## Conclusion

This universal architecture provides a solid foundation for building petabyte-scale ETL systems on any major cloud platform. The key is to:

1. Think in terms of logical layers, not specific services
2. Use managed/serverless services whenever possible
3. Design for failure and recovery
4. Optimize for cost and performance continuously
5. Maintain strong security and governance practices

By following these principles and patterns, organizations can build portable, scalable, and cost-effective data platforms that can evolve with changing business needs.
