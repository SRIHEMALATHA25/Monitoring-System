# 🔐 Build a Security Monitoring System on AWS

## 📌 Project Overview

This project demonstrates how to build a Security Monitoring and Alerting System using AWS cloud services. The system monitors access to sensitive secrets stored in AWS Secrets Manager and generates real-time email notifications whenever a secret is accessed.

The project helps understand AWS security monitoring, event logging, alerting mechanisms, and cloud security best practices.

---

# 🏗️ Architecture

```text
AWS Secrets Manager
        ↓
AWS CloudTrail
        ↓
CloudWatch Logs
        ↓
Metric Filter
        ↓
CloudWatch Alarm
        ↓
Amazon SNS
        ↓
Email Notification
```

---

# 🚀 AWS Services Used

| AWS Service         | Purpose                                |
| ------------------- | -------------------------------------- |
| AWS Secrets Manager | Store sensitive secrets securely       |
| AWS CloudTrail      | Track API activities and secret access |
| Amazon CloudWatch   | Monitor logs and create alarms         |
| Amazon SNS          | Send email notifications               |
| Amazon S3           | Store CloudTrail logs                  |
| AWS CLI             | Generate secret access events          |

---

# 🎯 Project Objectives

* Store secrets securely using AWS Secrets Manager
* Track secret access activities using CloudTrail
* Monitor logs using CloudWatch
* Create alarms for secret access events
* Send real-time notifications through SNS

---

# 🛠️ Implementation Steps

## Step 1 — Create Secret in AWS Secrets Manager

* Open AWS Console
* Navigate to Secrets Manager
* Click **Store a new secret**
* Select **Other type of secret**
* Add Key and Value
* Secret Name:

  ```text
  TopSecretInfo
  ```

---

## Step 2 — Configure AWS CloudTrail

* Open AWS CloudTrail
* Create a new trail
* Trail Name:

  ```text
  secrets-manager-trail
  ```
* Create S3 bucket for logs
* Enable Management Events
* Create the trail

---

## Step 3 — Generate Secret Access Events

Use AWS CLI or CloudShell:

```bash id="8cfw92"
aws secretsmanager get-secret-value --secret-id "TopSecretInfo" --region your-region
```

This command generates a `GetSecretValue` event in CloudTrail.

---

## Step 4 — Enable CloudWatch Logs

* Open CloudTrail Trail
* Enable CloudWatch Logs
* Create:

  * Log Group
  * IAM Role

---

## Step 5 — Create CloudWatch Metric Filter

### Filter Pattern

```text id="u0r3mf"
GetSecretValue
```

### Metric Details

| Setting      | Value            |
| ------------ | ---------------- |
| Namespace    | SecurityMetrics  |
| Metric Name  | SecretIsAccessed |
| Metric Value | 1                |

---

## Step 6 — Create CloudWatch Alarm

### Alarm Configuration

| Setting   | Value                      |
| --------- | -------------------------- |
| Threshold | Greater than or equal to 1 |
| Period    | 5 Minutes                  |
| Statistic | Average                    |

---

## Step 7 — Configure SNS Notifications

* Create SNS Topic
* Topic Name:

  ```text
  SecurityAlarms
  ```
* Add Email Subscription
* Confirm subscription from email

---

# 📸 Project Screenshots

* Secrets Manager Secret
* CloudTrail Trail
* AWS CLI Secret Access
* CloudWatch Logs
* Metric Filter
* CloudWatch Alarm
* SNS Email Notification

---

# 📊 Expected Output

* CloudTrail records secret access events
* CloudWatch detects `GetSecretValue` activity
* Alarm changes to `ALARM` state
* SNS sends email notification

---

# 🔍 Learning Outcomes

* AWS Security Monitoring
* CloudTrail Event Logging
* CloudWatch Monitoring and Alerts
* SNS Email Notifications
* AWS Security Best Practices

---

# 🧹 Cleanup

Delete the following resources after project completion:

* CloudTrail Trail
* S3 Bucket
* CloudWatch Alarm
* SNS Topic
* Secrets Manager Secret

---

# 👩‍💻 Author

Sri Hemalatha
