# EC2 CPU Monitoring & Alerting Using AWS CloudWatch and SNS

### A Practical AWS Infrastructure Monitoring Implementation

## Project Overview

This project demonstrates an AWS-based infrastructure monitoring workflow using Amazon EC2, Amazon CloudWatch, and Amazon Simple Notification Service (SNS).

The implementation focuses on monitoring CPU utilization on an Amazon Linux 2023 EC2 instance, detecting high resource usage through CloudWatch alarms, and configuring an email notification workflow using SNS.

A controlled CPU workload was generated to observe how monitoring metrics and alarm states respond to increased resource utilization.

## Project Objectives

- Deploy an Amazon EC2 Linux instance.
- Monitor CPU utilization using Amazon CloudWatch.
- Configure threshold-based CloudWatch alarms.
- Set up Amazon SNS email notifications.
- Simulate high CPU utilization using stress-ng.
- Verify the monitoring and alarm response.

## Technologies Used

| Technology | Purpose |
|---|---|
| Amazon EC2 | Cloud compute infrastructure |
| Amazon CloudWatch | CPU metric monitoring |
| CloudWatch Alarms | Threshold-based alert detection |
| Amazon SNS | Email notification configuration |
| Amazon Linux 2023 | Operating system |
| Linux | Command-line monitoring |
| stress-ng | CPU workload simulation |

## Implementation

### 1. EC2 Instance Configuration

Launched an Amazon Linux 2023 EC2 instance using the t3.micro instance type and verified that it reached the Running state with successful status checks.

### 2. SNS Notification Configuration

Created an SNS Standard topic named `CloudWatch-CPU-Alerts`, configured an email subscription, and confirmed the subscription through the AWS confirmation email.

### 3. CloudWatch Alarm Configuration

Created a CloudWatch alarm named `High-CPU-Alarm-Lab`.

Configuration:
- Metric: CPUUtilization
- Statistic: Average
- Period: 1 minute
- Threshold: Greater than or equal to 70%
- Alarm action: Amazon SNS topic

### 4. CPU Workload Simulation

Connected to the EC2 Linux instance and installed stress-ng.

Executed the following command:

```bash
stress-ng --cpu $(nproc) --timeout 180s &
```

Used the Linux `top` command to monitor CPU utilization during the workload simulation.

### 5. Monitoring Verification

Observed CPU utilization reaching approximately 100% during the stress test.

Verified that the CloudWatch alarm transitioned into the `In alarm` state.

Also verified the SNS email subscription status as Confirmed.

## Architecture

EC2 Instance
↓
CloudWatch CPU Metrics
↓
CloudWatch Alarm
↓
Amazon SNS Topic
↓
Email Subscription

## Key Learnings

- EC2 infrastructure configuration.
- Cloud resource utilization monitoring.
- CloudWatch metric and alarm configuration.
- SNS topic and email subscription management.
- Linux workload simulation.
- AWS monitoring and alerting integration.

## Project Outcome

Successfully implemented and tested an EC2 CPU monitoring workflow using AWS-native monitoring and notification services.

This project provided practical exposure to cloud infrastructure monitoring, threshold-based alarm evaluation, and notification configuration.

## Future Enhancements

- CloudWatch dashboards.
- Monitoring additional EC2 metrics.
- AWS CloudFormation-based infrastructure provisioning.
- Expanded monitoring and alerting workflows.

---

**Project Domain:** Cloud Computing | AWS | Infrastructure Monitoring | DevOps

**Author:** [Sarosh Farva]
