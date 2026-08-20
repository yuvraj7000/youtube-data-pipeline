# YouTube Trending Data Pipeline

Cloud-native ETL pipeline for collecting YouTube trending videos across 10 regions and producing analytics-ready data with AWS.

![Architecture Diagram](YouTube%20Trending%20Data%20Pipeline.png)

## Architecture

```text
YouTube API / Kaggle
        |
        v
Bronze S3 (raw JSON/CSV)
        |
        v
Silver (cleansed Parquet)
        |
        v
Data Quality Lambda ----fail----> SNS alert
        |
        v
Gold (analytics Parquet)
        |
        v
Athena / QuickSight
```

AWS Step Functions orchestrates ingestion, parallel transformations, quality checks, gold aggregations, retries, and notifications. EventBridge can trigger the workflow on a schedule.

## Pipeline Steps

1. `youtube_api_integstion` fetches trending videos and category mappings into Bronze S3.
2. `bronze_to_silver_statistics` cleans, types, deduplicates, and enriches video data.
3. `json_to_parquet` converts category mappings to Parquet.
4. `dq_lambda` checks row count, nulls, schema, value ranges, and freshness.
5. `silver_to_gold_analytics` creates business analytics tables.

The quality gate requires at least 10 rows, no more than 5% nulls in critical columns, and data newer than 48 hours.

## Gold Tables

- **`trending_analytics`**: daily views, likes, engagement, channels, and categories by region.
- **`channel_analytics`**: channel totals, engagement, appearances, categories, and regional rank.
- **`category_analytics`**: category video counts, views, engagement, and view share by region and date.

## Project Structure

```text
lambdas/youtube_api_integstion/lambda_function.py  # YouTube ingestion
lambdas/json_to_parquet/lambda_function.py         # Category conversion
glue_jobs/bronze_to_silver_statistics.py           # Bronze -> Silver
glue_jobs/silver_to_gold_analytics.py              # Silver -> Gold
data_quality/dq_lambda.py                          # Quality gate
step_functions/pipeline_orchestation.json          # Workflow definition
scripts/aws_copy.sh                                # Historical data upload
```

## Requirements

- AWS account with permissions for S3, Lambda, Glue, Step Functions, IAM, SNS, Athena, EventBridge, and CloudWatch
- AWS CLI configured with credentials
- Python 3.9+
- YouTube Data API v3 key

## Configuration

Set these Lambda environment variables:

```text
YOUTUBE_API_KEY       YouTube API key
S3_BUCKET_BRONZE      Bronze bucket name
YOUTUBE_REGIONS       US,GB,CA,DE,FR,IN,JP,KR,MX,RU
S3_BUCKET_SILVER      Silver bucket name
GLUE_DB_SILVER        Silver Glue database
SNS_ALERT_TOPIC_ARN   SNS alert topic ARN
```

Use `scripts/information.md` for project-specific resource names and values.

## Deployment

Create Bronze, Silver, Gold, and script S3 buckets, then upload the Glue scripts:

```bash
aws s3 cp glue_jobs/ s3://<script-bucket>/glue_jobs/ --recursive
```

Package each Lambda and create the Glue jobs, then deploy the Step Functions definition:

```bash
aws stepfunctions create-state-machine \
  --name yt-data-pipeline \
  --definition file://step_functions/pipeline_orchestation.json \
  --role-arn <step-functions-role-arn>
```

Start a run manually:

```bash
aws stepfunctions start-execution --state-machine-arn <state-machine-arn>
```

For historical backfills, upload the Kaggle files with `scripts/aws_copy.sh`.

## Supported Regions

`US`, `GB`, `CA`, `DE`, `FR`, `IN`, `JP`, `KR`, `MX`, `RU`

## Data Sources

- YouTube Data API v3 for live trending data
- Kaggle YouTube Trending Dataset for historical backfills and testing
