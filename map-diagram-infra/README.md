# Universal Infrastructure Composer - Serverless ETL at Petabyte Scale

This directory contains comprehensive infrastructure diagrams and component mappings for a serverless ETL system that can be deployed across AWS, GCP, and Azure.

## Overview

This infrastructure supports petabyte-scale ETL workloads using serverless and managed services across major cloud providers. The architecture replaces traditional on-premises big data tools (Apache Pig, Oozie, Spark) with cloud-native serverless alternatives.

## Directory Structure

- `architecture-diagrams/` - Visual architecture diagrams in multiple formats
- `component-mapping.md` - Detailed component mapping across cloud providers
- `aws-resources.yaml` - AWS-specific resource definitions
- `gcp-resources.yaml` - GCP-specific resource definitions
- `azure-resources.yaml` - Azure-specific resource definitions
- `universal-architecture.md` - Cloud-agnostic architecture documentation

## Key Components

### Data Ingestion
- Raw data ingestion from various sources
- Support for batch and streaming data

### Data Processing
- Serverless ETL transformation
- Schema discovery and cataloging
- Data quality checks

### Data Storage
- Raw data lake storage
- Processed/curated data storage
- Query-optimized storage

### Orchestration
- Workflow management
- Job scheduling
- Dependency management

### Monitoring & Operations
- Job monitoring and alerting
- Cost tracking
- Performance optimization

## Cloud Provider Support

Each cloud provider implementation follows the same logical architecture with provider-specific services:

- **AWS**: Glue, S3, Athena, Step Functions
- **GCP**: Dataflow, Cloud Storage, BigQuery, Cloud Composer
- **Azure**: Data Factory, Blob Storage, Synapse Analytics, Logic Apps

See `component-mapping.md` for detailed service equivalents.
