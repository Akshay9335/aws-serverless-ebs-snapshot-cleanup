# AWS Serverless EBS Snapshot Cleanup

A serverless AWS automation that identifies and deletes orphaned Amazon EBS snapshots to reduce unnecessary storage costs.

LinkedIn project post with diagram and screenshots: https://lnkd.in/p/d5UxiWec

## Architecture diagram

![AWS serverless cost optimisation architecture showing EventBridge Scheduler triggering Lambda to check EC2 and EBS snapshots, delete orphaned snapshots and log to CloudWatch](https://media.licdn.com/dms/image/v2/D5622AQFg0NEexQefyA/feedshare-shrink_800/B56Z9WV0PfKcAc-/0/1783859987728?e=2147483647&v=beta&t=PacHGGpJ6DO-AIbNcD_ly3OZxPm3UnV1PozN4St8Z2s)

## Problem
When EC2 instances or EBS volumes are deleted, their snapshots can remain in the account. These orphaned snapshots continue to incur storage charges even though they are no longer needed.

## Architecture
Amazon EventBridge Scheduler triggers an AWS Lambda function every 5 minutes. The Lambda function checks EC2 instances and EBS snapshots, identifies snapshots whose volumes no longer exist, deletes the orphaned snapshots and logs the execution in Amazon CloudWatch.

## AWS services used
- Amazon EventBridge Scheduler
- AWS Lambda (Python + Boto3)
- Amazon EC2
- Amazon EBS Snapshots
- AWS IAM
- Amazon CloudWatch Logs

## How it works
1. EventBridge Scheduler triggers the Lambda function every 5 minutes.
2. Lambda retrieves EC2 instances and EBS snapshots.
3. It compares snapshot volume IDs with existing volumes.
4. Snapshots linked to missing volumes are identified as orphaned.
5. Orphaned snapshots are deleted automatically.
6. Every execution is logged in CloudWatch for monitoring and troubleshooting.

## Testing
To validate the workflow, I:
1. Created an EC2 instance.
2. Generated an EBS snapshot.
3. Deleted the instance.
4. Confirmed that the scheduled Lambda function detected and removed the orphaned snapshot.
5. Verified the execution in CloudWatch Logs.

## What I learned
- Building event-driven serverless automation with Lambda and EventBridge
- Using Python and Boto3 to interact with AWS services
- Configuring IAM permissions for Lambda
- Monitoring automated workflows with CloudWatch Logs
- Identifying cloud cost-optimisation opportunities

## Safety note
Snapshot deletion should always include safety checks and least-privilege IAM permissions so that only eligible orphaned snapshots are removed.
