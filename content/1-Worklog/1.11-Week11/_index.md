---
title: "Week 11: Ownword: app launch, CloudFront, backups and verification"
date: 2026-11-13
weight: 11
description: "23/11-29/11/2026"
chapter: false
pre: " <b>1.11.</b> "
---

23/11-29/11/2026

## Week 11 objectives

- Launch Ownword and publish it through CloudFront and AWS WAF.
- Back up the database to S3, alert when backups go stale, and verify the deployment.

## Tasks for the week

| Day | Task | Start date | Completion date | Reference material |
| --- | --- | --- | --- | --- |
| 2 | - Prepare model provider credentials (Amazon Bedrock and OpenRouter) and keep the keys on the server only<br>- Build and start the app against RDS<br>- Run database migrations and check the app logs | 23/11/2026 | 23/11/2026 | [Workshop 5.5 steps 3-4](../../5-workshop/5.5-auth/#launch-app) |
| 3 | - Request an ACM certificate for the public hostname<br>- Create the CloudFront distribution in front of the Caddy origin<br>- Attach an AWS WAF web ACL and test the public URL | 24/11/2026 | 24/11/2026 | [Workshop 5.5 step 5](../../5-workshop/5.5-auth/) |
| 4 | - Create the private S3 backup bucket, the access-log bucket and a dedicated backup identity<br>- Verify the S3 copy<br>- Restore the export into an isolated PostgreSQL container | 25/11/2026 | 25/11/2026 | [Workshop 5.6 steps 1-3](../../5-workshop/5.6-operations/) |
| 5 | - Publish the hourly `BackupFresh` metric<br>- Create the CloudWatch alarm and an SNS topic encrypted with KMS<br>- Verify that the alarm email arrives | 26/11/2026 | 26/11/2026 | [Workshop 5.6 steps 4-5](../../5-workshop/5.6-operations/) |
| 6 | - Run the acceptance checks:<br>&emsp;+ Valid request saved to the database<br>&emsp;+ CloudWatch Logs<br>&emsp;+ Invalid request rejected<br>- Build the monthly cost estimate in AWS Pricing Calculator | 27/11/2026 | 27/11/2026 | [Workshop 5.7 Verification](../../5-workshop/5.7-verification/) |

## Week 11 achievements

- Launched Ownword on Lightsail, connected to the private RDS database.
- Published the app through CloudFront with an ACM certificate and an AWS WAF web ACL.
- Set up daily PostgreSQL exports to an encrypted private S3 bucket and tested restoring them into an isolated database.
- Configured a `BackupFresh` CloudWatch alarm that emails the operator through an SNS topic encrypted with KMS.
- Passed the acceptance checks for valid requests, logging and invalid requests, and estimated the monthly cost of the pilot.
