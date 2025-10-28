# Tutorial: Creating Budget and Alerts in GCP
## AlphaFold 3 Cluster - Dry Run Documentation

**Completed**: 2025-10-28
**Account used**: dan.maclean.tsl@gmail.com (existing work Google account)

---

## Overview

This document covers the process of creating a budget with alert thresholds in Google Cloud Platform to monitor and control spending during the AlphaFold 3 cluster testing.

---

## Steps to Create Budget and Alerts

### 1. Navigate to Budgets & Alerts

1. In GCP Console, open the navigation menu (☰ hamburger icon, top left)
2. Go to **Billing** → **Budgets & alerts**

### 2. Create New Budget

1. Click the **"Create Budget"** button at the top of the page
2. A dialogue/wizard will open to guide you through the process

### 3. Follow the Budget Creation Dialogue

The dialogue walks you through configuration in steps:

#### Step 1: Scope
- **Budget name**: Enter a descriptive name (e.g., `AF3 Test Budget`)
- **Time range**: Select how often budget resets (e.g., Monthly)
- **Projects**: Select which project(s) this budget applies to
- **Services**: Choose which services to monitor (typically "All services")
- **Credits**: Configure how credits are counted
- Click **"Next"**

#### Step 2: Amount
- **Budget type**: Select "Specified amount"
- **Target amount**: Enter your budget limit in dollars
  - For testing: $50-100 recommended
  - For production: Will be much higher (~$200,000)
- Click **"Next"**

#### Step 3: Actions (Alert Thresholds)
- **Set alert thresholds** at different percentages of budget:
  - 50% - First warning
  - 75% - Review usage
  - 90% - Critical warning
  - 100% - Budget limit reached
- **Configure notifications**:
  - Enable email alerts to billing admins
  - Can add additional email addresses if needed
- Click **"Finish"**

### 4. Verify Budget Created

- Budget will appear in the Budgets & alerts list
- You'll receive a confirmation email
- Alerts will be sent when spending reaches the configured thresholds

---

## Key Points Learned

1. **The first step** in the Budgets & alerts page is to click "Create Budget"
2. **Follow the dialogue** - it's a guided wizard that walks through all settings
3. **Alert thresholds** are configured within the same dialogue (not separate steps)
4. **Budgets don't stop spending** - they only alert you. You must manually stop resources.

---

## Important Notes

- ⚠️ Budget alerts are notifications only - they do not automatically stop resources
- Multiple alert thresholds help you catch spending issues early
- Check spending regularly, don't rely solely on alerts
- Email notifications go to the Google account associated with billing

---

## Next Steps

Continue with additional account setup:
- Project creation (if not already done)
- Enable required APIs
- Request resource quotas
- Install local tools

---

**Document Version**: 1.0
**Status**: Complete based on actual execution